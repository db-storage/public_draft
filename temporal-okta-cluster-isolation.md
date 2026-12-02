# Temporal Cluster Isolation with Okta SSO

## 1. Requirements and Scope

The company operates multiple self-hosted Temporal clusters. All clusters share exactly one Okta OIDC Application (one Client ID and Client Secret).

- Support Web UI SSO using OIDC Authorization Code Flow. CLI authentication is out of scope.
- Reject a token issued for one cluster when it is presented to another cluster.
- Continue using the existing JWKS-based JWT verification at Temporal Frontend.
- Extract a verified human identity (corporate email or stable Okta User ID).
- Keep namespace permissions and operation authorization in Cassandra ACL, not in Okta.
- Keep Okta human authentication separate from SPIRE workload authentication.
- Allow multiple Custom Authorization Servers if approved by the Okta administration team.

**Security boundary:** the primary requirement is isolation of already-issued tokens. It is not proof that a particular physical UI Server requested a token. Because the Application credentials are shared, independent client authentication or additional controls would be required for strong isolation of token acquisition itself.

## 2. Okta Architecture and Token Semantics

### 2.1 Application vs. Authorization Server

An Okta Application registers an OAuth/OIDC client. An Authorization Server is a logical token issuance and policy boundary hosted by Okta; it is not a separate service that the Temporal team must deploy.

| Component | Responsibility |
|---|---|
| Okta Application | Client ID, Client Secret, registered callback URIs, user/group assignment |
| Okta Custom Authorization Server | Issuer, Access Token audience, signing keys, claims, scopes, access policies and token lifetime |
| Temporal UI Server | Initiate OIDC login, exchange authorization code, establish session and forward selected token |
| Temporal Frontend | Validate the token and its cluster binding |
| Custom ClaimMapper / PermissionModel | Extract verified identity and retrieve Cassandra ACL |
| Authorizer | Evaluate the requested Temporal operation against namespace permissions |

Okta explicitly supports a single OAuth client obtaining tokens from different Custom Authorization Servers. Each server has its own issuer URI and signing key. See [Authorization servers][okta-as] and [API Access Management][okta-api].

### 2.2 Token Types

| Claim / property | ID Token | Access Token |
|---|---|---|
| Intended consumer | OIDC client | Resource Server |
| `iss` | Authorization Server issuer | Authorization Server issuer |
| `aud` | Application Client ID | Resource audience |
| `cid` | Not a standard ID Token claim | Requesting OAuth Client ID |
| `sub` | Subject identifier | Configurable subject (often login name) |
| `uid` | Not normally present | Okta User ID for user-bound tokens |
| `email` | Standard OIDC profile claim, when included | Can be added as a custom claim |
| `scp` | Not normally present | Granted scopes |
| Custom claims | Supported | Supported |
| Recommended as Frontend API credential | No (compatibility option) | Yes |

An ID Token proves authentication to the OIDC client; an Access Token is intended to be consumed by the API. Both can be verified using the corresponding issuer's JWKS. Do not assume that `sub` has the same value in both token types.

### 2.3 Candidate Solutions

| Solution | Frontend token | Applications | Custom Authorization Servers | Cluster binding |
|---|---|---:|---:|---|
| A1 — Dedicated Authorization Server | Access Token | 1 | N | `iss` + resource `aud` |
| A2 — Dedicated Authorization Server | ID Token | 1 | N | `iss` + issuer-specific JWKS; shared client `aud` |
| B1 — Callback URI + Inline Hook | Access Token or ID Token | 1 | 1 | Signed `callback_uri` custom claim |
| B2 — Callback URI + Dynamic Audience | Access Token | 1 | 1 | Hook-generated resource `aud` |

A1 and A2 are configuration-based alternatives. B1 and B2 require a custom Token Inline Hook service and an issuance/refresh proof of concept (PoC).

## 3. Solution A — Dedicated Authorization Server per Cluster

### 3.1 Common Okta Configuration

Use one existing Web OIDC Application for all clusters. Register every permitted sign-in redirect URI in that Application.

```text
https://temporal-dev.company.com/auth/sso/callback
https://temporal-prod.company.com/auth/sso/callback
```

Create one Custom Authorization Server per cluster in **Security > API > Authorization Servers > Add Authorization Server**.

| Setting | Dev | Prod |
|---|---|---|
| Application Client ID | `temporal_client` | `temporal_client` |
| Authorization Server name | `temporal-dev` | `temporal-prod` |
| Issuer | `https://company.okta.com/oauth2/aus_dev` | `https://company.okta.com/oauth2/aus_prod` |
| Configured Access Token audience | `https://temporal-dev.company.com` | `https://temporal-prod.company.com` |
| JWKS endpoint | `/oauth2/aus_dev/v1/keys` | `/oauth2/aus_prod/v1/keys` |
| Registered callback | Dev callback | Prod callback |
| Allowed OAuth client | Shared Application | Shared Application |

The authorization server IDs above are placeholders; Okta generates the actual identifiers. The callback registrations belong to the shared Application, not to each Authorization Server. Audience values are resource identifiers, not URLs the Frontend needs to contact.

For each Authorization Server, create an access policy assigned to the same OIDC Application and configure a matching Authorization Code rule, permitted scopes, eligible users/groups, and appropriate token lifetimes. Enable refresh only if required and supported by the UI configuration. Do not configure Temporal namespace permissions in these policies.

Use the issuer's OIDC discovery document to obtain and verify its endpoints and `jwks_uri`:

```text
https://company.okta.com/oauth2/aus_prod/.well-known/openid-configuration
```

Custom Authorization Servers in production require the applicable Okta API Access Management entitlement. Confirm licensing and administrative approval before deployment.

Official configuration references: [Create an authorization server][okta-create], [Configure an access policy][okta-policy], [API Access Management][okta-api].

### 3.2 Solution A1 — Access Token with Resource Audience

**Frontend bearer token: Access Token.** The UI still uses the ID Token for its OIDC login/session as appropriate.

#### UI Server Configuration

The UI selects the Authorization Server using its provider URL. The Client ID and Client Secret remain identical across clusters.

```bash
# Prod UI Server
TEMPORAL_AUTH_ENABLED=true
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/aus_prod
TEMPORAL_AUTH_CLIENT_ID=temporal_client
TEMPORAL_AUTH_CALLBACK_URL=https://temporal-prod.company.com/auth/sso/callback
TEMPORAL_AUTH_SCOPES=openid,profile,email
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=false
```

Supply the shared Client Secret using the existing secret-management mechanism. Dev uses the Dev provider URL and callback. These are documented Temporal UI settings; confirm the deployed version.

#### Token Example

Illustrative Prod Access Token payload (timestamps are examples):

```json
{
  "iss": "https://company.okta.com/oauth2/aus_prod",
  "aud": "https://temporal-prod.company.com",
  "cid": "temporal_client",
  "uid": "00u123456789",
  "sub": "alice@company.com",
  "email": "alice@company.com",
  "scp": ["openid", "profile", "email"],
  "iat": 1796200000,
  "exp": 1796203600
}
```

The example assumes the optional Access Token `email` claim has been explicitly configured (Section 5). The `email` scope alone does not guarantee this claim appears in the Access Token.

#### Frontend Configuration

Proposed custom configuration, not a native Temporal configuration schema:

```yaml
okta:
  tokenType: access_token
  issuer: https://company.okta.com/oauth2/aus_prod
  jwksURL: https://company.okta.com/oauth2/aus_prod/v1/keys
  audience: https://temporal-prod.company.com
  clientID: temporal_client
  identityClaim: email
```

Validation: verify signature using the configured Prod JWKS, permitted algorithm, exact issuer, token lifetime, Access Token profile, exact cluster audience, shared `cid`, and required user identity. Reject a Dev token before ACL lookup. Validate `uid` for the human authentication path even if `email` is the ACL key.

The resource audience is independent of the client ID. This is the preferred OAuth Resource Server design.

#### Where the Access Token Audience Comes From

The Okta administrator sets the **Audience** field when creating or configuring each Custom Authorization Server. Okta uses that value as the default Access Token audience. See the official step-by-step instructions: [Create an authorization server — configuration steps][okta-create-server].

The UI Server selects the Authorization Server through `TEMPORAL_AUTH_PROVIDER_URL`; it does not need to send an additional audience parameter for this design. Under ordinary static audience configuration, multiple clusters sharing the same Authorization Server receive the same `iss` and `aud`. Different callback URIs do not automatically change the audience. A1 therefore requires a dedicated Authorization Server for each cluster that needs this isolation.

With a strict one-to-one mapping between clusters and Authorization Servers, signature and exact issuer validation already distinguish tokens issued by different servers. Nevertheless, validate `aud` as well: it identifies the intended resource and helps prevent ID Token substitution when the resource audience differs from the shared Client ID. See [Validate Access Tokens][okta-access-validation].

### 3.3 Solution A2 — ID Token with Cluster-Specific Issuer

**Frontend bearer token: ID Token.** Use the same Okta configuration as A1. The configured resource audience affects Access Tokens, not ID Tokens.

#### UI Server Configuration

```bash
# Prod UI Server
TEMPORAL_AUTH_ENABLED=true
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/aus_prod
TEMPORAL_AUTH_CLIENT_ID=temporal_client
TEMPORAL_AUTH_CALLBACK_URL=https://temporal-prod.company.com/auth/sso/callback
TEMPORAL_AUTH_SCOPES=openid,profile,email
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=true
```

#### Token Example

```json
{
  "iss": "https://company.okta.com/oauth2/aus_prod",
  "aud": "temporal_client",
  "sub": "00u123456789",
  "email": "alice@company.com",
  "iat": 1796200000,
  "exp": 1796203600
}
```

#### Frontend Configuration

Proposed custom configuration:

```yaml
okta:
  tokenType: id_token
  issuer: https://company.okta.com/oauth2/aus_prod
  jwksURL: https://company.okta.com/oauth2/aus_prod/v1/keys
  audience: temporal_client
  identityClaim: email
```

Validation: verify signature using the configured Prod JWKS, permitted algorithm, exact Prod issuer, lifetime, ID Token profile, client audience, and required identity. For this deployment expect the shared Client ID as the sole audience. The UI, as the OIDC client, must perform login-time OIDC checks, including state and applicable nonce validation; Frontend cannot reconstruct the original login nonce independently.

The ID Token audience is identical across clusters. **The issuer is the decisive cluster identifier**, reinforced by issuer-specific signing keys. Do not use a combined unrestricted JWKS trust pool as a substitute for issuer validation.

This option preserves the existing ID Token and email-based ACL design, but ID Tokens are not the recommended API access credential. See [Validate ID tokens][okta-id-validation].

### 3.4 A1 and A2 — Cross-Cluster Behavior

| Property | Dev ID Token | Prod ID Token | Dev Access Token | Prod Access Token |
|---|---|---|---|---|
| `iss` suffix | `/aus_dev` | `/aus_prod` | `/aus_dev` | `/aus_prod` |
| `aud` | `temporal_client` | `temporal_client` | Dev resource URL | Prod resource URL |
| Signing key domain | Dev | Prod | Dev | Prod |

Both Dev tokens must be rejected by the corresponding Prod validator. For A2, a successful audience check alone proves nothing about the cluster; exact issuer validation is mandatory.

```mermaid
sequenceDiagram
    participant B as User Browser
    participant UI as Prod UI Server
    participant O as Prod Okta Authorization Server
    participant F as Prod Frontend
    participant ACL as Cassandra ACL
    B->>UI: Sign in
    UI-->>B: Redirect to Prod issuer authorize endpoint
    B->>O: Shared client ID + Prod callback + OIDC scopes
    O-->>B: Redirect to Prod callback with authorization code
    B->>UI: Callback with code and state
    UI->>O: Exchange code at Prod token endpoint
    O-->>UI: ID Token and Access Token signed by Okta
    UI->>F: API request with configured bearer token
    F->>F: Verify signature with Prod JWKS; validate issuer and audience
    F->>F: Extract verified user identity
    F->>ACL: Retrieve user and group permissions
    ACL-->>F: ACL permissions
    F-->>UI: Authorization result
```

Diagram is a proposed architecture, not an official Okta diagram.

## 4. Solution B — One Authorization Server with Callback-Based Token Binding

### 4.1 Why a Regular Custom Claim Is Insufficient

Both ID Tokens and Access Tokens support custom claims on a Custom Authorization Server. However, an expression needs a trusted source of cluster-specific information.

| Expression | Data source | Distinguishes clusters with one Application? |
|---|---|---|
| `user.email` | User profile | No |
| `app.clientId` | Registered OAuth client | No |
| `app.profile.temporal_cluster` | Registered Application profile | No |
| `"prod"` | Static value | Only if configured separately for each Authorization Server |
| `access.scope` | Granted scopes | Only when clients request different scopes; not callback-derived |
| `request.redirect_uri` | Hypothetical request property | No documented support in ordinary Okta EL |

A shared Application has a shared profile. Preconfiguring a map of callback URIs in that profile does not enable ordinary Okta EL to select the current callback, because the documented OAuth/OIDC expression context does not expose a general request object or the actual `redirect_uri`.

See [Okta Expression Language][okta-el] and [Customize tokens with custom claims][okta-claims]. This is a documentation-based limitation, not an assertion that every possible private or future Okta feature has been ruled out.

### 4.2 Common Inline Hook Configuration

Use one shared Custom Authorization Server and the same OIDC Application. Register every cluster's exact callback URI in the Application.

Deploy an authenticated HTTPS Token Inline Hook service. Register it in Okta and associate it with the appropriate Authorization Server access policy rule using the [official implementation guide][okta-hook].

The UI requires only its normal OIDC configuration: common provider URL, shared Client ID and secret, cluster-specific callback URL, and standard OIDC scopes. It does not need to modify or re-sign tokens.

```bash
# Prod UI Server, shared Authorization Server
TEMPORAL_AUTH_ENABLED=true
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/default
TEMPORAL_AUTH_CLIENT_ID=temporal_client
TEMPORAL_AUTH_CALLBACK_URL=https://temporal-prod.company.com/auth/sso/callback
TEMPORAL_AUTH_SCOPES=openid,profile,email
```

Choose `TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER` according to B1 or B2 below.

The hook maintains a trusted server-side mapping:

```yaml
callbackMapping:
  https://temporal-dev.company.com/auth/sso/callback: https://temporal-dev.company.com
  https://temporal-prod.company.com/auth/sso/callback: https://temporal-prod.company.com
```

Okta's [support article on request-based hook customization][okta-hook-request] specifically covers Authorization Code Flow and renewal. It shows the original authorization callback in a refresh example at `data.context.protocol.originalGrant.authorization.redirect_uri`, and a request URL under `data.context.request.url.value` in the sample payload. Confirm the actual field paths and semantics for initial code exchange and refresh in the target Okta org; do not assume that the `/token` URL itself contains the callback or that a caller-supplied extra query parameter is trusted grant metadata.

Hook logic:

1. Authenticate the incoming hook request and validate expected issuer/client context.
2. Obtain the callback from the validated authorization-code grant context; on refresh, use the original authorization grant's callback.
3. Require a single unambiguous exact allowlist match. Reject or leave the token unusable if the callback is missing, unknown, inconsistent, or cannot be recovered from trusted context.
4. Return the selected patch command to Okta.
5. Okta applies the patch and signs the final token with its own signing key.

**The Hook service does not sign JWTs and does not need Okta's private key.** Existing issuer-specific JWKS verification covers the custom claim or modified audience as part of the final signed payload.

### 4.3 Solution B1 — Callback URI as a Custom Claim

**Frontend bearer token: Access Token (preferred) or ID Token (compatibility).**

Configure the Hook to add a `callback_uri` claim. Example response for an Access Token:

```json
{
  "commands": [
    {
      "type": "com.okta.access.patch",
      "value": [
        {
          "op": "add",
          "path": "/claims/callback_uri",
          "value": "https://temporal-prod.company.com/auth/sso/callback"
        }
      ]
    }
  ]
}
```

For an ID Token, use `com.okta.identity.patch`. If both token types need the claim, return the appropriate commands for the tokens being issued. Do not define a permissive static fallback for `callback_uri`.

Example final Access Token payload (abridged):

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "https://temporal.company.com",
  "cid": "temporal_client",
  "uid": "00u123456789",
  "email": "alice@company.com",
  "callback_uri": "https://temporal-prod.company.com/auth/sso/callback"
}
```

Example final ID Token payload (abridged):

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "temporal_client",
  "sub": "00u123456789",
  "email": "alice@company.com",
  "callback_uri": "https://temporal-prod.company.com/auth/sso/callback"
}
```

The examples omit standard lifetime claims for brevity. Real tokens must satisfy all validation checks.

#### Frontend Configuration

```yaml
# Proposed custom schema; Access Token variant
okta:
  tokenType: access_token
  issuer: https://company.okta.com/oauth2/default
  jwksURL: https://company.okta.com/oauth2/default/v1/keys
  audience: https://temporal.company.com
  clientID: temporal_client
  expectedCallbackURI: https://temporal-prod.company.com/auth/sso/callback
  identityClaim: email
```

For the ID Token variant, set `tokenType: id_token`, set `audience: temporal_client`, and select ID Token forwarding in the UI. Use the corresponding ID Token validation profile.

After verifying signature, issuer, token profile, lifetime and audience, require the signed `callback_uri` to exactly match the locally configured URI. Missing or mismatched claims must result in rejection before Cassandra lookup. Validate `cid` and user-bound `uid` on the Access Token path.

### 4.4 Solution B2 — Dynamic Access Token Audience

**Frontend bearer token: Access Token only.**

Okta documents that Token Inline Hooks can modify `aud` in Access Tokens but not in ID Tokens. See [Okta Token Hook response model][okta-hook-patch]. This feature must be verified end-to-end in the target org, including initial issuance and refresh.

Configure the shared Authorization Server with a default audience that no Temporal cluster accepts, such as `https://unbound.temporal.company.com`. The Hook maps the trusted callback URI to the intended resource audience.

```json
{
  "commands": [
    {
      "type": "com.okta.access.patch",
      "value": [
        {
          "op": "replace",
          "path": "/claims/aud",
          "value": "https://temporal-prod.company.com"
        }
      ]
    }
  ]
}
```

Example resulting Access Token payload (abridged):

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "https://temporal-prod.company.com",
  "cid": "temporal_client",
  "uid": "00u123456789",
  "email": "alice@company.com"
}
```

#### Frontend Configuration

```yaml
# Proposed custom schema
okta:
  tokenType: access_token
  issuer: https://company.okta.com/oauth2/default
  jwksURL: https://company.okta.com/oauth2/default/v1/keys
  audience: https://temporal-prod.company.com
  clientID: temporal_client
  identityClaim: email
```

Set `TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=false` in the UI. Validate the exact resource audience after normal JWT validation. Unlike B1, no extra callback claim needs to be validated at Frontend. The underlying issuer and signing keys remain shared.

### 4.5 Inline Hook Flow and Failure Handling

```mermaid
sequenceDiagram
    participant B as User Browser
    participant UI as Prod UI Server
    participant O as Shared Okta Authorization Server
    participant H as Token Inline Hook Service
    participant F as Prod Frontend
    B->>UI: Sign in
    UI-->>B: Redirect with shared client ID and Prod callback
    B->>O: Authorization request
    O-->>B: Authorization code via registered callback
    B->>UI: Callback with code
    UI->>O: Exchange code
    O->>H: Token issuance context
    H->>H: Validate hook and map original callback
    H-->>O: Patch callback_uri or Access Token aud
    O->>O: Apply patch and sign final JWT
    O-->>UI: Signed token
    UI->>F: API request with bearer token
    F->>F: Verify Okta signature and cluster binding
    F-->>UI: Reject or proceed to ACL
```

Okta documents that a Token Inline Hook failure can result in issuance of the original unmodified token. Therefore, do not rely on the Hook alone to deny access. Enforce fail-closed behavior at Frontend:

- B1: reject a token without the expected signed callback claim.
- B2: reject the shared default/unbound audience everywhere.
- Ensure a refresh cannot change the original cluster binding or silently inherit an unsafe claim if the Hook fails. Test actual refresh behavior; if safe renewal cannot be demonstrated, disable that renewal path and require reauthentication.
- Secure and monitor the Hook as a critical login dependency. Do not log tokens, authorization codes or secrets.
- Never derive the expected cluster from an untrusted incoming token or request header.

Callback binding associates a token with a registered OAuth return destination. It does not authenticate the physical UI Server instance. All registered callback URIs and shared credentials remain part of the same client trust boundary.

## 5. User Identity and Custom Claims

The cluster binding establishes whether the current Frontend may consume a token. Cassandra ACL establishes what the authenticated user may do.

| Claim | Use | Consideration |
|---|---|---|
| `email` | Existing human-readable ACL user ID | May change or be reassigned |
| `uid` | Stable Okta user identifier in a user-bound Access Token | Prefer as canonical identity when the ACL schema can support it |
| `sub` | OIDC subject | Do not assume identical semantics across ID and Access Tokens; standard OIDC identity is issuer + subject |

### 5.1 Configure an Email Claim

Both token types can be customized in a Custom Authorization Server. In **Security > API > Authorization Servers > Claims > Add Claim**, configure the following if the Access Token must carry email for the existing ACL:

| Setting | Value |
|---|---|
| Name | `email` |
| Token type | Access Token |
| Value type | Expression |
| Value | `user.email` |
| Include in | Any scope (or appropriate configured scope) |

For A1, configure this on each Authorization Server. For B1/B2, configure it on the shared Authorization Server. For ID Tokens, request the standard `email` scope and verify the actual claim is included; use the applicable claim configuration if necessary.

ID Tokens can also include custom user attributes or fixed administrator-defined values. The ordinary custom-claim mechanism cannot replace the standard ID Token client audience with a resource audience. The Hook can add an ID Token callback claim, but cannot rewrite its `aud` to a cluster resource URL.

No UserInfo network call is needed during each Frontend request if the required identity is already included in a locally validated token.

### 5.2 Cassandra ACL

For the existing email-based ACL, use the verified email as `user_id` and set `user_type` to `Human` in the trusted mapping code.

```sql
SELECT namespace, role_name
FROM tata.user_permissions
WHERE user_id = 'alice@company.com'
  AND user_type = 'Human';
```

If migrating to stable Okta user IDs, define a common trusted identity domain across the Authorization Servers within the same Okta org. Avoid accidentally treating the same user as different people solely because the cluster-specific issuer differs, while preventing collisions across unrelated Okta organizations.

## 6. Frontend Implementation

All options reuse the existing JWKS Provider. For A1/A2, change its trusted issuer-specific key source per cluster; for B1/B2, keep the shared issuer's key source. No new signing keys owned by Temporal are required.

| Step | Required behavior |
|---|---|
| 1. Authentication provider | Select the trusted Okta human-authentication path, separate from SPIRE |
| 2. Signature | Validate JWT with configured issuer-bound JWKS and allowed algorithms |
| 3. Standard claims | Require exact expected `iss`, correct `aud`, valid `exp`, reasonable `iat`, and `nbf` if present |
| 4. Token profile | Enforce the locally configured ID or Access Token profile; Access Token path requires expected `cid` and user-bound `uid` |
| 5. Cluster binding | A1/A2: issuer and expected audience; B1: additionally exact callback claim; B2: exact resource audience |
| 6. Identity | Require configured identity claim; no fallback to unverified metadata |
| 7. PermissionModel | Query Cassandra for verified human identity and group permissions |
| 8. Authorizer | Permit only allowed namespace/API operations; fail closed on ACL failure |

Use mutually exclusive ID and Access Token validation rules and non-overlapping expected audiences for the two token profiles. Do not accept an ID Token merely because it shares a signing key with an Access Token. Do not trust `jti` prefixes or header `typ` alone as universal token-type discriminators. Use a maintained JWT library and issuer-bound key configuration; refresh trusted JWKS on rotation or unknown key IDs, never fetch a key URL supplied by an untrusted token.

### 6.1 Proposed Go Integration

```go
// Illustrative interfaces, not a complete implementation.
type TokenValidator interface {
    Validate(ctx context.Context, rawToken string) (*VerifiedToken, error)
}

type ClusterBindingValidator interface {
    Validate(token *VerifiedToken) error
}

type IdentityExtractor interface {
    Extract(token *VerifiedToken) (Identity, error)
}
```

Cluster binding policy is selected by local server configuration. Invoke it after cryptographic and standard-claim validation and before ACL lookup. Authentication failures should not reach the permission lookup; authorization failures should deny access. Confirm exact Temporal error mapping against the deployed server version.

Temporal's default ClaimMapper has native audience validation configuration; however, the custom ClaimMapper must explicitly enforce the relevant issuer, token profile and cluster-binding requirements. Native configuration alone is not a substitute for the custom validation path. See [Temporal ClaimMapper source][temporal-mapper] and [Server configuration source][temporal-config].

## 7. Comparison

### 7.1 Functional Comparison

| Property | A1 | A2 | B1 | B2 |
|---|---|---|---|---|
| Frontend token | Access | ID | Access or ID | Access |
| Okta Applications | 1 | 1 | 1 | 1 |
| Custom Authorization Servers | N | N | 1 | 1 |
| Issuers / JWKS domains | N | N | 1 | 1 |
| Access Token audience | Per cluster | Not used by Frontend | Shared | Per cluster via Hook |
| ID Token audience | Not used by Frontend | Shared Client ID | Shared Client ID (ID variant) | Not used by Frontend |
| Custom cluster claim | No | No | Yes | No |
| Custom scope for cluster | No | No | No | No |
| Extra Hook service | No | No | Yes | Yes |
| Cluster-specific issuer validation | Yes | Yes | No | No |
| Custom callback validation at Frontend | No | No | Yes | No |
| Independent token signing boundary | Yes | Yes | No | No |
| Uses intended OAuth API token type | Yes | No | Access variant only | Yes |
| Deployment confidence | Documented configuration | Documented configuration; compatibility use | PoC required | PoC required |

### 7.2 Pros and Cons

| Solution | Pros | Cons |
|---|---|---|
| **A1 — Dedicated AS + Access Token** | Standard resource audience; separate issuer and keys; no extra service; normal UI configuration; clear API token semantics. | N Authorization Servers; policy/claim duplication; possible licensing cost; email claim may require configuration. |
| **A2 — Dedicated AS + ID Token** | Preserves current ID Token and email extraction; separate issuer and keys; no Hook or cluster custom claim; minimal change to existing token selection. | ID Token is not intended as an API bearer credential; shared client audience requires explicit issuer validation; N Authorization Servers and possible licensing cost. |
| **B1 — Callback URI + Custom Claim** | One Authorization Server; uses existing callback URI; supports both token types; retains Okta signing and JWKS. | Extra login-time dependency; custom claim validation; callback extraction and refresh need PoC; shared signing/client boundary; fail-closed handling required. |
| **B2 — Callback URI + Dynamic Audience** | One Authorization Server; resource-specific audience; no callback claim check at Frontend; retains Okta signing and JWKS. | Access Token only; extra Hook service; audience rewrite and refresh need PoC; shared issuer and key boundary; unmodified default token must be unusable. |

### 7.3 Excluded Approaches

- Separate Applications per cluster, Client ID allowlists as cluster identifiers, and `app.profile.temporal_cluster`: incompatible with the single-Application requirement.
- Cluster-specific scopes and scope-conditioned claims: deliberately excluded as candidate designs. Custom scopes are supported by Okta and could distinguish tokens when requested separately, but they do not establish callback-based or independent resource binding; the shared client can request another cluster's scope if policy permits.
- Resource Indicators in ordinary Authorization Code Flow: excluded because support in the target Okta flow and UI is not established here.

## 8. Security and Test Plan

| Test | Expected result |
|---|---|
| Prod token presented to Prod | Proceed to ACL only after all checks |
| Dev token presented to Prod | Reject before ACL |
| Wrong issuer, audience or signature | Reject |
| Expired token / unsupported algorithm | Reject |
| ID Token presented to Access Token validator (and vice versa) | Reject |
| Missing required human identity / machine-only Access Token | Reject |
| B1: absent, unknown or wrong callback claim | Reject |
| B2: unmodified default audience | Reject |
| B1/B2: Hook unavailable or returns invalid patch | No usable token for an incorrect cluster; confirm actual behavior |
| B1/B2: refresh with original callback | Preserve original cluster binding |
| B1/B2: missing original callback or attempted cluster switch on refresh | Reject or require reauthentication |
| Valid token but missing ACL permissions | Deny operation |
| ACL unavailable | Fail closed |
| Signing key rotation | Accept valid tokens after trusted key refresh |

Local JWT validation does not immediately detect revocation or account/application assignment changes. Use appropriate token lifetimes and consider introspection if immediate revocation is required. Access Tokens from the Okta Org Authorization Server are for Okta APIs, not Temporal's API; use a Custom Authorization Server.

Shared client credentials remain a common trust boundary in every solution. Separate Authorization Servers isolate issuer and signing domains but do not, by themselves, prohibit a holder of the shared client credentials from initiating an otherwise permitted authorization flow against another issuer. Callback-derived claims also do not prove the identity of a physical UI Server.

## 9. Recommendation and Open Items

1. **Preferred: A1 (Access Token + dedicated Authorization Server).** If Okta permits multiple Custom Authorization Servers, this is the cleanest resource-level design without a new service.
2. **Compatibility alternative: A2 (ID Token + dedicated Authorization Server).** Use this if retaining ID Token forwarding and the current email-based ACL is important. Explicitly enforce issuer and client audience.
3. **If only one Authorization Server is allowed:** evaluate B1 or B2 in a PoC. Prefer B2 if dynamic Access Token audience issuance and refresh are confirmed; choose B1 if retaining ID Tokens or an explicit callback claim is necessary.

Open items:

- Confirm Okta entitlement, ability to create additional Custom Authorization Servers, and policy administration rights.
- Confirm actual token claims and issuer-specific JWKS in Dev/Prod.
- Verify whether email or stable Okta UID is the desired ACL key.
- Verify deployed Temporal UI and Server versions and existing explicit issuer validation.
- For Hook options, capture initial authorization-code and refresh hook contexts; test patching, signing, audience validation, and failure cases before approving production use.

All URLs, IDs and token payloads in this document are illustrative. Proposed Frontend YAML and Go interfaces are not native Temporal schemas or tested code. The Hook options are documented capabilities combined into a proposed design; they have not been tested in the company's Okta environment.

## 10. Official References

### Okta — Authorization Servers and Validation

- [Authorization servers][okta-as]: server purpose, independent issuer and signing key, Org vs. Custom Authorization Server.
- [API Access Management][okta-api]: using a single OAuth client with different Authorization Servers.
- [Create an authorization server][okta-create]: configure audience, claims, scopes and access policies.
- [Create an authorization server — configuration steps][okta-create-server]: specifically documents the Audience field used as the default Access Token audience (primary reference for Solution A1).
- [Configure an access policy][okta-policy]: associate the shared Application with issuance policies.
- [Validate Access Tokens][okta-access-validation]: Resource Server JWT and audience verification.
- [Validate ID tokens][okta-id-validation]: issuer, client audience and OIDC validation requirements.
- [OpenID Connect & OAuth 2.0 reference][okta-oauth]: ID/Access Token payloads and claim definitions.

### Okta — Custom Claims and Inline Hooks

- [Customize tokens returned from Okta with custom claims][okta-claims]: adding claims to ID Tokens and Access Tokens.
- [Okta Expression Language][okta-el]: supported user, application and granted-scope expressions; no documented general callback request object.
- [Token Inline Hook implementation guide][okta-hook]: implement and configure the Hook service.
- [Modify token claims based on authorize request parameters][okta-hook-request]: official request-context and refresh-grant examples; primary evidence for callback-based proposals.
- [Token Hook response model][okta-hook-patch]: patch commands and documented Access Token `aud` modification capability (not ID Tokens).
- [Inline hooks][okta-hook-concepts]: hook behavior, including returning the original token on certain failures.
- [Hook security][okta-hook-security]: authenticate and secure hook requests.
- [Authorization Code Flow][okta-code]: OAuth redirect and token exchange.

### Temporal

- [Web UI environment variables][temporal-ui]: provider URL, callback URL, scopes and bearer token selection.
- [Server ClaimMapper source][temporal-mapper].
- [Server configuration source][temporal-config].

[okta-as]: https://developer.okta.com/docs/concepts/auth-servers/
[okta-api]: https://developer.okta.com/docs/concepts/api-access-management/
[okta-create]: https://developer.okta.com/docs/guides/customize-authz-server/main/
[okta-create-server]: https://developer.okta.com/docs/guides/customize-authz-server/main/#create-an-authorization-server
[okta-policy]: https://developer.okta.com/docs/guides/configure-access-policy/main/
[okta-access-validation]: https://developer.okta.com/docs/guides/validate-access-tokens/dotnet/main/
[okta-id-validation]: https://developer.okta.com/docs/guides/validate-id-tokens/main/
[okta-oauth]: https://developer.okta.com/docs/api/openapi/okta-oauth/guides/overview
[okta-claims]: https://developer.okta.com/docs/guides/customize-tokens-returned-from-okta/main/
[okta-el]: https://developer.okta.com/docs/reference/okta-expression-language/#expressions-for-oauth-20-oidc-custom-claims
[okta-hook]: https://developer.okta.com/docs/guides/token-inline-hook/main/
[okta-hook-request]: https://support.okta.com/help/s/article/how-to-use-token-inline-hooks-to-add-modify-claims-based-on-parameters-included-in-an-authorize-request?language=en_US
[okta-hook-patch]: https://developer.okta.com/okta-sdk-java/20.0.1/apidocs/com/okta/sdk/resource/model/TokenHookResponseCommandsInnerValueInner.html
[okta-hook-concepts]: https://developer.okta.com/docs/concepts/inline-hooks/
[okta-hook-security]: https://developer.okta.com/docs/guides/secure-hooks/main/
[okta-code]: https://developer.okta.com/docs/guides/implement-grant-type/authcode/main/
[temporal-ui]: https://docs.temporal.io/references/web-ui-environment-variables
[temporal-mapper]: https://github.com/temporalio/temporal/blob/main/common/authorization/claim_mapper.go
[temporal-config]: https://github.com/temporalio/temporal/blob/main/common/config/config.go
