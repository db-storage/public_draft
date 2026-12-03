
# Temporal API Authorization Policy Hardening

## 1. Background

The company operates self-hosted Temporal clusters with customized authentication and authorization mechanisms.

The current authorization architecture includes:

- Okta authentication for human users.
- SPIRE-based authentication for workloads.
- Custom ClaimMapper implementations.
- Cassandra-based ACL management.
- Namespace-level permissions.
- Separate identity types through `user_type`.
- Frontend-side authentication and authorization.

Human users and workloads are already distinguished by their respective `user_type` values. Redesigning this identity separation is outside the scope of this document.

### 1.1 Current Issue

After successful SSO login, Temporal Web UI may fail to initialize because the authenticated user does not have system-level permissions.

The UI calls the following cluster-scoped APIs:

- `ListNamespaces`
- `GetClusterInfo`

These APIs require system-level permissions under the Temporal Default Authorizer, even when the user already has admin permissions on one or more namespaces.

Official documentation:

https://docs.temporal.io/self-hosted-guide/security#system-permissions

Related GitHub issue:

https://github.com/temporalio/temporal/issues/11639

### 1.2 Objectives

- Resolve UI initialization failures.
- Identify other APIs with similar authorization requirements.
- Preserve namespace-level permission isolation.
- Avoid unnecessary system-level permissions.
- Maintain compatibility with SDK and Worker initialization.
- Handle Temporal internal service calls correctly.
- Prevent authorization regressions during Temporal upgrades.
- Establish a comprehensive authorization test matrix.

### 1.3 Non-Goals

- Redesign human or workload authentication.
- Change the existing `user_type` model.
- Move namespace ACL management into Okta.
- Redesign the Cassandra ACL schema unless necessary.
- Grant unrestricted cluster-level permissions to ordinary users.

## 2. Temporal Default Authorization Behavior

### 2.1 API Scope and Access Level

Temporal defines API authorization metadata in:

https://github.com/temporalio/temporal/blob/main/common/api/metadata.go

Each API is classified by two primary properties:

| Property | Value | Description |
|---|---|---|
| Scope | ScopeCluster | Operation applies to the cluster |
| Scope | ScopeNamespace | Operation applies to a namespace |
| Scope | ScopeUnknown | Unknown or unclassified scope |
| Access | AccessReadOnly | Read-only operation |
| Access | AccessWrite | Write operation |
| Access | AccessAdmin | Administrative operation |
| Access | AccessUnknown | Unknown access level |

These classifications are used by the Default Authorizer.

A Custom Authorizer can implement additional or alternative authorization rules.

### 2.2 Default Authorization Logic

Temporal Default Authorizer:

https://github.com/temporalio/temporal/blob/main/common/authorization/default_authorizer.go

The effective role is determined by API scope.

For cluster-scoped APIs:

```go
hasRole = claims.System
```

For namespace-scoped APIs:

```go
hasRole = claims.System |
          claims.Namespaces[target.Namespace]
```

The effective role is compared against the required role for the API.

| Access Level | Required Role |
|---|---|
| AccessReadOnly | RoleReader |
| AccessWrite | RoleWriter |
| AccessAdmin | RoleAdmin |

### 2.3 System Roles

System roles apply to both cluster-scoped APIs and namespace-scoped APIs.

| System Role | Effective Permission |
|---|---|
| System Reader | Read access across all namespaces |
| System Writer | Non-administrative access across all namespaces |
| System Admin | Administrative access across all namespaces |

Therefore, system-level permissions must not be treated merely as permissions for cluster-scoped APIs.

### 2.4 Why the Official Workaround Is Insufficient

The official documentation suggests granting:

```text
temporal-system:read
```

For a custom ClaimMapper, this is effectively equivalent to:

```go
claims.System = authorization.RoleReader
```

This resolves UI initialization failures but also grants read access across all namespaces.

Example:

A user originally has read access only to the `payment` namespace.

| API | Original ACL | After Granting System Reader |
|---|---|---|
| ListNamespaces | Deny | Allow |
| GetClusterInfo | Deny | Allow |
| ListWorkflowExecutions(payment) | Allow | Allow |
| ListWorkflowExecutions(inventory) | Deny | Allow |
| GetWorkflowExecutionHistory(inventory) | Deny | Allow |
| DescribeWorkflowExecution(inventory) | Deny | Allow |

This violates namespace isolation.

The official documentation also explicitly recommends a Custom Authorizer when system-level read permission is broader than intended.

## 3. API Authorization Review

### 3.1 Cluster-Scoped WorkflowService APIs

The following APIs are classified as cluster-scoped, read-only operations in the reviewed Temporal source.

| API | Default Scope | Default Access | Proposed Policy |
|---|---|---|---|
| ListNamespaces | Cluster | ReadOnly | Cluster Discovery |
| GetClusterInfo | Cluster | ReadOnly | Cluster Discovery |
| GetSystemInfo | Cluster | ReadOnly | Health / Compatibility |
| GetSearchAttributes | Cluster | ReadOnly | Conditional Metadata Access |

#### ListNamespaces

Required by Temporal Web UI to populate the namespace list.

Recommendation:

- Allow authenticated human users with at least one effective namespace permission.
- Do not grant System Reader.
- Decide whether namespace names and metadata require response filtering.
- Preserve namespace ACL checks for all subsequent operations.

#### GetClusterInfo

Used to retrieve cluster information and capabilities.

Recommendation:

- Allow authenticated human users with at least one effective namespace permission.
- Allow workloads only if required by their actual client behavior.
- Review the returned cluster information for sensitive metadata.

#### GetSystemInfo

Used by SDKs to discover server capabilities and compatibility information.

Recommendation:

- Preserve Temporal's built-in health and compatibility API behavior.
- Verify that SDK initialization succeeds.
- Do not require system-level ACL permissions for this operation.

#### GetSearchAttributes

Legacy cluster-scoped Search Attribute discovery API.

Recommendation:

- Determine whether the deployed UI or SDK still uses this API.
- Allow it only when required.
- Prefer namespace-scoped `OperatorService.ListSearchAttributes` where supported.
- Review potential cluster-wide metadata exposure.

### 3.2 OperatorService APIs

Some OperatorService APIs have read-oriented names but require administrative permissions under the Default Authorizer.

| API | Scope | Default Access | Proposed Policy |
|---|---|---|---|
| ListClusters | Cluster | Admin | Platform Admin |
| AddOrUpdateRemoteCluster | Cluster | Admin | Platform Admin |
| RemoveRemoteCluster | Cluster | Admin | Platform Admin |
| ListNexusEndpoints | Cluster | Admin | Conditional Metadata Access |
| GetNexusEndpoint | Cluster | Admin | Conditional Metadata Access |
| CreateNexusEndpoint | Cluster | Admin | Platform Admin |
| UpdateNexusEndpoint | Cluster | Admin | Platform Admin |
| DeleteNexusEndpoint | Cluster | Admin | Platform Admin |
| ListSearchAttributes | Namespace | ReadOnly | Namespace ACL |
| AddSearchAttributes | Namespace | Admin | Explicit Administrative Policy |
| RemoveSearchAttributes | Namespace | Admin | Explicit Administrative Policy |
| DeleteNamespace | Namespace | Admin | Platform Admin |

The exact API list must be generated from the deployed Temporal Server version.

Do not assume that an API beginning with `List`, `Get`, or `Describe` is necessarily classified as read-only.

### 3.3 AdminService APIs

The reviewed Temporal source classifies AdminService methods as:

```go
Scope:  ScopeCluster
Access: AccessAdmin
```

Recommendation:

- Deny AdminService access to ordinary human users.
- Deny AdminService access to ordinary SDK workloads.
- Allow explicitly authorized platform administrators.
- Allow trusted internal services only when required.
- Review newly introduced AdminService APIs during upgrades.

The default metadata implementation classifies AdminService using its service prefix.

Therefore, metadata classification alone cannot guarantee that newly introduced AdminService methods have been individually reviewed.

### 3.4 Namespace Administrative APIs

Namespace Admin permissions may include operations that should remain under platform-team or GitOps control.

| API | Default Access | Recommended Company Policy |
|---|---|---|
| RegisterNamespace | Admin | Platform Admin |
| UpdateNamespace | Admin | Platform Admin or explicitly delegated policy |
| DeprecateNamespace | Admin | Platform Admin |
| DeleteNamespace | Admin | Platform Admin |
| SoftDeleteNamespace | Admin | Platform Admin, if supported |
| RestoreNamespace | Admin | Platform Admin, if supported |
| AddSearchAttributes | Admin | Namespace Admin or Platform Admin |
| RemoveSearchAttributes | Admin | Namespace Admin or Platform Admin |

If namespace lifecycle management is controlled through GitOps, namespace-level administrators should not automatically receive lifecycle management permissions.

Search Attribute management also requires special consideration because the actual scope of its effects may depend on the visibility storage backend.

### 3.5 Other UI and SDK API Dependencies

In addition to cluster-scoped APIs, UI and SDK initialization may depend on namespace-scoped metadata APIs.

| API | Typical Purpose | Proposed Policy |
|---|---|---|
| DescribeNamespace | Namespace information | Namespace Reader |
| ListWorkflowExecutions | Workflow listing | Namespace Reader |
| CountWorkflowExecutions | Workflow statistics | Namespace Reader |
| DescribeWorkflowExecution | Workflow details | Namespace Reader |
| GetWorkflowExecutionHistory | Workflow history | Namespace Reader |
| DescribeTaskQueue | Task queue information | Namespace Reader |
| ListSchedules | Schedule listing | Namespace Reader |
| DescribeSchedule | Schedule details | Namespace Reader |
| ListWorkerDeployments | Worker deployment discovery | Namespace Reader, if supported |
| DescribeWorkerDeployment | Deployment information | Namespace Reader, if supported |
| ListWorkers | Worker information | Namespace Reader, if supported |

These APIs should remain subject to namespace ACL checks.

Do not add them to a global allowlist simply because the UI calls them frequently.

## 4. Proposed Authorization Policy

### 4.1 Design Principles

1. Preserve the existing authentication architecture.
2. Preserve the existing `user_type` separation.
3. Separate cluster discovery from system-level permissions.
4. Apply namespace permissions only to the corresponding namespace.
5. Use explicit API policies for exceptional operations.
6. Keep administrative permissions separate from ordinary namespace access.
7. Deny unclassified or unreviewed APIs by default.
8. Fail closed when required identity or permission information is unavailable.
9. Preserve necessary health-check and SDK compatibility behavior.

### 4.2 API Permission Categories

Introduce the following logical API permission categories in the Custom Authorizer.

| Category | Description | Authorization Source |
|---|---|---|
| HealthCheck | Health and server compatibility APIs | Built-in policy |
| ClusterDiscovery | UI initialization and cluster discovery | Authenticated identity + eligibility policy |
| ClusterMetadata | Cluster-level metadata discovery | Explicit API policy |
| NamespaceAccess | Namespace-scoped application operations | Cassandra ACL |
| NamespaceAdministration | Restricted namespace management | Explicit administrative policy |
| ClusterAdministration | Cluster management operations | System ACL or Platform Admin policy |
| InternalServiceAccess | Temporal internal service calls | Trusted service identity policy |
| Unknown | Unreviewed or unsupported API | Deny |

These categories are proposed company-specific policy abstractions.

They do not require introducing new native Temporal roles.

### 4.3 Human and Workload Identities

The existing `user_type` field already distinguishes human users from workloads.

The authorization policy should continue using the existing identity model.

| Property | Human User | Workload |
|---|---|---|
| Authentication | Okta | SPIRE |
| Identity Type | Human | Existing Workload / SDK type |
| Permission Source | Cassandra ACL | Cassandra ACL |
| Cluster Discovery | Enabled for eligible users | Only when required |
| Namespace Access | Existing human role policy | Existing workload role policy |
| Platform Administration | Explicit permission | Denied unless explicitly required |

The authenticated `user_type` must be derived from trusted server-side identity mapping.

A caller must not be able to change its identity type by providing an arbitrary request header or token attribute.

No additional identity classification mechanism is proposed.

## 5. Custom Authorizer Implementation

### 5.1 Recommended Architecture

Keep the existing ClaimMapper and PermissionModel.

Implement additional authorization policies in the Custom Authorizer.

```mermaid
flowchart TD
    H["Human User<br/>Okta Token"]
    W["Workload<br/>SPIRE Credential"]

    H --> CM
    W --> CM

    subgraph Frontend["Temporal Frontend"]
        CM["Existing ClaimMapper<br/>Validate Identity and user_type"]
        PM["Existing PermissionModel"]
        AUTH["Custom Authorizer<br/>Classify Full API Method Name"]

        HC["Health and Compatibility Policy"]
        CD["Cluster Discovery Policy"]
        MD["Cluster Metadata Policy"]
        NS["Namespace ACL Policy"]
        AD["Administrative Policy"]
        IS["Internal Service Policy"]
        UN["Unknown API: Deny"]

        CM --> PM
        PM --> AUTH

        AUTH --> HC
        AUTH --> CD
        AUTH --> MD
        AUTH --> NS
        AUTH --> AD
        AUTH --> IS
        AUTH --> UN
    end

    DB[("Cassandra ACL")]

    PM <-->|"Retrieve effective permissions"| DB
```

The diagram is conceptual.

Internal service authentication may use a separate trusted path, depending on the deployed Temporal topology.

### 5.2 Responsibility Separation

| Component | Responsibility |
|---|---|
| ClaimMapper | Validate identity and construct trusted claims |
| PermissionModel | Resolve direct and group-based ACL permissions |
| Custom Authorizer | Apply API-specific authorization policies |
| Default Authorizer | Optional fallback for reviewed compatible APIs |
| Response Filter | Filter namespace metadata when required |
| Audit Logger | Record authorization decisions and reasons |

Do not modify user roles merely to make a specific UI API succeed.

### 5.3 Initial Cluster Discovery Allowlist

The initial allowlist should contain only explicitly reviewed APIs.

```go
var clusterDiscoveryAPIs = map[string]struct{}{
    "/temporal.api.workflowservice.v1.WorkflowService/ListNamespaces": {},
    "/temporal.api.workflowservice.v1.WorkflowService/GetClusterInfo":  {},
}
```

Use the fully qualified gRPC method name rather than the short method name.

This prevents unintended matches between methods exposed by different services.

### 5.4 Eligibility for Cluster Discovery

Recommended initial policy:

- The caller has a verified identity.
- The caller has an eligible `user_type`.
- The caller has at least one valid effective namespace permission.
- The API is explicitly included in the discovery allowlist.

A platform administrator may also be allowed through an explicit platform administration policy.

Alternative policy:

Allow cluster discovery for every authenticated human user, including users with no namespace permissions.

This may provide a better UI experience, but exposes cluster metadata to users without namespace access.

The initial recommendation is to require at least one effective namespace permission.

### 5.5 Authorization Decision Flow

```text
Incoming API Request
    |
    +-- Built-in health / compatibility API?
    |       Yes -> Apply health policy
    |
    +-- Verified caller identity?
    |       No -> Deny
    |
    +-- Known and reviewed API?
    |       No -> Deny
    |
    +-- Restricted administrative API?
    |       Yes -> Apply explicit administrative policy
    |
    +-- Trusted internal service request?
    |       Yes -> Apply internal service policy
    |
    +-- Cluster discovery API?
    |       Yes -> Apply discovery policy
    |
    +-- Cluster metadata API?
    |       Yes -> Apply explicit metadata policy
    |
    +-- Namespace-scoped API?
    |       Yes -> Apply existing namespace ACL policy
    |
    +-- Other cluster-scoped API?
            Yes -> Require explicit cluster permission
            No  -> Deny
```

Administrative policies must also account for explicitly authorized internal services where necessary.

### 5.6 Go Implementation Sketch

The following code illustrates the decision flow.

It is pseudocode, not a complete or compilable implementation.

```go
type CustomAuthorizer struct {
    policy          *APIPolicy
    defaultDelegate authorization.Authorizer
}

func (a *CustomAuthorizer) Authorize(
    ctx context.Context,
    claims *authorization.Claims,
    target *authorization.CallTarget,
) (authorization.Result, error) {

    if target == nil {
        return deny(), nil
    }

    // Preserve the explicitly reviewed native health policy.
    if authorization.IsHealthCheckAPI(target.APIName) {
        return a.authorizeHealthCheck(ctx, claims, target)
    }

    // Identity must originate from trusted ClaimMapper logic.
    identity, ok := getVerifiedIdentity(ctx, claims)
    if !ok {
        return deny(), nil
    }

    // Use an explicit reviewed API registry.
    policy, ok := a.policy.Lookup(target.APIName)
    if !ok {
        return deny(), nil
    }

    // Restricted administrative operations must not fall
    // through to ordinary namespace authorization.
    if policy.IsRestrictedAdmin() {
        return a.authorizeAdministration(
            ctx, identity, claims, target, policy,
        )
    }

    // Temporal internal services use explicitly granted
    // permissions rather than ordinary user permissions.
    if identity.IsTrustedInternalService() {
        return a.authorizeInternalService(
            ctx, identity, target,
        )
    }

    switch policy.Category {

    case ClusterDiscovery:
        return a.authorizeClusterDiscovery(
            identity, claims, target,
        )

    case ClusterMetadata:
        return a.authorizeClusterMetadata(
            identity, claims, target,
        )

    case NamespaceAccess:
        return a.authorizeNamespace(
            ctx, identity, claims, target,
        )

    case ClusterAdministration:
        return a.authorizeAdministration(
            ctx, identity, claims, target, policy,
        )

    default:
        return deny(), nil
    }
}
```

Implementation notes:

- `getVerifiedIdentity` must use trusted authentication context.
- The existing `user_type` should be propagated to the Authorizer through trusted claims or context.
- The native `Claims` structure provides an `Extensions` field that may be used for custom identity information.
- Validate all effective namespace roles before use.
- Preserve principal information in successful authorization results when supported by the deployed version.
- Never return `DecisionAllow` together with an unintended authorization error.
- Do not infer internal service identity from the absence of a user token.
- Native health behavior must be tested at the full interceptor-chain level, not only at the Authorizer level.

### 5.7 Namespace Permission Validation

Example helper:

```go
func hasNamespacePermission(
    claims *authorization.Claims,
) bool {

    if claims == nil {
        return false
    }

    for _, role := range claims.Namespaces {
        if role != authorization.RoleUndefined &&
            role.IsValid() {
            return true
        }
    }

    return false
}
```

This helper only checks whether an effective namespace permission exists.

The actual namespace authorization logic must continue using the existing human and workload role policies.

### 5.8 Default Authorizer Compatibility

A wrapper around the Default Authorizer can reduce implementation effort.

However, delegation must occur only after applying the company-specific policy.

In particular:

- Do not delegate unknown APIs automatically.
- Do not delegate restricted administrative APIs automatically.
- Do not delegate workloads if their role semantics differ from the native role hierarchy.
- Do not allow system roles to bypass namespace isolation unintentionally.

Temporal roles are represented as bitmasks:

```go
RoleWorker = 1
RoleReader = 2
RoleWriter = 4
RoleAdmin  = 8
```

The Default Authorizer compares the effective numerical role against the API's required role.

For example, `RoleWorker` alone does not satisfy the default `RoleWriter` requirement for Worker polling APIs.

The existing workload-specific authorization implementation must therefore be preserved and tested.

## 6. Namespace Discovery and Information Exposure

### 6.1 ListNamespaces Response

Allowing `ListNamespaces` does not automatically restrict its response to namespaces accessible by the caller.

Example:

| Namespace | User Has Permission | Native Response May Include |
|---|---|---|
| payment | Yes | Yes |
| order | Yes | Yes |
| inventory | No | Yes |
| risk-control | No | Yes |
| temporal-system | No | Yes, if returned by the API |

The user may discover namespace names and other namespace metadata without having permission to access workflows in those namespaces.

This is a separate security consideration.

### 6.2 Filtering Options

| Solution | Pros | Cons |
|---|---|---|
| No filtering | Simple; no additional implementation | Exposes namespace metadata |
| UI filtering | Easy to implement; improves UI experience | Direct API access can bypass filtering |
| Frontend response filtering | Enforces server-side metadata isolation | Requires additional implementation and pagination handling |
| Custom namespace listing API | ACL-aware response by design | Requires UI integration and API maintenance |

### 6.3 Recommendation

Phase 1:

- Allow `ListNamespaces` under the cluster discovery policy.
- Preserve strict namespace ACL enforcement for all operations.
- Explicitly review whether namespace metadata exposure is acceptable.

Phase 2, if metadata confidentiality is required:

- Implement server-side response filtering.
- Reuse the existing effective namespace permissions.
- Ensure filtering applies to direct API requests as well as UI requests.

### 6.4 Pagination Considerations

Server-side response filtering must handle pagination correctly.

If an original response contains no authorized namespaces after filtering, but the original response contains a continuation token, the result is not necessarily the end of the namespace list.

Required tests:

- Mixed authorized and unauthorized namespaces.
- Empty filtered page with additional underlying pages.
- Multiple pages of authorized namespaces.
- No authorized namespace in the entire response.
- ACL changes between paginated requests.
- Invalid or manipulated pagination tokens.

The Authorizer interface alone cannot modify API responses.

## 7. Temporal Internal Service Authorization

### 7.1 Problem

Some Temporal operations may trigger additional internal RPCs.

The original external request may pass authorization, but a subsequent internal request may fail because the original identity or permission information is not propagated.

A reported example concerns SQL-backed Search Attributes.

Related issue:

https://github.com/temporalio/temporal/issues/6664

The issue describes authorization failures during internal namespace-related operations.

Whether this affects the deployed version must be verified.

### 7.2 Representative Failure Flow

```mermaid
sequenceDiagram
    participant U as Authorized User
    participant F as Temporal Frontend
    participant A as Authorizer
    participant I as Internal Frontend Client
    participant T as Target Frontend

    U->>F: Search Attribute operation
    F->>A: Authorize external request
    A-->>F: Allow
    F->>I: Execute internal operation
    I->>T: Internal namespace RPC
    T->>A: Authorize internal request
    A-->>T: Deny if internal identity is missing
    T-->>I: PermissionDenied
    I-->>F: Internal RPC failure
    F-->>U: Operation failed
```

This is a representative failure model, not a verified call trace for every Search Attribute API.

### 7.3 Recommended Policy

- Identify internal RPCs that reach an authorization-enabled Frontend.
- Determine whether they use a dedicated Internal Frontend.
- Determine how internal service credentials are propagated.
- Authenticate internal service identities using the existing trusted service mechanism.
- Grant only the permissions required by those services.
- Preserve authorization checks on the originating external request.

An internal service may reuse the existing workload identity type with an explicitly trusted service identity allowlist.

Introducing another `user_type` is not necessarily required.

### 7.4 Prohibited Workarounds

Do not implement the following:

- Allow all requests with missing tokens.
- Treat every SDK workload as a trusted internal service.
- Allow requests solely because they originate from an internal IP address.
- Unconditionally allow DescribeNamespace or UpdateNamespace.
- Grant System Admin to all workloads.
- Disable external Frontend authorization to resolve internal RPC failures.

### 7.5 Internal RPC Review Scope

| Operation | Potential Review Area |
|---|---|
| Search Attributes | Internal namespace lookup and update |
| Namespace lifecycle | Namespace administration and background processing |
| Workflow archival | Internal background operations |
| Cluster replication | Cross-cluster service authentication |
| Nexus | Endpoint discovery and operation dispatch |
| System workflows | Internal Worker and service access |
| Failover | Cluster and namespace management |

These are investigation areas, not confirmed authorization bugs.

## 8. Proposed API Policy Configuration

The following YAML illustrates a possible custom policy configuration.

It is not a native Temporal configuration schema.

```yaml
authorizationPolicy:
  denyUnknownAPIs: true

  clusterDiscovery:
    requireAuthenticatedIdentity: true
    requireNamespacePermission: true
    allowedUserTypes:
      - Human

    allowedAPIs:
      - /temporal.api.workflowservice.v1.WorkflowService/ListNamespaces
      - /temporal.api.workflowservice.v1.WorkflowService/GetClusterInfo

  clusterMetadata:
    enabled: false
    allowedAPIs: []

  namespaceAccess:
    useExistingACL: true
    allowImplicitSystemRead: false

  administration:
    requireExplicitPlatformPermission: true

    restrictedAPIs:
      - /temporal.api.workflowservice.v1.WorkflowService/RegisterNamespace
      - /temporal.api.workflowservice.v1.WorkflowService/UpdateNamespace
      - /temporal.api.workflowservice.v1.WorkflowService/DeprecateNamespace
      - /temporal.api.operatorservice.v1.OperatorService/DeleteNamespace

  internalServices:
    requireVerifiedServiceIdentity: true
    allowedIdentities: []

  namespaceDiscovery:
    filterResponse: false
```

The internal service allowlist must be populated from verified service requirements.

It must not contain broad wildcard identities without an explicit security review.

## 9. Implementation Plan

### 9.1 Phase 1: Resolve Current UI Initialization Issue

- Add a Custom Authorizer policy for ListNamespaces.
- Add a Custom Authorizer policy for GetClusterInfo.
- Remove any temporary System Reader permission granted solely for UI compatibility.
- Preserve existing namespace ACL behavior.
- Test users with namespace Reader, Writer, and Admin permissions.
- Verify that users cannot access unauthorized namespaces.

### 9.2 Phase 2: Review Cluster-Level API Dependencies

- Enumerate cluster-scoped APIs from the deployed Temporal version.
- Verify GetSystemInfo and health-check behavior.
- Review GetSearchAttributes usage.
- Review OperatorService metadata APIs.
- Identify optional UI features that require additional permissions.
- Add explicit policies only when required.

### 9.3 Phase 3: Review Internal RPCs

- Capture authorization failures from actual service calls.
- Review internal Frontend topology.
- Verify Search Attribute operations.
- Verify internal service identities.
- Configure least-privilege internal service policies.
- Test system workflows and background operations.

### 9.4 Phase 4: Administrative Policy Hardening

- Review namespace lifecycle APIs.
- Restrict cluster administration.
- Review Search Attribute management permissions.
- Review Nexus endpoint management permissions.
- Review destructive Workflow operations.
- Align administrative permissions with GitOps ownership.

### 9.5 Phase 5: Continuous Regression Testing

- Generate the API authorization inventory.
- Maintain an explicit reviewed API registry.
- Implement automated authorization tests.
- Add integration tests to CI.
- Detect API permission changes during Temporal upgrades.

## 10. Test Matrix

### 10.1 Test Identities

Create the following test identities.

| ID | User Type | Permissions |
|---|---|---|
| U0 | Unauthenticated | No verified identity |
| U1 | Human | Authenticated, no ACL |
| U2 | Human | Reader on namespace A |
| U3 | Human | Writer on namespace A |
| U4 | Human | Admin on namespace A |
| W1 | Workload | Worker permissions on namespace A |
| W2 | Workload | Worker permissions on namespace B |
| S1 | Trusted Internal Service | Explicit internal API permissions |
| A1 | Platform Administrator | Explicit platform administration permissions |

Assumptions:

- Namespace A and Namespace B both exist.
- Human and Workload identities use their existing distinct `user_type` values.
- Ordinary users have no system-level roles.
- Platform administrators have explicit administrative permissions.
- Namespace A and Namespace B are isolated.
- Internal service permissions are explicitly configured.

### 10.2 Result Legend

| Value | Meaning |
|---|---|
| A | Allow |
| D | Deny |
| H | Apply native health / compatibility policy |
| C | Conditional on an explicitly configured policy |
| E | Apply existing workload or namespace authorization policy |

An Allow result means authorization succeeds.

It does not guarantee that the operation itself succeeds for unrelated application or infrastructure reasons.

### 10.3 Cluster Discovery Test Matrix

| API | U0 | U1 | U2 | U3 | U4 | W1 | A1 |
|---|---|---|---|---|---|---|---|
| ListNamespaces | D | D | A | A | A | C | A |
| GetClusterInfo | D | D | A | A | A | C | A |
| GetSystemInfo | H | H | H | H | H | H | H |
| Health Check | H | H | H | H | H | H | H |
| GetSearchAttributes | D | D | C | C | C | C | A |
| ListClusters | D | D | D | D | D | D | A |
| ListNexusEndpoints | D | D | C | C | C | C | A |
| GetNexusEndpoint | D | D | C | C | C | C | A |

Conditional metadata APIs must be denied when no explicit policy is configured.

### 10.4 Namespace Read Test Matrix

All requests in this table target Namespace A.

| API | U0 | U1 | U2 | U3 | U4 | W1 | W2 | A1 |
|---|---|---|---|---|---|---|---|---|
| DescribeNamespace | D | D | A | A | A | E | D | A |
| ListWorkflowExecutions | D | D | A | A | A | E | D | A |
| CountWorkflowExecutions | D | D | A | A | A | E | D | A |
| DescribeWorkflowExecution | D | D | A | A | A | E | D | A |
| GetWorkflowExecutionHistory | D | D | A | A | A | E | D | A |
| QueryWorkflow | D | D | A | A | A | E | D | A |
| DescribeTaskQueue | D | D | A | A | A | E | D | A |
| ListSchedules | D | D | A | A | A | E | D | A |
| DescribeSchedule | D | D | A | A | A | E | D | A |
| ListSearchAttributes | D | D | A | A | A | E | D | A |

Workload-specific read permissions should follow the existing ACL semantics.

The purpose of this matrix is to detect regressions, not redefine the workload role model.

### 10.5 Namespace Write Test Matrix

All requests target Namespace A.

| API | U0 | U1 | U2 | U3 | U4 | W1 | W2 | A1 |
|---|---|---|---|---|---|---|---|---|
| StartWorkflowExecution | D | D | D | A | A | E | D | A |
| SignalWorkflowExecution | D | D | D | A | A | E | D | A |
| UpdateWorkflowExecution | D | D | D | A | A | E | D | A |
| RequestCancelWorkflowExecution | D | D | D | A | A | E | D | A |
| TerminateWorkflowExecution | D | D | D | A | A | E | D | A |
| ResetWorkflowExecution | D | D | D | A | A | E | D | A |
| DeleteWorkflowExecution | D | D | D | C | C | E | D | A |
| CreateSchedule | D | D | D | A | A | E | D | A |
| UpdateSchedule | D | D | D | A | A | E | D | A |
| DeleteSchedule | D | D | D | A | A | E | D | A |
| StartBatchOperation | D | D | D | C | C | E | D | A |

Destructive and batch operations may require stricter company-specific policies.

Their final expected behavior must be agreed upon before implementing the tests.

### 10.6 Worker API Regression Matrix

Human and Workload identities are already separated.

This matrix verifies that the existing separation remains effective after the Authorizer changes.

All requests target Namespace A.

| API | Human Reader | Human Writer | Human Admin | W1 | W2 |
|---|---|---|---|---|---|
| PollWorkflowTaskQueue | D | D | D | A | D |
| PollActivityTaskQueue | D | D | D | A | D |
| RespondWorkflowTaskCompleted | D | D | D | A | D |
| RespondWorkflowTaskFailed | D | D | D | A | D |
| RespondActivityTaskCompleted | D | D | D | A | D |
| RespondActivityTaskFailed | D | D | D | A | D |
| RecordActivityTaskHeartbeat | D | D | D | A | D |
| RespondQueryTaskCompleted | D | D | D | A | D |

The expected outcomes assume that the existing workload role grants these Worker operations.

Additional polling and response APIs must be included according to the deployed Temporal version.

### 10.7 Cross-Namespace Isolation Matrix

This is one of the most important regression test groups.

U2, U3, and U4 have permissions only on Namespace A.

| Request Targeting Namespace B | U2 | U3 | U4 | W1 | A1 |
|---|---|---|---|---|---|
| DescribeNamespace | D | D | D | D | A |
| ListWorkflowExecutions | D | D | D | D | A |
| DescribeWorkflowExecution | D | D | D | D | A |
| GetWorkflowExecutionHistory | D | D | D | D | A |
| QueryWorkflow | D | D | D | D | A |
| StartWorkflowExecution | D | D | D | D | A |
| SignalWorkflowExecution | D | D | D | D | A |
| TerminateWorkflowExecution | D | D | D | D | A |
| ListSchedules | D | D | D | D | A |
| CreateSchedule | D | D | D | D | A |
| PollWorkflowTaskQueue | D | D | D | D | C |
| ListSearchAttributes | D | D | D | D | A |
| AddSearchAttributes | D | D | D | D | A |

Also test:

- Requests with missing namespace.
- Requests with an empty namespace.
- Requests targeting a nonexistent namespace.
- Requests using unauthorized namespace identifiers.
- Requests containing nested resource references.
- Multi-operation requests.
- Cross-namespace commands and operations, if enabled.
- Nexus operations targeting resources in another namespace, if enabled.

For APIs without an authorized target namespace, authorization must fail.

A cluster discovery permission must not affect these results.

### 10.8 Administrative API Test Matrix

| API | Human Reader | Human Writer | Namespace Admin | Workload | Platform Admin |
|---|---|---|---|---|---|
| RegisterNamespace | D | D | D | D | A |
| UpdateNamespace | D | D | C | D | A |
| DeprecateNamespace | D | D | D | D | A |
| DeleteNamespace | D | D | D | D | A |
| SoftDeleteNamespace | D | D | D | D | A |
| RestoreNamespace | D | D | D | D | A |
| AddSearchAttributes | D | D | C | D | A |
| RemoveSearchAttributes | D | D | C | D | A |
| ListClusters | D | D | D | D | A |
| AddOrUpdateRemoteCluster | D | D | D | D | A |
| RemoveRemoteCluster | D | D | D | D | A |
| CreateNexusEndpoint | D | D | D | D | A |
| UpdateNexusEndpoint | D | D | D | D | A |
| DeleteNexusEndpoint | D | D | D | D | A |
| Reviewed AdminService API | D | D | D | D | A |
| Unreviewed API | D | D | D | D | D |

Only APIs supported by the deployed Temporal version should be included in the executable integration tests.

### 10.9 Internal Service Test Matrix

| Scenario | Expected Result |
|---|---|
| Valid internal service identity and explicitly allowed API | Allow |
| Valid internal service identity and unapproved API | Deny |
| Ordinary workload impersonating internal service | Deny |
| Request without internal service credentials | Deny protected API |
| Invalid or expired service credentials | Reject |
| Authorized external operation triggering required internal RPC | Success |
| Unauthorized external operation triggering internal RPC | Deny external operation |
| SQL Search Attribute listing | Success when authorized |
| SQL Search Attribute modification | Success when authorized |
| Internal service requesting excessive permissions | Deny |
| System workflow execution | Success with required permissions |

### 10.10 Authentication and ACL Failure Tests

| Scenario | Expected Result |
|---|---|
| Missing authentication credentials | Deny protected API |
| Invalid JWT signature | Reject |
| Expired JWT | Reject |
| Incorrect issuer | Reject |
| Incorrect audience | Reject |
| Invalid SPIRE credential | Reject |
| Unknown user_type | Reject |
| Manipulated user_type | Reject |
| Missing verified identity | Reject |
| Authenticated user without ACL | Deny protected namespace access |
| Invalid ACL role | Deny affected permission |
| Cassandra ACL unavailable | Fail closed for ACL-dependent operations |
| Cassandra ACL query timeout | Fail closed for ACL-dependent operations |
| Empty ACL response | No namespace permission |
| Malformed ACL response | Fail closed |
| Removed user permission | Deny after effective revocation interval |
| Removed group membership | Deny after effective revocation interval |
| Unknown API | Deny |
| ClaimMapper error | Reject |
| Authorizer internal error | Deny |

Native health-check exceptions must be explicitly documented.

ACL-independent health checks should not be unnecessarily blocked by a Cassandra failure.

### 10.11 Group Permission Tests

The effective permissions returned by PermissionModel may combine direct user permissions and inherited group permissions.

| Scenario | Expected Result |
|---|---|
| Direct namespace permission only | Apply direct permission |
| Group namespace permission only | Apply inherited permission |
| Multiple groups granting the same permission | Apply effective permission |
| Direct and group permissions overlap | Apply existing merge policy |
| Membership removed | Remove inherited permission |
| Group permission revoked | Remove inherited permission |
| User has permission on A through a group | Allow discovery and permitted operations on A |
| User has no permission on B | Deny operations on B |
| Invalid group role | Do not grant invalid permission |

The existing role merge semantics must be preserved.

### 10.12 UI End-to-End Tests

| Scenario | Expected Result |
|---|---|
| Human Reader logs in | UI loads successfully |
| Human Writer logs in | UI loads successfully |
| Namespace Admin logs in | UI loads successfully |
| User has group-derived permission only | UI loads successfully |
| User has no ACL | No protected namespace access |
| User selects an authorized namespace | Workflow page loads |
| User selects an unauthorized namespace | Access denied |
| User opens an authorized workflow | Workflow details load |
| User opens an unauthorized workflow URL | Access denied |
| Reader attempts a write operation | Access denied |
| Writer performs an allowed operation | Operation succeeds |
| User navigates to Schedules | Page loads when authorized |
| User opens Task Queue information | Page loads when authorized |
| User opens Worker Deployment information | Page loads when supported and authorized |
| User opens Search Attribute information | Page loads when authorized |
| User opens Nexus pages | Apply explicit Nexus policy |
| User logs out and logs in as another user | No permission leakage |
| User permission changes during a session | Apply effective ACL refresh policy |

### 10.13 SDK and Worker End-to-End Tests

| Scenario | Expected Result |
|---|---|
| SDK client initialization | Success |
| SDK server capability discovery | Success |
| Worker startup | Success |
| Workflow Task polling | Success in authorized namespace |
| Activity Task polling | Success in authorized namespace |
| Workflow Task completion | Success |
| Activity Task completion | Success |
| Activity heartbeat | Success |
| Workflow execution | Success |
| Worker reconnect | Success with valid credentials |
| Workload credential rotation | Success with refreshed credentials |
| Worker polling unauthorized namespace | Deny |
| Worker calling restricted administrative API | Deny |
| Human ACL lookup failure | Does not unnecessarily affect valid workload operations |
| Workload authentication provider failure | Does not unnecessarily affect human authentication |

### 10.14 Regression Test for System Reader Privilege Expansion

This test specifically verifies the original problem.

Test steps:

1. Create Namespace A and Namespace B.
2. Grant a human user Reader permission only on Namespace A.
3. Ensure the user has no system-level permission.
4. Log in to Temporal Web UI.
5. Verify that ListNamespaces succeeds.
6. Verify that GetClusterInfo succeeds.
7. Verify that the user can read workflows in Namespace A.
8. Verify that the user cannot read workflows in Namespace B.
9. Verify that the user cannot retrieve workflow history in Namespace B.
10. Verify that claims.System has not been elevated.

Expected result:

UI initialization succeeds without granting cluster-wide namespace read access.

## 11. API Inventory and Upgrade Compatibility

### 11.1 API Inventory

Maintain an API authorization inventory derived from the exact deployed Temporal version.

Suggested fields:

| Field | Description |
|---|---|
| api_name | Fully qualified API method name |
| service | WorkflowService, OperatorService, AdminService, etc. |
| native_scope | Native Temporal API scope |
| native_access | Native Temporal access level |
| custom_category | Company-specific permission category |
| allowed_user_types | Eligible identity types |
| required_permission | Required ACL or administrative permission |
| internal_only | Whether access is restricted to internal services |
| review_status | Reviewed or unreviewed |
| test_id | Associated authorization test |
| temporal_version | Version used to generate the inventory |

Example:

```yaml
api:
  name: /temporal.api.workflowservice.v1.WorkflowService/ListNamespaces

  nativeScope: Cluster
  nativeAccess: ReadOnly

  customCategory: ClusterDiscovery

  allowedUserTypes:
    - Human

  requireNamespacePermission: true

  reviewStatus: reviewed

  tests:
    - cluster-discovery-001
    - namespace-isolation-001
```

### 11.2 API Inventory Sources

Use:

- Temporal API protobuf service definitions.
- Registered gRPC service descriptors.
- `common/api/metadata.go`.
- Native health-check API definitions.
- Custom API policies.
- Actual UI Server RPC traces.
- SDK and Worker integration test traces.
- Enabled Nexus or other non-gRPC authorization surfaces.

Do not rely exclusively on `metadata.go`.

Some services may use prefix-based classification, and some newly introduced methods may not have been individually reviewed.

### 11.3 Temporal Upgrade Workflow

For every Temporal Server or UI Server upgrade:

1. Generate the API inventory for the new version.
2. Compare it against the existing reviewed inventory.
3. Identify newly introduced APIs.
4. Identify removed APIs.
5. Identify changes to API scope.
6. Identify changes to API access level.
7. Identify new UI or SDK dependencies.
8. Review and update custom authorization policies.
9. Update the authorization test matrix.
10. Run integration tests before production deployment.

Example upgrade report:

| API | Change | Required Action |
|---|---|---|
| Newly introduced API | Added | Security review |
| Existing API | Scope changed | Policy review |
| Existing API | Access level changed | Permission review |
| Deprecated API | Removed | Remove obsolete policy |
| New UI dependency | Added | UI compatibility test |
| New internal RPC | Added | Internal service policy review |

### 11.4 CI Requirements

The CI pipeline should:

- Detect differences in API inventories.
- Fail when a newly introduced API has no reviewed policy.
- Execute positive and negative authorization tests.
- Execute cross-namespace isolation tests.
- Verify UI initialization.
- Verify Worker execution.
- Verify administrative restrictions.
- Verify ACL failure behavior.

Unknown APIs must not be silently allowed after an upgrade.

## 12. Logging and Observability

### 12.1 Authorization Decision Logging

Recommended structured fields:

| Field | Description |
|---|---|
| request_id | Request correlation identifier |
| cluster_id | Target Temporal cluster |
| api_name | Fully qualified API method |
| user_id | Verified caller identity |
| user_type | Existing authenticated identity type |
| namespace | Target namespace, if applicable |
| policy_category | Applied authorization category |
| decision | Allow or Deny |
| reason | Decision reason |
| latency_ms | Authorization latency |

Example:

```json
{
  "cluster_id": "temporal-prod",
  "api_name": "WorkflowService/ListNamespaces",
  "user_id": "alice@example.com",
  "user_type": "Human",
  "namespace": "",
  "policy_category": "ClusterDiscovery",
  "decision": "Allow",
  "reason": "HAS_NAMESPACE_PERMISSION"
}
```

Do not log:

- Raw JWTs.
- Client secrets.
- Private keys.
- Complete authentication headers.
- Sensitive workflow payloads.

### 12.2 Suggested Metrics

| Metric | Purpose |
|---|---|
| authorization_requests_total | Total authorization requests |
| authorization_denied_total | Denied requests |
| authorization_errors_total | Internal authorization errors |
| authorization_latency | Authorization processing latency |
| acl_query_errors_total | Cassandra ACL failures |
| acl_query_latency | Cassandra ACL query latency |
| unknown_api_denied_total | Unreviewed API requests |
| internal_rpc_denied_total | Internal service authorization failures |
| cluster_discovery_denied_total | UI discovery authorization failures |

These are proposed custom metric names.

Avoid using user IDs, request IDs, or other high-cardinality values as metric labels.

### 12.3 Investigation Workflow

When authorization errors are reported:

1. Identify the API method.
2. Identify the authenticated user_type.
3. Identify the verified caller.
4. Identify the target namespace.
5. Identify the API permission category.
6. Determine whether the request is external or internal.
7. Review the effective ACL.
8. Review the applied authorization policy.
9. Determine the reason for denial.
10. Add a regression test before changing the policy.

Do not resolve authorization failures by granting broad system permissions without understanding the underlying cause.

## 13. Implementation Checklist

| ID | Issue | Proposed Solution | Priority |
|---|---|---|---|
| AUTH-01 | ListNamespaces denied | Cluster Discovery Policy | P0 |
| AUTH-02 | GetClusterInfo denied | Cluster Discovery Policy | P0 |
| AUTH-03 | System Reader privilege expansion | Remove implicit system grants | P0 |
| AUTH-04 | SDK initialization compatibility | Review health and GetSystemInfo behavior | P0 |
| AUTH-05 | Cross-namespace access regression | Negative authorization tests | P0 |
| AUTH-06 | ACL failure handling | Fail closed for protected APIs | P0 |
| AUTH-07 | Internal RPC authorization failure | Trusted internal service policy | P1 |
| AUTH-08 | SQL Search Attribute operations | Internal RPC investigation and tests | P1 |
| AUTH-09 | Namespace metadata exposure | Decide and implement filtering if required | P1 |
| AUTH-10 | Excessive Namespace Admin permissions | Explicit administrative policy | P1 |
| AUTH-11 | Unknown or newly introduced APIs | Explicit reviewed API registry | P1 |
| AUTH-12 | Existing Human / Workload behavior | Regression tests for user_type separation | P1 |
| AUTH-13 | Destructive workflow operations | Review additional restrictions | P1 |
| AUTH-14 | Authorization observability | Structured logs and metrics | P1 |
| AUTH-15 | Nexus metadata authorization | Review when Nexus is enabled | P2 |
| AUTH-16 | Upgrade compatibility | Automated API inventory comparison | P1 |

Priorities:

- P0: Required for the initial secure fix.
- P1: Required for comprehensive authorization hardening.
- P2: Conditional on enabled features.

## 14. Acceptance Criteria

The implementation is considered successful when:

- Human users can log in to Temporal UI without System Reader permission.
- ListNamespaces and GetClusterInfo succeed for eligible users.
- Namespace-specific permissions remain unchanged.
- Unauthorized namespace operations are consistently denied.
- Existing Human and Workload identity separation is preserved.
- Existing SDK and Worker operations continue to work.
- Internal service calls succeed only with trusted, sufficient permissions.
- Ordinary users cannot invoke restricted administrative APIs.
- ACL failures do not cause authorization bypass.
- Unknown APIs are denied.
- Authorization decisions can be investigated through logs and metrics.
- Authorization regression tests are included in CI.
- Temporal upgrades trigger API permission reviews.

## 15. Final Recommendation

Do not resolve UI compatibility issues by granting System Reader to all human users.

Instead, implement a Custom Authorizer that:

1. Preserves the existing authentication and user_type model.
2. Introduces a narrowly scoped Cluster Discovery Policy.
3. Preserves existing Cassandra-based namespace authorization.
4. Handles internal service permissions explicitly.
5. Restricts sensitive administrative APIs.
6. Denies unreviewed APIs by default.
7. Includes a comprehensive automated authorization test matrix.

The immediate implementation can remain small.

The initial change should focus on ListNamespaces and GetClusterInfo, while verifying health-check compatibility and cross-namespace isolation.

Subsequent phases should address internal RPC dependencies, metadata exposure, administrative permissions, and upgrade compatibility.

The primary design principle is:

> Resolve API-specific authorization requirements without unnecessarily expanding the caller's namespace permissions.

## 16. References

### Official Documentation

- Temporal Platform Security:
  https://docs.temporal.io/self-hosted-guide/security

- System Permissions:
  https://docs.temporal.io/self-hosted-guide/security#system-permissions

- Authorizer Plugin:
  https://docs.temporal.io/self-hosted-guide/security#what-is-an-authorizer-plugin

- ClaimMapper and Authorization Examples:
  https://github.com/temporalio/samples-server/tree/main/extensibility/authorizer

### Temporal Server Source Code

- API Metadata:
  https://github.com/temporalio/temporal/blob/main/common/api/metadata.go

- Default Authorizer:
  https://github.com/temporalio/temporal/blob/main/common/authorization/default_authorizer.go

- Authorization Roles and Claims:
  https://github.com/temporalio/temporal/blob/main/common/authorization/roles.go

- Authorization Interceptor:
  https://github.com/temporalio/temporal/blob/main/common/authorization/interceptor.go

### Related GitHub Issues

- Issue #11639: UI authorization failures for namespace-scoped users:
  https://github.com/temporalio/temporal/issues/11639

- Issue #6664: SQL Search Attribute authorization failures:
  https://github.com/temporalio/temporal/issues/6664

### Temporal UI

- Temporal UI Server:
  https://github.com/temporalio/ui-server

- Temporal Web UI:
  https://github.com/temporalio/ui

## 17. Assumptions and Open Items

This document uses the existing company authentication and Cassandra ACL architecture as its design baseline.

The following items require confirmation:

- Exact deployed Temporal Server version.
- Exact deployed Temporal UI Server version.
- Existing Human and Workload role semantics.
- Whether authenticated users without ACL should be allowed to discover namespaces.
- Whether namespace names and metadata are considered sensitive.
- Whether Namespace Admin can manage Search Attributes.
- Whether destructive Workflow operations require additional permissions.
- Whether namespace lifecycle operations are exclusively managed through GitOps.
- Whether a dedicated Internal Frontend is enabled.
- Whether SQL, Elasticsearch, or another visibility backend is used.
- Whether Nexus and Worker Versioning features are enabled.
- Which internal RPCs require additional authorization policies.
- How internal service identities are currently propagated.
- How ACL revocation and caching are handled.

The API classifications were reviewed against the Temporal GitHub main branch.

They must be verified against the exact deployed release.

The proposed YAML configuration, Go pseudocode, and test matrices represent recommended company-specific behavior, not native Temporal configuration or completed integration tests.
