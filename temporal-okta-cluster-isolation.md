# Temporal Cluster Isolation with Okta SSO

## 1. Background and Objectives

The company operates multiple self-hosted Temporal clusters and uses Okta as the identity provider for human users. Temporal Frontend already verifies JWT signatures using a JWKS provider. However, a valid signature alone does not establish that a token is intended for a particular cluster.

The objective is to reject a valid Dev token at the Prod Frontend before looking up user permissions.

- Support Web UI SSO using Authorization Code Flow and CLI login using Device Authorization Flow.
- Validate tokens locally at Temporal Frontend.
- Extract a verified user identifier (corporate email or Okta user ID).
- Keep namespace-level authorization in Cassandra ACL, independently of Okta.
- Keep Okta human authentication independent of SPIRE workload authentication.

| Component | Responsibility |
|---|---|
| Okta Application | OAuth client registration, application assignment and login eligibility |
| Okta Authorization Server | Token issuance, audience, claims, access policies |
| Temporal UI Server / CLI | Obtain, refresh and forward tokens |
| Frontend Token Validator | Validate credentials and cluster binding |
| ClaimMapper / PermissionModel | Extract verified identity and retrieve Cassandra ACL permissions |
| Authorizer | Authorize requested Temporal API operations |

## 2. Token Types and Claims

| Property | ID Token | Access Token |
|---|---|---|
| Primary purpose | User authentication | Resource access |
| Intended consumer | OIDC client | Resource server |
| `iss` | Authorization Server issuer | Authorization Server issuer |
| `aud` | OIDC Application Client ID | Resource audience configured on the Custom Authorization Server |
| `cid` | Not a standard ID Token claim | Client ID of the OAuth client that obtained the token |
| `sub` | OIDC subject identifier | Configurable subject; typically the login name for user-bound tokens |
| `uid` | Not normally included | Okta user ID for user-bound tokens |
| `email` | Standard OIDC profile claim, subject to inclusion rules | Can be added as a custom claim |
| `scp` | Not normally included | Granted OAuth scopes |
| `nonce` | Login-time correlation, when applicable | Not applicable |
| Custom claims | Supported | Supported |
| Recommended for backend API access | No | Yes |

An Access Token is preferable for Temporal Frontend because Frontend acts as a resource server. An ID Token may still be used by the UI for login and session management even when the Access Token is forwarded to Frontend.

`aud` identifies the intended recipient; `cid` identifies the OAuth client. They are not interchangeable. CID-based isolation depends on a trusted client-to-cluster mapping.

### 2.1 Can ID Tokens Be Customized?

Yes. Okta supports custom claims in both ID Tokens and Access Tokens through a Custom Authorization Server. Claims can be derived from user attributes, application profile attributes, group membership, and supported Okta Expression Language expressions.

| Custom claim | Example expression | Purpose |
|---|---|---|
| `temporal_cluster` | `app.profile.temporal_cluster` | Cluster identifier |
| `employee_id` | `user.employeeNumber` | Employee identifier, if available |
| `department` | `user.department` | Department |
| `email` | `user.email` | Corporate email, when custom inclusion is needed |

For an ID Token custom cluster claim, navigate to **Security → API → Authorization Servers → Claims → Add Claim**.

| Setting | Value |
|---|---|
| Name | `temporal_cluster` |
| Include in token type | ID Token |
| Inclusion | Always |
| Value type | Expression |
| Value | `app.profile.temporal_cluster` |
| Scope inclusion | Any scope, where applicable |

Example:

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "prod_ui_client",
  "sub": "00u123456789",
  "email": "alice@company.com",
  "temporal_cluster": "prod",
  "exp": 1796203600
}
```

Important limitations:

- A customized ID Token is still an ID Token, not an Access Token.
- Its standard `aud` must identify the OIDC client. Ordinary custom claim configuration cannot replace it with an arbitrary resource audience.
- A cluster claim supplements rather than replaces audience validation.
- The OIDC client must perform the applicable login-time checks, including nonce validation when required.
- Org Authorization Servers have more limited claim customization capabilities, such as group claims. Use a Custom Authorization Server for the general-purpose custom claims described here.

Official references: [Customize tokens with custom claims](https://developer.okta.com/docs/guides/customize-tokens-returned-from-okta/main/), [Okta Expression Language](https://developer.okta.com/docs/reference/okta-expression-language/), and [Authorization Servers](https://developer.okta.com/docs/concepts/auth-servers/).

## 3. Proposed Solutions

| Solution | Token Type | Cluster Isolation Mechanism |
|---|---|---|
| A | ID Token | Application Client ID in `aud` |
| B | Access Token | Cluster-specific issuer and resource audience |
| C | Access Token | Application Client ID in `cid` |
| D1 | Access Token | Custom `temporal_cluster` claim |
| D2 | ID Token | Application audience plus custom `temporal_cluster` claim |

Examples assume two clusters (Dev and Prod), each with a Web UI and a CLI. Client IDs and URLs are illustrative. Okta generates actual Client IDs and Authorization Server IDs.

### 3.1 Common Application Configuration

| Application | Type | Example Client ID |
|---|---|---|
| Temporal Dev UI | Web | `dev_ui_client` |
| Temporal Dev CLI | Native | `dev_cli_client` |
| Temporal Prod UI | Web | `prod_ui_client` |
| Temporal Prod CLI | Native | `prod_cli_client` |

Configure Authorization Code Flow for UI clients, Device Authorization Flow for CLI clients, application assignments, and appropriate Authorization Server access policies. Configure registered redirect URIs, client authentication and PKCE as applicable to the selected flow. Request `openid` for OIDC and `profile` / `email` when needed; request `offline_access` when refresh tokens are required and enabled. Confirm that the chosen Device Authorization Flow returns the required token type.

### 3.2 Solution A: ID Token with Application-Specific Audience

**Token type:** ID Token.

**Design:** Use one shared Authorization Server and separate OIDC applications for each cluster. Okta automatically sets ID Token `aud` to the Client ID. Each Frontend accepts only its own cluster's Client IDs as audiences.

#### Okta Configuration

- Use a shared issuer, for example `https://company.okta.com/oauth2/default`.
- Register the applications described in Section 3.1.
- Configure application assignments and access policies.
- Configure email inclusion if email is the ACL identity.
- No custom cluster claim is required.

#### Token Example

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "prod_ui_client",
  "sub": "00u123456789",
  "email": "alice@company.com",
  "exp": 1796203600
}
```

#### Temporal UI Configuration

```bash
TEMPORAL_AUTH_ENABLED=true
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/default
TEMPORAL_AUTH_CLIENT_ID=prod_ui_client
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=true
```

The CLI login helper must select the ID Token from the token response.

#### Frontend Configuration (Proposed Custom Schema)

```yaml
okta:
  tokenType: id_token
  issuer: https://company.okta.com/oauth2/default
  jwksURL: https://company.okta.com/oauth2/default/v1/keys
  allowedAudiences:
    - prod_ui_client
    - prod_cli_client
  identityClaim: email
```

#### Validation and Implementation

```python
claims = validate_id_token_for_frontend(token)
require(claims.iss == expected_issuer)
require(valid_id_audience(claims, allowed_audiences))
user_id = require_string_claim(claims, "email")
return permission_model.get_permissions(user_id)
```

The validator must verify the signature, lifetime and ID Token profile. For multiple audiences, apply OIDC audience and authorized-party rules rather than blindly accepting any matching value. The OIDC client remains responsible for login-time checks, including nonce validation where applicable.

| Incoming audience | Dev Frontend | Prod Frontend |
|---|---|---|
| `dev_ui_client` / `dev_cli_client` | Accept | Reject |
| `prod_ui_client` / `prod_cli_client` | Reject | Accept |

**Limitation:** ID Tokens are intended for OIDC clients rather than independent resource servers. This option is primarily for compatibility with existing deployments.

### 3.3 Solution B: Access Token with Cluster-Specific Audience

**Token type:** Access Token.

**Design:** Create one Custom Authorization Server per cluster. Each has a distinct issuer, resource audience, signing-key boundary and access policies. UI and CLI may use different Client IDs while sharing the same resource audience.

#### Okta Configuration

Navigate to **Security → API → Authorization Servers → Add Authorization Server**.

| Property | Dev | Prod |
|---|---|---|
| Name | temporal-dev | temporal-prod |
| Audience | `api://temporal-dev` | `api://temporal-prod` |
| Issuer path | `/oauth2/aus_dev` | `/oauth2/aus_prod` |
| JWKS path | `/oauth2/aus_dev/v1/keys` | `/oauth2/aus_prod/v1/keys` |
| Allowed clients | Dev UI / CLI | Prod UI / CLI |

Configure access policies and rules for allowed clients, grant types, users and token lifetimes. Add an optional custom email claim when needed. Additional Custom Authorization Servers may have licensing implications.

#### Token Example

```json
{
  "iss": "https://company.okta.com/oauth2/aus_prod",
  "aud": "api://temporal-prod",
  "cid": "prod_ui_client",
  "uid": "00u123456789",
  "sub": "alice@company.com",
  "exp": 1796203600
}
```

#### Temporal UI Configuration

```bash
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/aus_prod
TEMPORAL_AUTH_CLIENT_ID=prod_ui_client
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=false
```

UI and CLI both forward the Access Token.

#### Frontend Configuration (Proposed Custom Schema)

```yaml
okta:
  tokenType: access_token
  issuer: https://company.okta.com/oauth2/aus_prod
  jwksURL: https://company.okta.com/oauth2/aus_prod/v1/keys
  audience: api://temporal-prod
  allowedClientIDs:
    - prod_ui_client
    - prod_cli_client
  identityClaim: uid
```

#### Validation and Implementation

```python
claims = validate_access_token(token)
require(claims.iss == expected_issuer)
require(audience_matches(claims.aud, expected_audience))
if client_id_validation_enabled:
    require(claims.cid in allowed_client_ids)
user_id = require_string_claim(claims, "uid")
return permission_model.get_permissions(user_id)
```

The primary isolation mechanism is the resource-specific issuer and audience. Client ID validation is an additional restriction. Use trusted issuer-specific JWKS.

| Incoming resource audience | Dev Frontend | Prod Frontend |
|---|---|---|
| `api://temporal-dev` | Accept | Reject |
| `api://temporal-prod` | Reject | Accept |

### 3.4 Solution C: Access Token with Client ID Validation

**Token type:** Access Token.

**Design:** Use a shared Custom Authorization Server and distinct OIDC applications for each cluster. Access Tokens share the same issuer and audience, but contain different signed `cid` claims. Each Frontend maintains a cluster-specific Client ID allowlist.

#### Okta Configuration

| Property | Value |
|---|---|
| Authorization Server | Shared Temporal server |
| Issuer | `https://company.okta.com/oauth2/default` |
| Audience | `api://temporal` |
| JWKS endpoint | `/oauth2/default/v1/keys` |
| Applications | Separate Dev/Prod UI and CLI applications |

Configure independent application assignments and access policies. If an existing shared Authorization Server serves other APIs, do not change its audience without assessing the impact; create a shared Temporal-specific server if necessary.

#### How CID Is Generated

`cid` is a built-in Okta Access Token claim. No custom claim configuration is required. Okta automatically generates a Client ID when an OIDC application is registered. The client supplies this ID during the OAuth flow, and Okta includes it in the signed Access Token after validating the request.

For example, a UI authorization request includes:

```http
GET /oauth2/default/v1/authorize?client_id=prod_ui_client&response_type=code&scope=openid%20email&redirect_uri=...&state=...
```

This is an abbreviated request, not a complete OAuth implementation. For Device Authorization Flow, the CLI also supplies its registered Client ID during device authorization and token requests.

A Client ID is public information, not a secret. The `cid` claim proves which registered client obtained the token according to Okta; it does not prove that the current API request originates from that client process.

#### Token Example

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "api://temporal",
  "cid": "prod_ui_client",
  "uid": "00u123456789",
  "sub": "alice@company.com",
  "exp": 1796203600
}
```

#### Temporal UI Configuration

```bash
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/default
TEMPORAL_AUTH_CLIENT_ID=prod_ui_client
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=false
```

#### Frontend Configuration (Proposed Custom Schema)

```yaml
okta:
  tokenType: access_token
  issuer: https://company.okta.com/oauth2/default
  jwksURL: https://company.okta.com/oauth2/default/v1/keys
  audience: api://temporal
  allowedClientIDs:
    - prod_ui_client
    - prod_cli_client
  identityClaim: uid
```

#### Validation and Implementation

```python
claims = validate_access_token(token)
require(claims.iss == expected_issuer)
require(audience_matches(claims.aud, expected_audience))
require(claims.cid in allowed_client_ids)
user_id = require_string_claim(claims, "uid")
return permission_model.get_permissions(user_id)
```

| Incoming CID | Dev Frontend | Prod Frontend |
|---|---|---|
| `dev_ui_client` / `dev_cli_client` | Accept | Reject |
| `prod_ui_client` / `prod_cli_client` | Reject | Accept |
| Unknown or missing CID | Reject | Reject |

CID identifies the client rather than the resource. This approach provides logical cluster isolation only when each Client ID is bound to a single isolation domain. Maintain disjoint allowlists and enforce Okta application assignments and issuance policies.

Official reference: [Validate Access Tokens in Go](https://developer.okta.com/docs/guides/validate-access-tokens/go/main/).

### 3.5 Solution D1: Access Token with Custom Cluster Claim

**Token type:** Access Token.

**Design:** Use a shared Custom Authorization Server and derive a custom `temporal_cluster` claim from administrator-controlled application profile attributes. Move the client-to-cluster mapping from Temporal into Okta.

#### Okta Configuration

1. Create independent OIDC applications as described in Section 3.1.
2. Configure application profile attributes using the Okta Apps API. The following is a profile fragment, not a complete application update request:

```json
{
  "profile": {
    "temporal_cluster": "prod"
  }
}
```

| Application | Profile attribute `temporal_cluster` |
|---|---|
| Dev UI / CLI | `dev` |
| Prod UI / CLI | `prod` |

3. Navigate to **Security → API → Authorization Servers → Claims → Add Claim**.

| Setting | Value |
|---|---|
| Name | `temporal_cluster` |
| Include in token type | Access Token |
| Value type | Expression |
| Value | `app.profile.temporal_cluster` |
| Include in | Any scope |

4. Use **Token Preview** to verify claims for each application and token type. Also test actual UI and CLI token responses.

Only trusted administrators may change the profile attribute. Users must not be able to choose an arbitrary cluster value in the token request.

#### Token Example

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "api://temporal",
  "cid": "prod_ui_client",
  "uid": "00u123456789",
  "sub": "alice@company.com",
  "temporal_cluster": "prod",
  "exp": 1796203600
}
```

The custom claim does not replace `aud` or `cid`.

#### Temporal UI Configuration

```bash
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/default
TEMPORAL_AUTH_CLIENT_ID=prod_ui_client
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=false
```

No additional cluster parameter is required in the OAuth request.

#### Frontend Configuration (Proposed Custom Schema)

```yaml
okta:
  tokenType: access_token
  issuer: https://company.okta.com/oauth2/default
  jwksURL: https://company.okta.com/oauth2/default/v1/keys
  audience: api://temporal
  expectedCluster: prod
  identityClaim: uid
```

#### Validation and Implementation

```python
claims = validate_access_token(token)
require(claims.iss == expected_issuer)
require(audience_matches(claims.aud, expected_audience))
require(claims.temporal_cluster == expected_cluster)
if client_id_validation_enabled:
    require(claims.cid in allowed_client_ids)
user_id = require_string_claim(claims, "uid")
return permission_model.get_permissions(user_id)
```

| Cluster claim | Dev Frontend | Prod Frontend |
|---|---|---|
| `dev` | Accept | Reject |
| `prod` | Reject | Accept |
| Unknown or missing | Reject | Reject |

Adding clients does not require Frontend configuration updates if no additional CID allowlist is used. Incorrect profile configuration can compromise isolation; changing a profile does not immediately invalidate previously issued tokens.

Official technical basis: [Customize tokens with custom claims](https://developer.okta.com/docs/guides/customize-tokens-returned-from-okta/main/), particularly the sections on adding custom claims and including app-specific information in a custom claim. See also [Okta Apps API](https://developer.okta.com/docs/api/openapi/okta-management/management/tag/Application/).

### 3.6 Solution D2: ID Token with Custom Cluster Claim

**Token type:** ID Token.

**Design:** Combine Solution A with a custom cluster claim. Validate both the application-specific audience and the cluster claim. The standard audience remains the OIDC Client ID.

#### Okta Configuration

Use the same Application Profile setup as D1, but configure an ID Token claim:

| Setting | Value |
|---|---|
| Name | `temporal_cluster` |
| Include in token type | ID Token |
| Inclusion | Always |
| Value type | Expression |
| Value | `app.profile.temporal_cluster` |
| Scope inclusion | Any scope, where applicable |

Use Token Preview and actual login responses to confirm the claim is included.

#### Token Example

```json
{
  "iss": "https://company.okta.com/oauth2/default",
  "aud": "prod_ui_client",
  "sub": "00u123456789",
  "email": "alice@company.com",
  "temporal_cluster": "prod",
  "exp": 1796203600
}
```

#### Temporal UI Configuration

```bash
TEMPORAL_AUTH_PROVIDER_URL=https://company.okta.com/oauth2/default
TEMPORAL_AUTH_CLIENT_ID=prod_ui_client
TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER=true
```

#### Frontend Configuration (Proposed Custom Schema)

```yaml
okta:
  tokenType: id_token
  issuer: https://company.okta.com/oauth2/default
  jwksURL: https://company.okta.com/oauth2/default/v1/keys
  allowedAudiences:
    - prod_ui_client
    - prod_cli_client
  expectedCluster: prod
  identityClaim: email
```

#### Validation and Implementation

```python
claims = validate_id_token_for_frontend(token)
require(claims.iss == expected_issuer)
require(valid_id_audience(claims, allowed_audiences))
require(claims.temporal_cluster == expected_cluster)
user_id = require_string_claim(claims, "email")
return permission_model.get_permissions(user_id)
```

| Audience | Cluster claim | Prod Frontend |
|---|---|---|
| `prod_ui_client` | `prod` | Accept |
| `prod_cli_client` | `prod` | Accept |
| `prod_ui_client` | `dev` | Reject |
| `dev_ui_client` | `prod` | Reject |
| `prod_ui_client` | Missing | Reject |

D2 adds another cluster-binding constraint but retains ID Token limitations for resource-server access. Prefer D1 for new API authentication designs.

In all examples, acceptance means passing authentication and cluster checks, not being granted Temporal permissions.

## 4. Solution Comparison

### 4.1 Functional Comparison

| Property | A | B | C | D1 | D2 |
|---|---|---|---|---|---|
| Token type | ID Token | Access Token | Access Token | Access Token | ID Token |
| Authorization Server | Shared | Per cluster | Shared | Shared | Shared |
| Audience | Client ID | Cluster resource | Shared resource | Shared resource | Client ID |
| Cluster binding | `aud` | `iss` + `aud` | `cid` | Custom claim | `aud` + custom claim |
| Custom cluster claim | No | No | No | Yes | Yes |
| Client allowlist | As audiences | Optional | Required | Optional | As audiences |
| Separate signing-key boundary | No | Yes | No | No | No |
| Access Token resource-server model | No | Yes | Yes | Yes | No |
| Resource-specific standard audience | No | Yes | No | No | No |
| Okta configuration complexity | Low | High | Low | Medium | Medium |
| Additional Frontend cluster logic | Audience allowlist | Minimal | CID validation | Custom claim validation | Audience + custom claim |

### 4.2 Pros and Cons

| Solution | Pros | Cons |
|---|---|---|
| A: ID Token Audience | Simple configuration; built-in client audience; convenient profile extraction; compatible with existing ID Token forwarding. | ID Token is not intended for API access; UI and CLI require distinct accepted audiences; login-context and token-substitution considerations. |
| B: Dedicated Authorization Server | Standard resource-level isolation; unique issuer and audience; separate signing keys and policies; multiple clients share a resource audience. | More Authorization Servers; administration and policy duplication; possible licensing costs. |
| C: Access Token CID | Shared Authorization Server; built-in CID; no custom cluster claim; simple implementation; independent application assignments. | Client-level rather than resource-level isolation; maintain disjoint Client ID allowlists; shared issuer and signing-key boundary. |
| D1: Access Token Custom Claim | Explicit cluster identifier; centralized mapping in Okta; adding clients may not require Frontend changes; Access Token usage. | Additional claim and profile configuration; trust in correct Okta administration; shared issuer and signing-key boundary. |
| D2: ID Token Custom Claim | Explicit cluster identifier; additional cluster constraint; compatible with existing ID Token forwarding. | Retains ID Token limitations; requires audience and custom claim checks; extra configuration and limited benefit over A. |

### 4.3 Configuration Scalability

Assuming N clusters, one UI and one CLI application per cluster, and independent Client IDs:

| Configuration item | A | B | C | D1 | D2 |
|---|---|---|---|---|---|
| Authorization Servers | 1 | N | 1 | 1 | 1 |
| OIDC Applications | 2N | 2N | 2N | 2N | 2N |
| Resource audiences | N/A | N | 1 | 1 | N/A |
| Custom cluster claim definitions | 0 | 0 | 0 | 1 | 1 |
| Application profile cluster attributes | 0 | 0 | 0 | 2N | 2N |
| Required Frontend client/audience allowlist entries | 2N | Optional | 2N | Optional | 2N |

For 10 clusters, B requires 10 Authorization Servers; the other approaches require one shared server under these assumptions. All use 20 applications. These counts exclude existing enterprise infrastructure and optional identity claims.

## 5. User Identity and Cassandra ACL Integration

Cluster binding establishes whether a token is acceptable at the current Frontend. Identity extraction determines whose permissions should be loaded. Authorization determines whether an operation is permitted.

| Claim | Example | Pros | Cons |
|---|---|---|---|
| `uid` | `00u123456789` | Stable Okta user identifier | Not human-readable |
| `sub` | `alice@company.com` | Built-in claim | Meaning differs between ID and Access Tokens; Access Token subject is configurable |
| `email` | `alice@company.com` | Human-readable, convenient for GitOps ACL | May change or be reassigned; may require custom inclusion |

Prefer a stable user identifier when practical. If the existing ACL uses email, add an explicit Access Token email claim. Requesting the `email` scope alone does not guarantee the Access Token contains email.

### 5.1 Add Email to Access Tokens

**Security → API → Authorization Servers → Claims → Add Claim**

| Setting | Value |
|---|---|
| Name | `email` |
| Include in token type | Access Token |
| Value type | Expression |
| Value | `user.email` |
| Include in | Any scope |

This applies to B, C and D1. It avoids per-request UserInfo calls. ID Tokens can likewise include custom identity claims, such as `employee_id` derived from `user.employeeNumber`, if the attribute exists.

### 5.2 ACL Lookup

```sql
SELECT namespace, role_name
FROM tata.user_permissions
WHERE user_id = 'alice@company.com'
  AND user_type = 'Human';
```

The PermissionModel combines direct user permissions and inherited group permissions. Okta does not need to store Temporal namespace roles.

### 5.3 Identity Domain

For OIDC subject-based identity, use `(issuer, subject)`. If several Authorization Servers belong to the same Okta organization and share an ACL identity domain, a trusted organization identifier combined with `uid` may be more appropriate. Do not assume that ID Token `sub` and Access Token `sub` are equivalent. Define canonical identity mapping explicitly and avoid collisions between different Okta organizations.

## 6. Temporal Frontend Implementation

### 6.1 Request Flow

```mermaid
sequenceDiagram
    participant C as UI Server or CLI
    participant O as Okta
    participant F as Temporal Frontend
    participant P as PermissionModel
    participant D as Cassandra ACL
    participant A as Authorizer
    C->>O: OAuth login and token request
    O-->>C: ID Token and/or Access Token
    C->>F: gRPC request with selected Bearer Token
    F->>F: Verify signature, issuer, audience, lifetime and token profile
    F->>F: Validate cluster binding and extract identity
    alt Authentication or cluster validation fails
        F-->>C: Reject request
    else Verified human identity
        F->>P: Get permissions for verified identity
        P->>D: Query user and group permissions
        D-->>P: ACL records
        P-->>F: Effective permissions
        F->>A: Evaluate namespace, role and API
        A-->>F: Allow or deny
        F-->>C: API result or permission denied
    end
```

SPIRE workload authentication follows an independent validation path and converges at verified identity and permission retrieval. X.509-SVIDs do not carry a JWT audience; JWT-SVIDs use their own audience validation rules.

### 6.2 Common Validation Requirements

| Validation | Requirement |
|---|---|
| Signature | Verify with trusted issuer-specific JWKS |
| Algorithm | Restrict to explicitly supported algorithms |
| Issuer | Exact match against trusted configured issuer |
| Audience | Validate expected resource or application audience |
| Expiration | Require and reject expired tokens |
| Not before | Validate when present |
| Issued at | Require where applicable and reject unreasonable future timestamps |
| Token profile | Enforce mutually exclusive ID/Access Token validation rules |
| Cluster binding | Validate according to configured strategy |
| Human identity | Require expected verified user identity; reject machine-only credentials |

Select the expected token profile using trusted server configuration. Do not accept a token based on unverified claims. ID and Access Tokens may share signing keys; use distinct audience and required-claim rules to prevent token substitution. Do not assume a JWT header `typ` alone distinguishes token types.

### 6.3 Proposed Go Interfaces

```go
type TokenValidator interface {
    Validate(ctx context.Context, rawToken string) (*VerifiedToken, error)
}

type ClusterBindingValidator interface {
    Validate(token *VerifiedToken) error
}

type IdentityExtractor interface {
    Extract(token *VerifiedToken) (*Identity, error)
}

type PermissionModel interface {
    GetPermissions(ctx context.Context, identity Identity) (*Permissions, error)
}

type VerifiedToken struct {
    Issuer          string
    Audiences       []string
    Subject         string
    ClientID        string
    UserID          string
    Email           string
    TemporalCluster string
    ExpiresAt       time.Time
}
```

| Implementation | Solution |
|---|---|
| IDAudienceValidator | A |
| ResourceAudienceValidator | B |
| ClientIDValidator | C |
| ClusterClaimValidator | D1 |
| IDClusterClaimValidator | D2 |

### 6.4 Proposed Unified Configuration

Example for Solution C:

```yaml
clusterID: temporal-prod
authentication:
  okta:
    enabled: true
    tokenType: access_token
    issuer: https://company.okta.com/oauth2/default
    jwks:
      url: https://company.okta.com/oauth2/default/v1/keys
      refreshInterval: 5m
    validation:
      allowedAlgorithms: [RS256]
      clockSkew: 30s
      audience: api://temporal
    clusterBinding:
      strategy: client_id
      allowedClientIDs:
        - prod_ui_client
        - prod_cli_client
    identity:
      claim: email
      userType: Human
```

| Strategy | Solution |
|---|---|
| `id_token_audience` | A |
| `resource_audience` | B |
| `client_id` | C |
| `access_token_cluster_claim` | D1 |
| `id_token_cluster_claim` | D2 |

Example D1 binding fragment:

```yaml
clusterBinding:
  strategy: access_token_cluster_claim
  claim: temporal_cluster
  expectedValue: prod
```

Example D2 binding fragment:

```yaml
validation:
  allowedAudiences:
    - prod_ui_client
    - prod_cli_client
clusterBinding:
  strategy: id_token_cluster_claim
  claim: temporal_cluster
  expectedValue: prod
```

These are proposed custom schemas, not native Temporal configuration.

### 6.5 Native Temporal Support

Temporal Server provides audience validation in its default JWT ClaimMapper configuration. Example:

```yaml
global:
  authorization:
    jwtKeyProvider:
      keySourceURIs:
        - https://company.okta.com/oauth2/default/v1/keys
      refreshInterval: 5m
    claimMapper: default
    authorizer: default
    audience: api://temporal
```

Additional custom implementation is required for Cassandra ACL integration, independent Okta/SPIRE validation, client allowlists and custom cluster claims. Verify issuer enforcement, audience behavior and native configuration against the deployed Temporal version.

### 6.6 Temporal UI Token Selection

| Solution | `TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER` |
|---|---|
| A | true |
| B | false |
| C | false |
| D1 | false |
| D2 | true |

Verify environment variable support in the deployed UI Server version. For the CLI, explicitly select the corresponding token returned by the login helper.

## 7. Security Considerations

| Risk | Mitigation |
|---|---|
| Cross-cluster token usage | Validate cluster binding before ACL lookup |
| Unrelated OAuth client | Validate client allowlist or trusted cluster mapping; restrict issuance |
| Incorrect recipient | Validate audience |
| Untrusted issuer | Validate issuer and bind it to trusted JWKS |
| Token substitution | Use mutually exclusive token validation profiles |
| Token modification | Verify JWT signature |
| Token theft and replay | TLS, secure token storage and short token lifetimes |
| Immediate revocation required | Consider token introspection or an explicit revocation mechanism |
| JWKS outage or rotation | Cache trusted keys with bounded refresh and reject unverifiable tokens |
| Missing cluster or identity claim | Reject |
| Incorrect application mapping | Restrict and audit administrative configuration changes |
| Email reassignment | Prefer stable user identifiers |
| ACL unavailable | Fail closed |

Local JWT validation does not automatically detect revocation, assignment removal or Application Profile changes. Previously issued tokens may remain valid until expiration. CID validation does not sender-constrain a bearer token. Human authentication must reject machine-only tokens.

Use a Custom Authorization Server for Access Token-based solutions. Org Authorization Server Access Tokens are intended for Okta APIs and should not be independently validated by Temporal as application API credentials.

## 8. Test Plan

| Test case | Expected result |
|---|---|
| Valid Prod UI/CLI token → Prod Frontend | Proceed to ACL |
| Valid Dev token → Prod Frontend | Reject |
| Token from unrelated application | Reject under configured issuance/binding policy |
| Incorrect issuer or audience | Reject |
| Incorrect or missing CID in C | Reject |
| Incorrect or missing cluster claim in D1/D2 | Reject |
| Correct cluster claim but incorrect audience | Reject |
| Modified, expired or unverifiable token | Reject |
| Unsupported signing algorithm | Reject |
| Missing identity claim | Reject |
| ID Token substituted for Access Token, or vice versa | Reject |
| Client Credentials token on human path | Reject |
| Valid token without ACL permissions | Permission denied |
| Valid token with read-only permissions | Allow permitted read operations only |
| Cassandra unavailable | Fail closed |
| JWKS temporarily unavailable | Use valid cached trusted keys where possible |
| Signing key rotation | Refresh keys and accept verifiable tokens |

## 9. Recommendation

- **Initial implementation: C.** Use Access Tokens, a shared Custom Authorization Server and cluster-specific CID allowlists. It minimizes Okta configuration changes without requiring custom cluster claims. Add an email claim if required by the current ACL.
- **Preferred resource-level architecture: B.** Use dedicated Authorization Servers where stronger isolation, resource-specific audiences or independent signing keys and policies are required.
- **Centralized mapping: D1.** Use a trusted custom cluster claim when mapping maintenance should be centralized in Okta rather than Frontend allowlists.
- **Compatibility: A or D2.** Retain ID Token forwarding when necessary for an existing deployment. A is simpler; D2 adds a cluster claim but does not resolve the fundamental limitations of ID Tokens for API access.

| Requirement | Preferred solution |
|---|---|
| Minimal Okta configuration changes | C |
| Standard resource-specific audience | B |
| Separate signing-key boundaries | B |
| Centralized cluster mapping | D1 |
| Existing ID Token deployment | A |
| Existing ID Token deployment with custom cluster claim | D2 |
| No custom cluster claims | A, B, C |
| Independent Cassandra ACL | All |

## 10. Open Items and Assumptions

- Confirm Okta licensing and administration permissions for Custom Authorization Servers and custom claims.
- Confirm whether an existing shared audience can be reused without affecting other services.
- Inspect actual ID and Access Tokens for `uid`, `sub`, `email`, `aud` and `cid`.
- Choose a canonical ACL identity and migration strategy if needed.
- Confirm that application assignments, profile changes and issuance policies are independently controlled.
- Confirm the CLI grant flow returns the selected token type.
- Decide whether separate signing-key boundaries or immediate revocation are required.
- Verify configuration names and default ClaimMapper behavior against deployed Temporal versions.

All JWT payloads, Client IDs and issuer URLs are illustrative. Pseudocode and Go interfaces are proposed designs, not production-tested implementations. This document has not been tested against the company's actual Okta tenant or Temporal deployment.

## 11. References

### 11.1 Okta Custom Claims and Application Profiles

- [Customize tokens returned from Okta with custom claims](https://developer.okta.com/docs/guides/customize-tokens-returned-from-okta/main/)
  - Explains adding custom claims to both ID Tokens and Access Tokens.
  - Covers claim inclusion, scope requirements and Token Preview.
  - Relevant sections: **Add a custom claim to a token** and **Include app-specific information in a custom claim**.
  - Primary technical basis for Solutions D1 and D2 and custom email claims.
- [Okta Expression Language](https://developer.okta.com/docs/reference/okta-expression-language/)
  - Reference for user and application attributes and expressions such as `user.email` and `app.profile.temporal_cluster`.
- [Okta Apps API](https://developer.okta.com/docs/api/openapi/okta-management/management/tag/Application/)
  - Reference for configuring application-specific profile attributes and maintaining trusted client-to-cluster mappings.
- [Create an Authorization Server](https://developer.okta.com/docs/guides/customize-authz-server/main/)
  - Configure resource audiences, custom claims, scopes and access policies. Technical basis for B, C, D1 and D2.
- [Okta Authorization Servers](https://developer.okta.com/docs/concepts/auth-servers/)
  - Org vs. Custom Authorization Servers, intended token consumers, customization capabilities and limitations.

### 11.2 Okta Token Validation and OAuth

- [Validate Access Tokens (.NET)](https://developer.okta.com/docs/guides/validate-access-tokens/dotnet/main/): Resource-server JWT validation requirements.
- [Validate Access Tokens (Go)](https://developer.okta.com/docs/guides/validate-access-tokens/go/main/): Go validation examples, including audience and Client ID.
- [Validate ID Tokens](https://developer.okta.com/docs/guides/validate-id-tokens/main/): ID Token issuer, audience and nonce validation.
- [OAuth and OIDC Token Claims](https://developer.okta.com/docs/api/openapi/okta-oauth/guides/overview/): Standard Okta token claims, including CID and UID.
- [API Access Management](https://developer.okta.com/docs/concepts/api-access-management/): OAuth resources, scopes, claims and policies.
- [Configure Access Policies](https://developer.okta.com/docs/guides/configure-access-policy/main/): Token issuance policies and rules.
- [Device Authorization Grant](https://developer.okta.com/docs/guides/device-authorization-grant/main/): CLI authentication flow.
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html): ID Token semantics and validation.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html): Algorithm restrictions, audience validation and cross-JWT confusion.

### 11.3 Temporal

- [Temporal UI Authentication](https://github.com/temporalio/ui/blob/main/AUTHENTICATION.md): UI authentication and token forwarding.
- [Temporal Web UI Configuration](https://docs.temporal.io/references/web-ui-configuration): UI configuration reference.
- [Temporal UI Server](https://github.com/temporalio/ui-server): UI Server configuration and implementation source.
- [Temporal ClaimMapper Source](https://github.com/temporalio/temporal/blob/main/common/authorization/claim_mapper.go): Default JWT ClaimMapper implementation.
- [Temporal Configuration Source](https://github.com/temporalio/temporal/blob/main/common/config/config.go): Native authorization configuration.
- [Temporal Service Configuration](https://docs.temporal.io/references/service-configuration): Server configuration reference.
