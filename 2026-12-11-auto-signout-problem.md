# Temporal UI Permission-Denied Handling

## 1. Problem Statement

### 1.1 Background

Our self-hosted Temporal deployment implements fine-grained access control through:

- OIDC-based user authentication.
- Custom ClaimMapper plugin.
- Custom Authorizer plugin.
- Namespace-level ACL and role-based authorization.

To support UI initialization, our custom Authorizer explicitly allows the following cluster-scoped read-only APIs:

- `ListNamespaces`
- `GetClusterInfo`

This approach follows the official Temporal security recommendations.

Reference:
https://docs.temporal.io/self-hosted-guide/security#system-permissions

However, several usability issues remain when authenticated users attempt to access resources or features for which they do not have sufficient permissions.

### 1.2 Observed Issues

| Issue ID | Issue | Current Behavior | Expected Behavior |
|---|---|---|---|
| I-1 | Namespace visibility | Users can see namespaces they are not authorized to access | Ideally, display only authorized namespaces |
| I-2 | Unauthorized namespace access | Selecting an unauthorized namespace redirects the user to the login page | Display Permission Denied and allow navigation to other namespaces |
| I-3 | Unauthorized Nexus access | Clicking Nexus redirects the user to the login page | Display Permission Denied without interrupting the session |

### 1.3 Problem Classification

These observed issues can be classified into two independent categories:

| Category | Related Issues | Priority |
|---|---|---|
| Permission-aware resource visibility | I-1 | Low |
| Unexpected login redirects on Permission Denied | I-2, I-3 | High |

The second category is the primary concern.

Displaying an unauthorized namespace or feature is acceptable for the initial release, provided that exposing its metadata is consistent with our security requirements.

However, attempting to access an unauthorized resource should not interrupt the user's authenticated session.

### 1.4 Authentication vs. Authorization

| Failure Type | gRPC Status | HTTP Status | Expected UI Behavior |
|---|---|---|---|
| Authentication failure | UNAUTHENTICATED (16) | 401 Unauthorized | Authentication recovery or re-login |
| Authorization failure | PERMISSION_DENIED (7) | 403 Forbidden | Display Permission Denied and preserve the session |

Throughout this document, "Permission Denied" refers to resource-level authorization failures, normally represented by gRPC PERMISSION_DENIED and HTTP 403 Forbidden.

An important compatibility issue is that Temporal Server may also use PERMISSION_DENIED for certain authentication-related failures. This is discussed in Section 3.7.


## 2. Design Principles

### Principle 1: Minimize Changes to Upstream Code

We should minimize modifications to Temporal open-source code.

Ideally, the only internally maintained authorization-related implementations should be:

- Custom ClaimMapper plugin.
- Custom Authorizer plugin.
- Supporting ACL and permission-management modules.

We should avoid maintaining customized versions of:

- Temporal Server core implementation.
- Temporal UI Server.
- Temporal Web UI.

Any necessary modification outside the existing plugin architecture should be small, generic, and suitable for upstream contribution.

### Principle 2: Prefer Configuration over Code Customization

Whenever possible, use existing upstream configuration options instead of modifying source code.

The preferred order is:

1. Existing official configuration.
2. Existing official plugin or extension mechanism.
3. New upstream-supported configuration.
4. Minimal downstream patch as a temporary solution.
5. Long-term fork only when unavoidable.

### Principle 3: Keep Authorization Enforcement on the Server

The custom Authorizer remains the authoritative security boundary.

Temporal UI should not implement an independent ACL model.

A UI behavior change must not:

- Grant additional permissions.
- Bypass the custom Authorizer.
- Convert denied requests into successful responses.
- Expose protected workflow data.
- Weaken authentication or authorization enforcement.

### Principle 4: Prefer Generic Solutions

A solution should address the shared root cause rather than introduce feature-specific workarounds for Namespace, Nexus, Workflow, Schedule, or other UI features.

### Principle 5: Preserve Backward Compatibility

If an upstream behavior change may affect existing deployments, it should preferably be configurable.

Existing deployments should retain their current behavior unless they explicitly enable the new behavior.


## 3. Investigation

### 3.1 Component Architecture

Temporal Web UI consists of two logical components:

- Browser-side UI implemented using Svelte and TypeScript.
- UI Server implemented using Go.

Both components are maintained in the `temporalio/ui` repository and are normally packaged into the same Docker image.

```mermaid
flowchart LR
    subgraph Browser["User Browser"]
        direction TB
        UI["Temporal Web UI<br/>Svelte / TypeScript"]
        EH["Shared API Error Handlers"]
        EH -->|Display error or redirect| UI
    end

    subgraph UIPod["Temporal UI Pod"]
        direction TB
        AUTH["OIDC Authentication<br/>Session / Token Management"]
        GW["UI Server (Go)<br/>HTTP-to-gRPC Gateway"]
        AUTH --- GW
    end

    subgraph Frontend["Temporal Frontend Service"]
        direction TB
        CM["Custom ClaimMapper"]
        AZ["Custom Authorizer"]
        API["Temporal Workflow / Operator APIs"]
        CM --> AZ
        AZ -->|Allowed| API
    end

    ACL["ACL Permission Model"]

    UI -->|HTTP REST request| GW
    GW -->|gRPC request with user token| CM
    AZ <-->|Permission lookup| ACL
    AZ -->|gRPC PERMISSION_DENIED| GW
    GW -->|HTTP 403 Forbidden| EH
```

The request flows from the browser through UI Server to Temporal Frontend. A denied authorization decision returns through the gateway to the browser's shared error handlers.

The authorization decision remains entirely on the server side.

Source repositories:

- [Temporal UI](https://github.com/temporalio/ui)
- [Temporal UI Server](https://github.com/temporalio/ui-server)
- [Temporal Server](https://github.com/temporalio/temporal)

The `temporalio/ui-server` repository is synchronized from the `server/` directory of the `temporalio/ui` repository.

UI-related changes should normally be contributed to `temporalio/ui`.


### 3.2 Why All Namespaces Are Visible (I-1)

The custom Authorizer allows `ListNamespaces` so that users can successfully initialize and use Temporal UI.

The UI retrieves namespaces through `fetchNamespaces()`.

Source:

[src/lib/services/namespaces-service.ts](https://github.com/temporalio/ui/blob/main/src/lib/services/namespaces-service.ts)

Relevant logic, simplified:

```typescript
const route = routeForApi('namespaces');

const results = await paginated(
  async (token) => {
    // Retrieve namespace information from the server.
  }
);
```

The UI does not evaluate our custom namespace-level ACL when constructing the namespace list.

The standard Authorizer plugin determines whether an API request is allowed or denied. It does not provide a response-filtering mechanism for `ListNamespaces`.

Consequently:

- Allowing ListNamespaces makes namespace metadata available.
- The custom Authorizer still protects individual namespaces.
- Namespace visibility does not imply namespace access permission.

```mermaid
flowchart LR
    A["Authenticated user"] --> B["ListNamespaces"]
    B --> C["Custom Authorizer<br/>Allows metadata request"]
    C --> D["Namespace selector<br/>Displays returned namespaces"]

    D --> N1["Namespace A<br/>Authorized"]
    D --> N2["Namespace B<br/>Not authorized"]

    N1 --> R1["Resource request allowed"]
    N2 --> R2["Resource request denied"]
```

Filtering the namespace list is a separate enhancement and is not required to fix the unexpected login redirect.


### 3.3 Why Nexus Is Visible (I-3)

The Nexus navigation entry is controlled by the server's Nexus capability.

Source:

[src/routes/(app)/+layout.svelte](https://github.com/temporalio/ui/blob/main/src/routes/(app)/%2Blayout.svelte)

Relevant source code:

```typescript
hidden: !page.data?.systemInfo?.capabilities?.nexus,
```

The menu visibility depends on whether the server supports Nexus, not whether the current user has permission to manage Nexus Endpoints.

When a user opens the Nexus page, the UI requests Nexus Endpoints.

Source:

[src/lib/services/nexus-service.ts](https://github.com/temporalio/ui/blob/main/src/lib/services/nexus-service.ts)

Relevant function:

```typescript
fetchNexusEndpoints()
```

The function invokes the shared `requestFromAPI()` utility.

The underlying request corresponds to:

```text
OperatorService/ListNexusEndpoints
```

The upstream API permission metadata defines Nexus Endpoint management APIs as cluster-scoped administrative operations.

Source:

[common/api/metadata.go](https://github.com/temporalio/temporal/blob/main/common/api/metadata.go)

| API | Scope | Upstream Required Access |
|---|---|---|
| ListNamespaces | Cluster | ReadOnly |
| DescribeNamespace | Namespace | ReadOnly |
| ListNexusEndpoints | Cluster | Admin |
| GetNexusEndpoint | Cluster | Admin |
| CreateNexusEndpoint | Cluster | Admin |
| UpdateNexusEndpoint | Cluster | Admin |
| DeleteNexusEndpoint | Cluster | Admin |

Our custom Authorizer determines the actual permissions in our deployment.

Denying Nexus Endpoint access for ordinary namespace-scoped users is expected.

Redirecting those users to the login page is the undesired behavior.

Note that Nexus Endpoint management and namespace-level Nexus operations are different authorization concerns.


### 3.4 Shared API Error Handling

Most UI API requests use a shared request utility.

Source:

[src/lib/utilities/request-from-api.ts](https://github.com/temporalio/ui/blob/main/src/lib/utilities/request-from-api.ts)

The utility provides the following request-level options:

```typescript
onError?: ErrorCallback;
notifyOnError?: boolean;
handleError?: ErrorCallback;
```

By default:

- `notifyOnError` is enabled.
- The shared error handler is used.
- Non-successful HTTP responses are propagated as errors unless handled by a request-specific callback.

Simplified logic:

```typescript
try {
  // Execute API request and process response.
} catch (error) {
  if (notifyOnError) {
    handleError(error);
  } else {
    throw error;
  }
}
```

These are internal TypeScript function parameters.

They are not deployment-level configuration options that can be set through Helm, Kubernetes environment variables, or YAML.

Therefore, changing these parameters requires modifying or extending the UI implementation.


### 3.5 Root Cause: Permission Denied Triggers Login Redirect (I-2, I-3)


### 3.5 Root Cause: Permission Denied Triggers Login Redirect (I-2, I-3)

Temporal UI provides a shared error-handling mechanism for API requests.

When an API returns Permission Denied (HTTP 403 Forbidden), both `handleError()` and `handleUnauthorizedOrForbiddenError()` invoke `redirectForbidden()`.

```mermaid
flowchart LR
    A["Unauthorized Namespace<br/>or Nexus API Request"]
    B["Permission Denied<br/>HTTP 403 Forbidden"]

    subgraph EH["Shared Error Handling"]
        direction TB
        C["handleError()"]
        D["handleUnauthorizedOrForbiddenError()"]
        E["redirectForbidden()"]
        C --> E
        D --> E
    end

    F["Reset Last-used Namespace<br/>and Redirect to Login Page"]

    A --> B
    B --> C
    B --> D
    E --> F
```

Source: [handle-error.ts](https://github.com/temporalio/ui/blob/main/src/lib/utilities/handle-error.ts)

Both error handlers contain the following logic:

```typescript
if (isForbidden(error) && isBrowser) {
  redirectForbidden();
}
```

The `redirectForbidden()` function performs the following actions when authentication is configured:

```typescript
lastUsedNamespace.set('default');
window.location.assign(routeForLoginPage(FORBIDDEN_ERROR_MESSAGE));
```

This behavior is also explicitly covered by the upstream [unit tests](https://github.com/temporalio/ui/blob/main/src/lib/utilities/handle-error.test.ts).

Therefore, I-2 and I-3 share the same root cause: the UI treats Permission Denied as a reason to redirect the user to the login page, rather than displaying a permission error and allowing the user to continue accessing authorized resources.

Fixing the shared error-handling mechanism can address both issues without introducing feature-specific changes.


The shared error-handling implementation contains two relevant entry points:

- `handleError()`
- `handleUnauthorizedOrForbiddenError()`

Source:

[src/lib/utilities/handle-error.ts](https://github.com/temporalio/ui/blob/main/src/lib/utilities/handle-error.ts)

Both functions can invoke the shared `redirectForbidden()` function when an HTTP 403 response is received in the browser.

Relevant source excerpts:

```typescript
if (isForbidden(error) && isBrowser) {
  redirectForbidden();
}
```

The `redirectForbidden()` implementation reads the UI settings, skips the redirect if settings exist but contain no auth configuration, and otherwise performs the following actions:

```typescript
lastUsedNamespace.set('default');
window.location.assign(routeForLoginPage(FORBIDDEN_ERROR_MESSAGE));
```

The current implementation:

1. Detects Permission Denied.
2. Resets the last-used namespace to `default`.
3. Redirects the browser to the login page.
4. Interrupts the user's current UI interaction.

The source code confirms a login-page redirect.

Whether this also clears the authentication cookies or invalidates the underlying OIDC session must be verified in our deployment.

#### Current Request Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Temporal Web UI
    participant UIS as UI Server
    participant AZ as Custom Authorizer

    User->>UI: Select unauthorized Namespace or Nexus
    UI->>UIS: HTTP API request
    UIS->>AZ: gRPC request with user identity

    AZ-->>UIS: PERMISSION_DENIED (7)
    UIS-->>UI: HTTP 403 Forbidden

    Note over UI: Shared error handler<br/>redirectForbidden()<br/>Reset last-used namespace

    UI-->>User: Redirect to login page
    User->>UI: Login again
```

The root cause is therefore not the custom ACL implementation.

It is the UI's handling of denied API requests.

#### Existing Unit Tests

Source:

[src/lib/utilities/handle-error.test.ts](https://github.com/temporalio/ui/blob/main/src/lib/utilities/handle-error.test.ts)

The upstream tests explicitly verify that:

- HTTP 401 triggers authentication redirection.
- HTTP 403 triggers login-page redirection.
- HTTP 403 resets the last-used namespace.
- HTTP 403 still redirects to the login page when `redirectToProvider` is enabled.
- HTTP 403 does not redirect when the loaded settings have no authentication configuration.

This confirms that the behavior is intentionally implemented and tested rather than an accidental Nexus-specific bug.


### 3.6 Existing Configuration Options

The following sources were reviewed:

- [Web UI Configuration Reference](https://docs.temporal.io/references/web-ui-configuration)
- [Web UI Environment Variables](https://docs.temporal.io/references/web-ui-environment-variables)
- [UI Authentication Configuration](https://github.com/temporalio/ui/blob/main/AUTHENTICATION.md)
- [UI Server Configuration Structs](https://github.com/temporalio/ui/blob/main/server/server/config/config.go)
- [Docker Configuration Template](https://github.com/temporalio/ui/blob/main/server/config/docker.yaml)
- [Server Dynamic Configuration](https://docs.temporal.io/references/dynamic-configuration)

#### Configuration Review

| Configuration | Environment Variable | Purpose | Can Resolve the Problem? |
|---|---|---|---|
| `auth.enabled` | `TEMPORAL_AUTH_ENABLED` | Enable UI authentication | No. Authentication must remain enabled |
| `auth.redirectToProvider` | `TEMPORAL_AUTH_REDIRECT_TO_PROVIDER` | Redirect unauthenticated users directly to the IdP | No. Permission Denied has a separate redirect path |
| `auth.maxSessionDuration` | `TEMPORAL_MAX_SESSION_DURATION` | Limit maximum session lifetime | No. Unrelated to resource authorization |
| `auth.providers.useIdTokenAsBearer` | `TEMPORAL_AUTH_USE_ID_TOKEN_AS_BEARER` | Select the token forwarded to Temporal Server | No. Does not control error handling |
| `auth.providers.refreshTokenDuration` | `TEMPORAL_AUTH_REFRESH_TOKEN_DURATION` | Configure refresh-token duration | No. Does not change Permission Denied behavior |
| `defaultNamespace` | `TEMPORAL_DEFAULT_NAMESPACE` | Configure the default namespace | No. Does not prevent unauthorized namespace access |
| `showTemporalSystemNamespace` | `TEMPORAL_SHOW_TEMPORAL_SYSTEM_NAMESPACE` | Control visibility of the Temporal System Namespace | No. Does not filter namespaces by ACL |
| `disableWriteActions` | `TEMPORAL_DISABLE_WRITE_ACTIONS` | Disable Workflow and Activity write actions | Partial avoidance only. Does not resolve read-access failures |
| `workflowTerminateDisabled` | `TEMPORAL_WORKFLOW_TERMINATE_DISABLED` | Disable Workflow termination | Partial avoidance only |
| `workflowCancelDisabled` | `TEMPORAL_WORKFLOW_CANCEL_DISABLED` | Disable Workflow cancellation | Partial avoidance only |
| `workflowSignalDisabled` | `TEMPORAL_WORKFLOW_SIGNAL_DISABLED` | Disable Workflow signaling | Partial avoidance only |
| `workflowUpdateDisabled` | `TEMPORAL_WORKFLOW_UPDATE_DISABLED` | Disable Workflow updates | Partial avoidance only |
| `workflowResetDisabled` | `TEMPORAL_WORKFLOW_RESET_DISABLED` | Disable Workflow reset | Partial avoidance only |
| `workflowPauseDisabled` | `TEMPORAL_WORKFLOW_PAUSE_DISABLED` | Disable Workflow pause operations | Partial avoidance only |
| `batchActionsDisabled` | `TEMPORAL_BATCH_ACTIONS_DISABLED` | Disable batch operations | Partial avoidance only |
| `startWorkflowDisabled` | `TEMPORAL_START_WORKFLOW_DISABLED` | Disable starting Workflows | Partial avoidance only |
| `activityCommandsDisabled` | `TEMPORAL_ACTIVITY_COMMANDS_DISABLED` | Disable Activity commands | Partial avoidance only |
| `hideWorkflowQueryErrors` | `TEMPORAL_HIDE_WORKFLOW_QUERY_ERRORS` | Hide Workflow Query errors | No. Not a general Permission Denied handler |
| `refreshWorkflowCountsDisabled` | `TEMPORAL_REFRESH_WORKFLOW_COUNTS_DISABLED` | Disable Workflow count refresh | No. Only reduces specific API requests |
| `system.enableNexus` | Server dynamic configuration | Enable or disable Nexus in supported Server versions | Partial. Only applicable to Nexus and older versions |

#### 3.6.1 Authentication Configuration

Source:

[server/server/config/config.go](https://github.com/temporalio/ui/blob/main/server/server/config/config.go)

The existing authentication configuration includes fields such as:

```text
Auth
├── Enabled
├── RedirectToProvider
├── Providers
└── MaxSessionDuration
```

There is no dedicated configuration field controlling whether Permission Denied should trigger a login redirect.

The Docker configuration exposes the existing authentication settings through environment variables.

Source:

[server/config/docker.yaml](https://github.com/temporalio/ui/blob/main/server/config/docker.yaml)

The existing `redirectToProvider` setting controls the destination of authentication-related redirects.

It does not disable the Permission Denied redirect.

#### Authentication Configuration Decision Flow

```mermaid
flowchart LR
    A["API request fails"] --> B{"HTTP response status"}

    B -->|401 Unauthorized| C{"redirectToProvider enabled?"}
    C -->|Yes| G["Redirect to identity provider"]
    C -->|No| H["Redirect to UI login page"]

    B -->|403 Forbidden| D["redirectForbidden()<br/>Reset last-used namespace"]
    D --> J["Redirect to UI login page"]

    B -->|Other errors| E["Normal error handling"]

    K["auth.redirectToProvider"] -.->|Controls| C
    L["No existing setting controls<br/>the Permission Denied redirect"] -.-> D
```

Therefore, changing `TEMPORAL_AUTH_REDIRECT_TO_PROVIDER` cannot resolve our problem.


#### 3.6.2 Disabling Nexus

Some Temporal Server versions support disabling Nexus through dynamic configuration:

```yaml
system.enableNexus:
  - value: false
```

According to the official dynamic configuration reference:

| Server Version | Support |
|---|---|
| v1.27.0 to v1.30.x | Supported; requires a service restart |
| v1.31.0 and later | Removed; Nexus is always enabled |

Reference:

https://docs.temporal.io/references/dynamic-configuration#nexus-settings

In UI versions that use `capabilities.nexus` to control navigation, disabling the server capability may also hide the Nexus menu.

The actual behavior should be verified against our deployed Server and UI versions.

This is not a general solution because:

- It disables Nexus at the server level.
- It affects all users.
- It is unavailable in newer Server versions.
- It does not resolve unauthorized namespace access.
- It does not resolve other Permission Denied responses.


#### 3.6.3 Disabling UI Write Actions

The UI supports global and operation-specific write-action settings.

For example:

```yaml
disableWriteActions: true
```

This can reduce unauthorized write operations initiated through the UI.

However, it is not permission-aware.

It may disable legitimate operations for authorized users while still allowing read-access failures.

The following issues remain:

- Unauthorized namespace access.
- Unauthorized Nexus access.
- Other unauthorized read operations.

Therefore, these settings should only be used when the corresponding feature must be disabled for all UI users.


#### 3.6.4 Custom Authorizer Plugin

The custom Authorizer can control which requests are allowed or denied.

It cannot directly control how the browser handles the resulting HTTP error.

Granting additional permissions solely to avoid UI login redirects would weaken our access-control model.

Returning a successful response for an unauthorized request is also unacceptable.

The plugin should continue to return authorization decisions according to our ACL policies.


#### 3.6.5 Configuration Investigation Conclusion

No existing, documented deployment-level configuration was found that satisfies all of the following requirements:

- Keep OIDC authentication enabled.
- Preserve namespace-level ACL.
- Preserve authorized UI functionality.
- Display Permission Denied for unauthorized requests.
- Avoid login redirects caused by resource-level authorization failures.

Existing configuration options can avoid specific scenarios, but cannot change the shared Permission Denied redirect behavior.

A generic UI behavior change is therefore required unless an existing upstream extension mechanism can provide equivalent behavior without modifying the upstream implementation.

No suitable configuration-only extension was identified during this investigation.


### 3.7 Compatibility Risk: Temporal Server Error Mapping

A critical consideration is that Temporal Server does not always distinguish authentication failures from authorization failures through their gRPC status codes.

Source:

[common/authorization/interceptor.go](https://github.com/temporalio/temporal/blob/main/common/authorization/interceptor.go)

The interceptor defines its generic unauthorized error using a Permission Denied service error.

Conceptually:

```go
errUnauthorized = serviceerror.NewPermissionDenied(...)
```

The same generic error can be returned when:

- The ClaimMapper fails to validate or map authentication claims.
- The Authorizer returns a deny decision.
- The Authorizer encounters an internal error.

Newer upstream versions also expose an `exposeAuthorizerErrors` mechanism for errors returned by the Authorizer.

This does not automatically distinguish all ClaimMapper failures from authorization failures and does not control UI redirects.

| Failure | Possible Server Response | Risk if All 403 Redirects Are Disabled |
|---|---|---|
| User lacks namespace permission | PERMISSION_DENIED | Desired behavior |
| User lacks Nexus permission | PERMISSION_DENIED | Desired behavior |
| Expired token | PERMISSION_DENIED or authentication error | Authentication recovery may be affected |
| Invalid token | PERMISSION_DENIED | Authentication recovery may be affected |
| ACL backend unavailable | PERMISSION_DENIED or another error | Request must remain denied |

```mermaid
flowchart LR
    A["Incoming gRPC request"] --> B["ClaimMapper"]

    B -->|Valid claims| C["Authorizer"]
    B -->|Authentication or mapping failure| D["Generic Permission Denied"]

    C -->|DecisionAllow| E["Execute API"]
    C -->|DecisionDeny| D
    C -->|Internal error| F["Error mapping"]

    F -->|Default behavior| D
    F -->|Expose underlying error if supported| G["Underlying error"]

    D --> H["HTTP 403 Forbidden<br/>UI shared error handler"]
```

Therefore, authentication recovery must be validated before disabling Permission Denied redirects in production.

The UI must not assume that every HTTP 403 response necessarily represents a resource-level authorization failure.

This is also an important consideration for upstream PR review.


## 4. Candidate Solutions

### Solution Details: S4, S6 and S7

#### S4: Feature-specific Permission Denied Handling

Modify individual UI features to handle Permission Denied locally, instead of triggering the shared login redirect.

| Component | Changes |
|---|---|
| Web UI - Namespace | Handle Permission Denied when accessing unauthorized namespaces |
| Web UI - Nexus | Handle Permission Denied when retrieving Nexus Endpoints |
| Web UI - Other Features | Add similar error handling wherever necessary |
| UI Server | No changes |
| ClaimMapper / Authorizer | No changes |
| Temporal Server | No changes |

Implementation approach:

- Use request-specific error callbacks or local error handlers.
- Prevent denied requests from triggering the shared login redirect.
- Display an appropriate error message while preserving navigation.
- Repeat the implementation for each affected feature.

```mermaid
flowchart LR
    subgraph UI["Temporal Web UI"]
        A["Namespace"] --> A1["Local Error Handler"]
        B["Nexus"] --> B1["Local Error Handler"]
        C["Other Features"] --> C1["Local Error Handler"]
    end

    A1 --> D["Display Permission Denied"]
    B1 --> D
    C1 --> D
```

Estimated changes: 10-40 LOC per feature.

Coverage:

- I-1: Not resolved.
- I-2: Resolved through Namespace-specific changes.
- I-3: Resolved through Nexus-specific changes.
- Other features: Require additional modifications.

The main disadvantage is that every affected feature must be identified and modified individually.


#### S6: Configurable Shared Permission Denied Handling (Recommended)

Introduce a deployment-level configuration option to control the shared Permission Denied login redirect.

| Component | Changes |
|---|---|
| UI Server - Configuration | Introduce `auth.redirectOnForbidden` |
| UI Server - Docker Configuration | Support `TEMPORAL_AUTH_REDIRECT_ON_FORBIDDEN` |
| UI Server - Settings API | Pass the configuration to the browser |
| Web UI - Settings Model | Consume the new configuration |
| Web UI - Shared Error Handler | Make `redirectForbidden()` conditional |
| Web UI - Individual Features | No changes expected |
| ClaimMapper / Authorizer | No changes expected |
| Temporal Server | No changes expected |

Proposed configuration:

```yaml
auth:
  redirectOnForbidden: false
```

Implementation approach:

- Default the configuration to `true` for backward compatibility.
- Pass the configuration through the existing UI settings mechanism.
- Modify the shared error-handling mechanism in `handle-error.ts`.
- When disabled, display Permission Denied instead of redirecting to the login page.
- Preserve existing HTTP 401 authentication recovery.
- Preserve normal error propagation and server-side authorization.

```mermaid
flowchart LR
    subgraph UI["Temporal Web UI"]
        A["Namespace"]
        B["Nexus"]
        C["Other Features"]
        D["Shared Error Handler"]

        A --> D
        B --> D
        C --> D
    end

    E["UI Server Configuration<br/>redirectOnForbidden"]
    F{"Redirect Enabled?"}
    G["Redirect to Login"]
    H["Display Permission Denied"]

    E -->|UI Settings API| F
    D -->|HTTP 403 Forbidden| F
    F -->|Yes| G
    F -->|No| H
```

Estimated changes:

- Production code: 30-80 LOC.
- Tests: 50-150 LOC.
- Documentation: 15-40 LOC.

Coverage:

- I-1: Not resolved.
- I-2: Resolved through shared error handling.
- I-3: Resolved through shared error handling.
- Other features: Covered if they use the same shared error-handling mechanism.

No custom ACL logic is introduced into the UI.

Authentication-related Permission Denied responses must be tested to ensure that authentication recovery is not affected.


#### S7: ACL-aware Namespace Filtering and Permission-aware UI

Make the UI aware of the authenticated user's effective permissions, so that unauthorized resources, navigation entries, and operations can be hidden or disabled.

| Component | Changes |
|---|---|
| ACL Permission Model | Expose effective namespace permissions and cluster-level capabilities |
| UI Server | Provide an authenticated permissions API or equivalent integration |
| Web UI - Permission Store | Retrieve and maintain current user permissions |
| Web UI - Namespace Selector | Display authorized namespaces only |
| Web UI - Navigation | Hide unauthorized features, such as Nexus Endpoints |
| Web UI - Operation Components | Hide or disable unauthorized operations |
| ClaimMapper / Authorizer | Reuse existing authorization policies; additional integration may be required |
| Temporal Server | No core changes required if the permissions integration is implemented externally |

Example permissions response:

```json
{
  "namespaces": {
    "namespace-a": {
      "role": "admin"
    },
    "namespace-b": {
      "role": "read"
    }
  },
  "capabilities": {
    "listNexusEndpoints": false,
    "manageNexusEndpoints": false
  }
}
```

Implementation approach:

- Retrieve effective permissions for the authenticated user.
- Reuse the existing ACL Permission Model to avoid duplicating authorization policies.
- Filter namespaces according to the user's effective permissions.
- Hide Nexus navigation when the user lacks the required cluster-level permissions.
- Hide or disable unauthorized operation buttons.
- Refresh permission information when necessary.
- Continue enforcing every API request through the server-side Authorizer.

```mermaid
flowchart LR
    A["ACL Permission Model"] --> B["Authenticated Permissions API"]
    B --> C["UI Permission Store"]

    subgraph UI["Permission-aware Web UI"]
        D["Namespace Selector<br/>Filter unauthorized namespaces"]
        E["Navigation<br/>Hide unauthorized features"]
        F["Operation Buttons<br/>Disable unauthorized actions"]
    end

    C --> D
    C --> E
    C --> F

    D --> G["Server-side Authorizer"]
    E --> G
    F --> G
```

Estimated changes: 300-800+ LOC.

Coverage:

- I-1: Resolved for UI visibility.
- I-2: Prevented during normal UI navigation.
- I-3: Prevented during normal UI navigation.
- Other features: Require permission-aware UI integration.

However, unauthorized requests may still occur due to:

- Direct URL access.
- Stale permission information.
- Permission revocation during an active session.
- Differences between UI permission state and actual server-side authorization.

Therefore, S7 reduces unauthorized requests but does not fix the underlying Permission Denied login redirect.

S6 would still be necessary for comprehensive error handling.

Additionally, client-side namespace filtering does not prevent users from retrieving namespace metadata directly through the ListNamespaces API. Server-side filtering would be required if metadata confidentiality is a security requirement.


#### Component-level Comparison

| Component | S4: Feature-specific | S6: Shared Configurable | S7: Permission-aware |
|---|---|---|---|
| ClaimMapper | No change | No change expected | No change expected |
| Authorizer / ACL Integration | No change | No change expected | Additional permission integration |
| Temporal Server Core | No change | No change expected | No change required for UI-only filtering |
| UI Server | No change | Configuration and settings changes | Permissions API or equivalent integration |
| UI Shared Error Handler | No change | Modified | Not addressed |
| UI Namespace Components | Modified | No change expected | Modified |
| UI Nexus Components | Modified | No change expected | Modified |
| Other UI Features | Modified individually | No change expected | Modified individually |
| New Permissions API | Not required | Not required | Required or equivalent mechanism |
| Estimated Production LOC | 10-40 per feature | 30-80 | 300-800+ |
| Long-term Maintenance Cost | Medium | Low after upstream adoption | High |
| Upstream Contribution Suitability | Medium | High | Lower for a custom ACL implementation |

S4 handles authorization failures at the individual feature level.

S6 handles authorization failures at the shared error-handling level.

S7 attempts to prevent unauthorized requests at the UI presentation level.

S6 is recommended because it addresses the common root cause with minimal generic changes and without introducing custom authorization logic into Temporal UI.
### 4.1 Solution Comparison

Estimated LOC refers to approximate changed production-code lines, excluding unit tests, documentation, and generated files.

| ID | Solution | Estimated LOC | Impact / Coverage | Pros | Cons |
|---|---|---:|---|---|---|
| S1 | Use existing configuration only | 0 | Selected features or operations | No source changes; use official images | No existing general Permission Denied setting; incomplete coverage |
| S2 | Disable Nexus | 0 | Nexus only | Simple for supported Server versions | Global feature disablement; version-dependent; does not resolve I-2 |
| S3 | Expand permissions in the custom Authorizer | 5-30 | Selected API requests | Changes remain within the existing plugin | Grants unnecessary permissions; violates the least-privilege principle |
| S4 | Handle Permission Denied separately in each UI feature | 10-40 per feature | Namespace, Nexus, and individually modified features | Localized changes; limited impact on other features | Repeated implementation; incomplete coverage; increasing maintenance cost |
| S5 | Remove the shared Permission Denied redirect unconditionally | 5-20 | All requests using the shared error handlers | Smallest generic UI patch; broad coverage | Changes default upstream behavior; authentication compatibility risk |
| **S6** | **Introduce configurable Permission Denied handling (Recommended)** | **30-80** | All requests using the shared error handlers | Generic; backward-compatible; configuration-driven; suitable for upstream contribution | Requires UI and UI Server configuration changes; authentication recovery must be tested |
| S7 | Implement ACL-aware namespace filtering and permission-aware UI | 300-800+ | Namespace visibility, navigation, and operation controls | Better user experience; addresses I-1 | Extensive customization; requires additional permission information; high maintenance cost |
| S8 | Redesign authentication and authorization error mapping | 100-300+ | UI Server, Temporal Server, and potentially other clients | Cleaner separation of authentication and authorization failures | Broad compatibility impact; larger upstream changes; unsuitable as the initial fix |

Additional estimated changes for S6:

- Unit and integration tests: approximately 50-150 LOC.
- Documentation and configuration examples: approximately 15-40 LOC.

All LOC figures are preliminary engineering estimates rather than measured patch sizes.


### 4.2 Recommended Solution

**S6: Introduce configurable Permission Denied handling.**

This is the preferred long-term solution because it:

- Addresses the shared root cause of I-2 and I-3.
- Avoids modifying individual UI features.
- Keeps our custom ACL implementation unchanged.
- Preserves backward compatibility.
- Supports a configuration-driven deployment model.
- Can be contributed to the upstream community.
- Allows us to return to the official UI image after adoption.

S5 can be considered as a temporary downstream patch if we need to unblock internal production usage before the upstream solution is available.

The long-term objective is not to maintain either patch internally.


### 4.3 Proposed Configuration

Introduce a new authentication configuration option:

```yaml
auth:
  redirectOnForbidden: false
```

Corresponding environment variable:

```bash
TEMPORAL_AUTH_REDIRECT_ON_FORBIDDEN=false
```

Proposed semantics:

| Value | Behavior |
|---|---|
| `true` | Preserve the existing Permission Denied login redirect |
| `false` | Do not redirect solely because of Permission Denied |
| Not configured | Default to `true` for backward compatibility |

The configuration names are proposals.

They are not existing Temporal configuration options.

The final naming and configuration placement should be agreed with upstream maintainers.


### 4.4 Proposed Architecture

```mermaid
flowchart LR
    subgraph Deployment["Deployment Configuration"]
        direction TB
        ENV["Kubernetes environment variable"]
        YAML["UI Server YAML configuration"]
        ENV --> YAML
    end

    subgraph Server["UI Server"]
        direction TB
        CFG["Authentication configuration"]
        SETTINGS["UI Settings response"]
        CFG --> SETTINGS
    end

    subgraph Browser["Temporal Web UI"]
        direction TB
        HANDLER["Shared API error handler"]
        DECISION{"redirectOnForbidden?"}
        LOGIN["Existing login redirect"]
        ERROR["Display Permission Denied<br/>Preserve navigation and session"]

        HANDLER -->|HTTP 403 Forbidden| DECISION
        DECISION -->|true or omitted| LOGIN
        DECISION -->|false| ERROR
    end

    YAML --> CFG
    SETTINGS -->|Configuration value| HANDLER
```

The new configuration is passed from UI Server to the browser through the existing UI settings mechanism.

No ACL information needs to be added to the settings response.


### 4.5 Expected Code Changes

All proposed changes should be made in the `temporalio/ui` repository.

| Component | Proposed Change | Estimated LOC |
|---|---|---:|
| UI Server configuration | Add the new configuration field and default handling | 5-15 |
| Docker configuration | Support the new environment variable | 1-3 |
| Settings response | Expose the configuration to the browser | 5-15 |
| UI settings model | Add the corresponding TypeScript field | 2-5 |
| Shared error handling | Make Permission Denied redirection conditional | 10-30 |
| Other configuration wiring | Ensure consistent defaults and configuration loading | 5-12 |
| Total production code | | Approximately 30-80 |

Key implementation files:

- `server/server/config/config.go`
- `server/config/docker.yaml`
- `src/lib/utilities/handle-error.ts`
- `src/lib/utilities/handle-error.test.ts`

The exact settings serialization files and TypeScript settings definitions must be confirmed against the selected release tag.

The implementation should reuse the existing settings and notification mechanisms.

No feature-specific ACL logic should be introduced.


### 4.6 Conceptual Implementation

The implementation should make the existing shared redirect behavior conditional.

Illustrative TypeScript pseudocode:

```typescript
function handleForbidden(error, settings) {
  const redirectOnForbidden =
    settings?.auth?.redirectOnForbidden ?? true;

  if (redirectOnForbidden) {
    redirectForbidden();
    return;
  }

  displayPermissionDenied(error);
}
```

Both existing error-handling entry points should respect the same configuration:

- `handleError()`
- `handleUnauthorizedOrForbiddenError()`

The implementation must also preserve:

- Existing behavior for deployments without UI authentication.
- Existing HTTP 401 authentication recovery behavior.
- Normal error propagation.
- Existing request-specific error handlers.
- Server-side authorization enforcement.

For Go configuration, care must be taken to distinguish an explicit `false` value from an omitted configuration field.

A plain boolean with an incorrect zero-value default could unintentionally change the behavior of existing deployments.

The implementation should use the upstream default-loading convention or an optional boolean with explicit default resolution.

The above pseudocode is illustrative and is not intended to be a directly compilable patch.


### 4.7 Expected Request Flow After the Change

```mermaid
sequenceDiagram
    actor User
    participant UI as Temporal Web UI
    participant UIS as UI Server
    participant AZ as Custom Authorizer

    User->>UI: Select unauthorized Namespace or Nexus
    UI->>UIS: HTTP API request
    UIS->>AZ: gRPC request with user identity

    AZ-->>UIS: PERMISSION_DENIED
    UIS-->>UI: HTTP 403 Forbidden

    Note over UI: redirectOnForbidden=false
    UI-->>User: Display Permission Denied

    Note over User,UI: Authenticated session is preserved

    User->>UI: Select authorized Namespace
    UI->>UIS: HTTP API request
    UIS->>AZ: gRPC request
    AZ-->>UIS: Authorized API response
    UIS-->>UI: HTTP 200 OK
    UI-->>User: Display authorized resource
```


### 4.8 Expected Behavior and Coverage

| Observed Issue | Current Behavior | Expected Behavior After Change |
|---|---|---|
| I-1: Namespace visibility | All returned namespaces may be visible | Unchanged; ACL-aware filtering is deferred |
| I-2: Unauthorized namespace access | Login redirect | Display Permission Denied; allow navigation to authorized namespaces without re-login |
| I-3: Unauthorized Nexus access | Login redirect | Display Permission Denied; allow navigation to other authorized pages without re-login |

The proposed solution is not limited to namespace and Nexus access. It is intended to address all unintended login redirects caused by Permission Denied responses that pass through the modified shared error handlers.

Potential additional coverage includes Workflow, Schedule, Worker information, Search Attributes, and other API requests using the same error-handling path.

These are expected benefits inferred from the shared implementation, not additional issues observed in our deployment.

| Additional Behavior to Verify | Expected Result |
|---|---|
| Authorized resources and operations | Unchanged |
| Other resource-level Permission Denied responses using shared handlers | Display permission error; no login redirect |
| Permissions revoked during active session | Subsequent unauthorized requests are denied; navigation remains available |
| HTTP 401 Unauthorized | Existing authentication recovery preserved |
| Other HTTP errors | Existing error handling preserved |
| Nexus menu visibility | Unchanged; based on server capability |

This is not a guarantee that every UI request uses those handlers.

Request-specific callbacks, page-level error handlers, authentication middleware, and independent redirect logic must also be audited.

Any remaining independent Permission Denied redirect paths should be identified through source-code review and regression testing.


### 4.9 Non-Goals

The proposed solution does not require:

- Modifying our ClaimMapper plugin.
- Modifying our Authorizer plugin.
- Changing our ACL metadata model.
- Granting additional system-level permissions.
- Filtering namespaces according to ACL (I-1).
- Hiding the Nexus navigation entry.
- Disabling Nexus globally.
- Introducing a custom permissions API.
- Implementing permission-aware navigation.
- Implementing permission-aware operation buttons.
- Modifying Temporal Server core code as part of the initial PR.

These may be considered separately if future requirements justify the additional maintenance cost.


### 4.10 Regression Test Matrix

#### Configuration and Error Handling

| ID | Test Scenario | Expected Result |
|---|---|---|
| T01 | Configuration omitted | Existing behavior preserved |
| T02 | redirectOnForbidden=true | Existing Permission Denied redirect preserved |
| T03 | redirectOnForbidden=false | No shared Permission Denied login redirect |
| T04 | HTTP 401 Unauthorized | Existing authentication recovery preserved |
| T05 | HTTP 404 Not Found | Existing handling preserved |
| T06 | HTTP 500 or 503 | Existing handling preserved |
| T07 | Authentication disabled | Existing unauthenticated deployment behavior preserved |
| T08 | redirectToProvider=true | HTTP 401 IdP redirect behavior preserved |

#### Authorization

| ID | Test Scenario | Expected Result |
|---|---|---|
| T09 | Access authorized namespace | Success |
| T10 | Access unauthorized namespace (I-2) | Permission Denied without login redirect |
| T11 | Switch back to authorized namespace | Success without re-login |
| T12 | Direct URL access to unauthorized namespace | Permission Denied; navigation remains available |
| T13 | Access Nexus without permission (I-3) | Permission Denied without login redirect |
| T14 | Access Nexus with permission | Success |
| T15 | Unauthorized Workflow operation | Operation denied without login redirect |
| T16 | Unauthorized Schedule operation | Operation denied without login redirect |
| T17 | Permission revoked during active session | Subsequent unauthorized requests remain denied |
| T18 | Multiple concurrent Permission Denied responses | No redirect loop or excessive notifications |
| T19 | User has no namespace permissions | Appropriate error or empty state; no redirect loop |

#### Authentication Compatibility and Security

| ID | Test Scenario | Expected Result |
|---|---|---|
| T20 | Valid access token | Normal API access |
| T21 | Expired access token | Refresh or appropriate authentication recovery |
| T22 | Expired refresh token | Re-authentication remains possible |
| T23 | Invalid token signature | Protected resources remain inaccessible |
| T24 | Invalid token issuer or audience | Protected resources remain inaccessible |
| T25 | ClaimMapper validation failure | Request denied; authentication recovery verified |
| T26 | ACL backend unavailable | Fail closed |
| T27 | Direct REST API request | Existing ACL enforced |
| T28 | Direct gRPC API request | Existing ACL enforced |
| T29 | Browser-side configuration tampering | No additional permissions granted |
| T30 | Reload after accessing unauthorized namespace | No persistent navigation or login redirect loop |

Authentication-related tests are release-blocking.

If authentication recovery cannot be reliably preserved, the proposed implementation must be revised before production rollout.


## 5. Upstream Contribution Strategy

### 5.1 Related Upstream Work

### Most Relevant Upstream PR: #4007

[Stop the SSO sign-in loop for users without permission](https://github.com/temporalio/ui/pull/4007)

Merged on October 12, 2026.

This PR addresses SSO sign-in loops caused by Permission Denied
(HTTP 403 Forbidden) responses.

However, it explicitly acknowledges a remaining limitation:
a denied request for an individual namespace or page still
redirects the user to the login page.

This limitation is directly related to I-2 and I-3.

The maintainers also identified a follow-up improvement:
display permission errors within the application while
preserving the application shell and navigation.

Interestingly, an in-app Permission Denied implementation
was attempted but subsequently reverted in the same PR:

- 4f8cb9a: Show 403 inside the app instead of sending the user to sign in.
- 4b6a1b2: Revert the above change.

The proposed configurable approach (S6) may address the
remaining limitation while preserving backward compatibility
for existing deployments and applications consuming the
Temporal UI package.

Before implementing S6, we should discuss the existing
follow-up plan with upstream maintainers to avoid duplicated
efforts and agree on the preferred implementation.

The original in-app Permission Denied handling implementation
(commit 4f8cb9a) was reverted in commit 4b6a1b2.

The stated reason was its potential impact on other applications
consuming the Temporal UI package. Additional compatibility
testing was required before adopting the new behavior.

The revert does not indicate a rejection of in-app Permission
Denied handling as a design direction.

Our proposed configurable approach (S6) may mitigate this
compatibility concern by preserving the existing default behavior
and allowing deployments to explicitly opt into the new behavior.

References:
- https://github.com/temporalio/ui/pull/4007
- https://github.com/temporalio/ui/commit/4f8cb9a
- https://github.com/temporalio/ui/commit/4b6a1b2

Relevant upstream issues and pull requests:

| Reference | Description | Relevance |
|---|---|---|
| [temporalio/temporal#11639](https://github.com/temporalio/temporal/issues/11639) | Namespace-scoped permissions and cluster-scoped API dependencies | Related background |
| [temporalio/ui#4143](https://github.com/temporalio/ui/issues/4143) | Support UI usage with namespace-level permissions | Related background |
| [temporalio/ui#4144](https://github.com/temporalio/ui/pull/4144) | Allow namespace-scoped users to load the UI without cluster-level access | Addresses UI initialization, not general Permission Denied handling |
| [Official Security Documentation](https://docs.temporal.io/self-hosted-guide/security#system-permissions) | Recommends using a custom Authorizer for required cluster-scoped read-only APIs | Directly supports our existing architecture |

PR #4144 addresses UI initialization problems for users who lack permissions for cluster-scoped APIs.

Our deployment already addresses this problem through the custom Authorizer plugin.

We explicitly allow:

- `GetClusterInfo`
- `ListNamespaces`

Therefore, our current problem is different from the problem addressed by PR #4144.

| Aspect | Our Existing Implementation | PR #4144 | Proposed Solution |
|---|---|---|---|
| UI initialization | Allow required APIs through custom Authorizer | Tolerate selected API denials | No additional changes |
| Namespace list | Available | May be unavailable or incomplete | Unchanged |
| Unauthorized namespace access | Login redirect | Not generally addressed | Preserve session |
| Unauthorized Nexus access | Login redirect | Not generally addressed | Preserve session |
| Shared Permission Denied handling | Upstream behavior | Not generally changed | Configurable |

Our proposal should be treated as a generic UI enhancement, rather than a replacement for PR #4144.


### 5.2 Submit a GitHub Issue Before Implementing the PR

We should first submit a GitHub Issue to the upstream `temporalio/ui` repository.

Issue submission:

https://github.com/temporalio/ui/issues/new/choose

Suggested issue title:

> Make Permission-Denied login redirects configurable in self-hosted Temporal UI

The issue should focus on:

- The official support for custom Authorizer plugins.
- Namespace-level authorization use cases.
- Unexpected login redirects following Permission Denied.
- Namespace and Nexus as reproducible examples.
- A generic, backward-compatible solution.
- Authentication recovery compatibility.
- Our willingness to contribute the implementation and tests.

The issue should not expose:

- Internal ACL metadata schemas.
- Internal infrastructure details.
- Internal identity-provider configuration.
- Proprietary permission-management implementations.


### 5.3 Why Submit an Issue First

Submitting an issue before implementing the PR allows upstream maintainers to provide early feedback on:

- Whether they consider the current behavior a bug or a feature.
- Whether a configuration option is preferred.
- Whether the default behavior should change.
- The preferred configuration name.
- Compatibility with existing authentication mechanisms.
- Whether a related implementation is already planned.

This can reduce unnecessary implementation work and repeated PR revisions.

It may shorten the overall contribution process, although upstream review and merge timelines cannot be guaranteed.

Temporal UI has accepted external contributions for related namespace-level authorization issues, including PR #4144.


### 5.4 Contribution Workflow

```mermaid
flowchart LR
    subgraph Preparation["1. Preparation"]
        direction TB
        A["Confirm deployed behavior"]
        B["Reproduce on upstream release"]
        C["Submit GitHub Issue"]
        A --> B --> C
    end

    subgraph Contribution["2. Contribution"]
        direction TB
        D["Agree on design with maintainers"]
        E["Implement minimal change<br/>and regression tests"]
        F["Submit PR for review"]
        D --> E --> F
    end

    subgraph Adoption["3. Adoption"]
        direction TB
        G["Upstream merge and official release"]
        H["Adopt official image and configuration"]
        I["Remove temporary internal patch"]
        G --> H --> I
    end

    C --> D
    F --> G
```

Implementation checklist:

- [ ] Confirm deployed Temporal Server and UI versions.
- [ ] Capture browser network traces for denied Namespace requests.
- [ ] Capture browser network traces for denied Nexus requests.
- [ ] Verify whether login redirects also clear session cookies.
- [ ] Reproduce the behavior against an upstream release.
- [ ] Audit all shared and independent Permission Denied handlers.
- [ ] Verify existing authentication recovery behavior.
- [ ] Submit a GitHub Issue.
- [ ] Obtain feedback from upstream maintainers.
- [ ] Agree on the preferred implementation.
- [ ] Implement the minimal generic change.
- [ ] Add unit and integration tests.
- [ ] Submit an upstream PR.
- [ ] Address review feedback.
- [ ] Adopt the official release containing the change.
- [ ] Remove any temporary downstream patch.


### 5.5 Temporary Internal Solution

If the upstream solution is not available before our production rollout, we can maintain a small, isolated UI patch temporarily.

The temporary patch should:

- Be based on an official UI release tag.
- Modify shared Permission Denied handling only.
- Avoid feature-specific ACL logic.
- Be independently reviewable and testable.
- Be easy to remove once the upstream fix is available.

```mermaid
flowchart LR
    subgraph Temporary["Temporary internal solution"]
        A["Official UI release"] --> B["Minimal internal patch"]
        B --> C["Internal CI build"] --> D["Custom UI image"]
    end

    subgraph LongTerm["Long-term upstream solution"]
        F["Official release<br/>with upstream fix"] --> G["Official image<br/>and configuration"]
    end

    D --> E["ArgoCD / Kubernetes<br/>Deployment"]
    G --> E
```

The temporary patch must pass the authentication compatibility tests before being used in production.


## 6. Final Recommendation

The recommended strategy is:

| Area | Decision |
|---|---|
| Custom ClaimMapper | Keep existing implementation |
| Custom Authorizer | Keep existing implementation |
| Namespace-level ACL | Keep existing implementation |
| Cluster-scoped UI initialization APIs | Keep existing allow rules |
| Namespace filtering (I-1) | Defer |
| Nexus menu visibility | Keep existing behavior |
| Nexus authorization | Continue enforcement through custom Authorizer |
| Permission Denied handling (I-2, I-3) | Introduce configurable shared handling |
| Temporal Server core changes | Avoid for the initial solution |
| Long-term UI customization | Avoid |
| Upstream contribution | Submit Issue first, followed by PR |

The proposed solution should allow authenticated users to receive Permission Denied errors without being unnecessarily redirected to the login page.

It is intended to cover Namespace and Nexus access, as well as other features that use the same shared Permission Denied error-handling path.

Other feature scenarios remain prospective regression-test cases, not additional observed issues.

The long-term objective is to deploy official Temporal images with configuration changes, while maintaining our custom authorization logic entirely within the supported plugin architecture.


## 7. Investigation Scope and Open Questions

Source investigation date: 2026-12-11.

The investigation is based on the publicly available upstream source code and official documentation.

The following items still require validation:

- Exact behavior of our deployed UI release.
- Complete inventory of independent Permission Denied handlers.
- Authentication cookie and session behavior during login redirects.
- Token expiration and refresh behavior when redirects are disabled.
- Availability of suitable extension mechanisms in the target release.
- Exact implementation size after selecting the target release.
- Upstream maintainers' preferred design.

The proposed configuration is not currently available upstream.

The implementation and LOC estimates have not yet been validated through a compiled patch or integration tests.



### Downstream Maintenance Strategy

Our preferred approach is to use official Temporal UI releases without maintaining customized UI or UI Server code.

However, if the upstream contribution and release timeline cannot meet our production requirements, a temporary downstream solution may be necessary.

#### Candidate Approaches

| ID | Approach | Description | Pros | Cons |
|---|---|---|---|---|
| M1 | Wait for upstream release (Preferred) | Submit an upstream Issue and PR, and adopt the official release containing the solution | No downstream code maintenance; no custom image build; fully aligned with our design principles | Upstream acceptance and release timeline are uncertain; may delay production rollout |
| M2 | Release-based Fork + Cherry-pick | Maintain a small set of independent customization commits. For each upgrade, create a new branch from the target upstream release and selectively cherry-pick the required commits | Explicit control over downstream changes; easy to drop changes already adopted upstream; preserves existing release branches; suitable for limited customization | Requires an internal repository and custom image build; manual conflict resolution and regression testing may be required during upgrades |
| M3 | Fork + Rebase | Maintain a downstream development branch and rebase its customization commits onto newer upstream versions | Convenient for continuous development and interconnected changes; automatically carries forward the downstream commit series; maintains a linear history | Rewrites branch history; less convenient for selectively retiring customizations; may carry forward obsolete changes unless explicitly reviewed |
| M4 | Upstream Release + Patch Files | Maintain patch files and apply them to pinned upstream source code during CI builds | No full downstream source repository required; customization scope is explicit; lightweight repository | Less convenient for development, code review, and conflict resolution; patch compatibility must be verified during upgrades |

#### Recommended Strategy

- Primary approach: M1 — Wait for an official upstream release.
- Fallback approach: M2 — Release-based Fork + Selective Cherry-pick.
- Avoid M3 unless we introduce substantial and continuous downstream development.
- M4 is viable but less convenient than commit-based maintenance for changes spanning multiple components.

If M2 is required, we should follow these guidelines:

- Base internal release branches on official upstream release tags.
- Keep each customization small, independent, and self-contained.
- Use squash merges so that each logical PR corresponds to a single commit.
- Cherry-pick only the customizations that are still required when upgrading.
- Perform compatibility checks and regression testing for every upgrade.
- Continue contributing generic improvements to the upstream community.
- Monitor upstream releases and security fixes.
- Retire downstream customizations as soon as equivalent upstream solutions become available.

#### Exit Strategy

Once an official release provides an equivalent solution:

- Stop maintaining the corresponding downstream customization.
- Stop building custom UI images if no other customizations remain.
- Switch back to the official Temporal UI image.
- Control the behavior through official configuration.

The downstream fork should be treated as a temporary delivery mechanism, rather than a long-term product development branch.
