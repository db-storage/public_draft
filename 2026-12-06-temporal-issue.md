Make Permission Denied (HTTP 403) login redirects configurable in Temporal UI

## Description

Temporal officially supports fine-grained authorization through
custom Authorizer plugins in self-hosted deployments.

However, when an authenticated user attempts to access a resource
without sufficient permissions, Temporal UI redirects the user
to the login page upon receiving a Permission Denied
(HTTP 403 Forbidden) response.

This interrupts the user's interaction with other resources
that they are authorized to access.

## Steps to Reproduce

1. Deploy a self-hosted Temporal cluster with OIDC authentication
   and a custom Authorizer.
2. Grant a user access to Namespace A but not Namespace B.
3. Allow the cluster-scoped read-only APIs required by the UI,
   such as ListNamespaces and GetClusterInfo, as recommended
   in the official security documentation.
4. Log in to Temporal UI.
5. Select Namespace B from the namespace selector.

Alternatively, navigate to Nexus Endpoints without the required
cluster-level permissions.

## Actual Behavior

The custom Authorizer denies the request.

Temporal UI receives a Permission Denied (HTTP 403 Forbidden)
response and redirects the user to the login page.

The user has to log in again to continue accessing authorized
resources.

## Expected Behavior

For resource-level authorization failures, Temporal UI should
be able to:

- Display an appropriate Permission Denied error.
- Preserve the authenticated session.
- Allow the user to navigate to other authorized resources.
- Preserve existing server-side authorization enforcement.

Authentication recovery for HTTP 401 Unauthorized should
remain unchanged.

## Root Cause

The shared error handlers in Temporal UI invoke
`redirectForbidden()` when an HTTP 403 response is received:

- `handleError()`
- `handleUnauthorizedOrForbiddenError()`

Relevant source:

https://github.com/temporalio/ui/blob/main/src/lib/utilities/handle-error.ts

As a result, the behavior is not specific to namespaces or
Nexus Endpoints. Other APIs using the same error-handling
path may also trigger an unexpected login redirect.

## Proposed Solution

Introduce an optional configuration setting to control
Permission Denied login redirects.

For example:

```yaml
auth:
  redirectOnForbidden: false
```

With a corresponding Docker environment variable:

```bash
TEMPORAL_AUTH_REDIRECT_ON_FORBIDDEN=false
```

The default value could be `true` to preserve backward
compatibility.

| Response | Default behavior | redirectOnForbidden=false |
|---|---|---|
| HTTP 401 Unauthorized | Existing authentication redirect | Unchanged |
| HTTP 403 Forbidden | Existing login redirect | Display permission error without login redirect |
| Other errors | Existing behavior | Unchanged |

The change could be implemented at the shared error-handling
layer rather than adding feature-specific workarounds.

No changes to the Authorizer interface or server-side
permission enforcement should be required.

## Compatibility Considerations

Temporal Server may also return PERMISSION_DENIED for certain
authentication-related failures.

The implementation should therefore verify that token expiration,
token refresh failures, and other authentication recovery
scenarios continue to work correctly.

## Related Issues and Documentation

- #4143
- #4144
- temporalio/temporal#11639
- https://docs.temporal.io/self-hosted-guide/security#system-permissions

PR #4144 addresses UI initialization when certain cluster-scoped
APIs return Permission Denied.

Our deployment already handles those initialization requirements
through a custom Authorizer, following the official security
recommendations.

This proposal addresses the more general behavior of redirecting
users to the login page following resource-level authorization
failures.

## Contribution

We would be happy to contribute a PR, including regression tests.

Before proceeding with the implementation, we would appreciate
feedback from the maintainers on whether a configurable
approach is preferred.
