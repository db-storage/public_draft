https://github.com/temporalio/temporal/blob/v1.32.1/common/headers/caller_info.go
CallerNameSystem = "system"

# Understanding the `system` Namespace in Temporal Metrics

## 1. Background

A significant number of requests with `namespace="system"` can be observed in Temporal History Service metrics.

This document addresses the following questions:

- Is `system` a real Temporal Namespace?
- Why does History Service generate so many system requests?
- How is the namespace label populated?
- How should these metrics be monitored?

The analysis is based on Temporal Server v1.32.1.

## 2. Key Findings

`system` is not a built-in Temporal Namespace. Instead, it is a predefined internal caller name (`CallerName`) used by Temporal Server.

Some metrics reuse `CallerName` as the `namespace` label. Therefore, the namespace label does not necessarily represent the actual Namespace to which a Workflow belongs.

| Namespace Label | Real Namespace | Description |
|---|---|---|
| `system` | No, in this context | Internal Temporal Server operations |
| `temporal-system` | Yes | Built-in Namespace for internal system Workflows |
| `default` | Yes | Default Namespace |
| Custom Namespace | Yes | User-defined Namespace |
| `_unknown_` | No | Namespace information is unavailable |

## 3. Source Code Analysis

### 3.1 CallerName Definition

Source:
[common/headers/caller_info.go](https://github.com/temporalio/temporal/blob/v1.32.1/common/headers/caller_info.go)

Temporal defines a predefined system caller name:

```go
CallerNameSystem = "system"
```

`CallerInfo.CallerName` can represent either:

- A business Namespace name.
- The predefined system caller name `system`.

Therefore, CallerName and Namespace are not equivalent concepts.

### 3.2 History Service Background Operations

Source:
[service/history/queues/queue_base.go](https://github.com/temporalio/temporal/blob/v1.32.1/service/history/queues/queue_base.go)

See `newQueueIOContext()`:

```go
func newQueueIOContext() (context.Context, context.CancelFunc) {
    ctx, cancel := context.WithTimeout(
        context.Background(), queueIOTimeout)
    ctx = headers.SetCallerInfo(
        ctx, headers.SystemBackgroundHighCallerInfo)
    return ctx, cancel
}
```

History Service explicitly sets the system CallerInfo when performing internal queue operations.

The corresponding CallerName is `system`.

### 3.3 Persistence Metric Collection

Source:
[common/persistence/persistence_metric_clients.go](https://github.com/temporalio/temporal/blob/v1.32.1/common/persistence/persistence_metric_clients.go)

The persistence metric collection layer retrieves CallerName from the request context:

```go
caller := headers.GetCallerInfo(ctx).CallerName
```

In `metricEmitter.recordRequestMetrics()`, CallerName is used as the namespace tag:

```go
handler := p.metricsHandler.WithTags(
    metrics.OperationTag(operation),
    metrics.NamespaceTag(caller),
)

metrics.PersistenceRequests.With(handler).Record(1)
```

This results in metrics such as:

```promql
persistence_requests{namespace="system"}
```

### 3.4 End-to-End Flow

| Step | Component | Behavior |
|---|---|---|
| 1 | History Queue | Performs background queue operations |
| 2 | Request Context | Sets SystemBackgroundHighCallerInfo |
| 3 | CallerInfo | CallerName is set to `system` |
| 4 | Persistence Client | Performs persistence operations |
| 5 | Metric Emitter | Uses CallerName as the namespace label |
| 6 | Prometheus | Collects metrics with namespace="system" |

## 4. Why Does History Service Generate So Many System Requests?

History Service performs numerous background operations at the History Shard level rather than at the Namespace level.

These operations may involve multiple business Namespaces and cannot necessarily be attributed to a single Namespace.

Typical persistence operations include:

| Operation | Description |
|---|---|
| `GetTransferTasks` | Retrieves pending Transfer Tasks |
| `GetTimerTasks` | Retrieves Timer Tasks |
| `GetVisibilityTasks` | Retrieves Visibility Tasks |
| `GetReplicationTasks` | Retrieves Replication Tasks |
| `UpdateShard` | Updates Shard metadata and processing progress |
| `RangeCompleteTransferTasks` | Batch cleanup of completed Transfer Tasks |
| `RangeCompleteTimerTasks` | Batch cleanup of completed Timer Tasks |

History Service may continue generating persistence requests even when there are no active business Workflows.

The request volume is influenced by:

- Number of History Shards.
- Internal queue polling frequency.
- Queue checkpoint frequency.
- Workflow activity.
- Shard ownership changes.
- Request failures and retries.

System Persistence QPS represents part of the internal operational overhead of a Temporal cluster. However, it is not entirely independent of business workloads.

## 5. Namespace Label Semantics Across Metrics

The namespace label may have different meanings across metric types.

| Metric | Namespace Label Source |
|---|---|
| `service_requests` | Namespace extracted from the RPC request, depending on the instrumentation |
| `client_requests` | CallerName from the request context |
| `persistence_requests` | CallerName from the request context |

History RPC Client source:

[client/history/metric_client.go](https://github.com/temporalio/temporal/blob/v1.32.1/client/history/metric_client.go)

The namespace label should not be universally interpreted as the actual Namespace associated with the underlying data.

In particular, caller-based attribution does not provide complete per-Namespace resource consumption accounting.

## 6. Prometheus Queries

### 6.1 Total History Persistence QPS

```promql
sum(
    rate(persistence_requests{
        service_name="history"
    }[5m])
)
```

### 6.2 System Persistence QPS

```promql
sum(
    rate(persistence_requests{
        service_name="history",
        namespace="system"
    }[5m])
)
```

### 6.3 System Persistence QPS by Operation

Identifies the primary sources of system persistence requests.

```promql
sort_desc(
    sum by (operation) (
        rate(persistence_requests{
            service_name="history",
            namespace="system"
        }[5m])
    )
)
```

### 6.4 Business Persistence QPS by Namespace

```promql
sum by (namespace) (
    rate(persistence_requests{
        service_name="history",
        namespace!="",
        namespace!~"system|temporal-system|_unknown_"
    }[5m])
)
```

Note: This query measures persistence requests attributed to business callers, rather than the total persistence workload generated by each business Namespace.

### 6.5 System Persistence Error Ratio

```promql
sum(
    rate(persistence_errors{
        service_name="history",
        namespace="system"
    }[5m])
)
/
sum(
    rate(persistence_requests{
        service_name="history",
        namespace="system"
    }[5m])
)
```

### 6.6 System Persistence Request Ratio

Measures the proportion of system persistence requests relative to all History Service persistence requests.

```promql
sum(
    rate(persistence_requests{
        service_name="history",
        namespace="system"
    }[5m])
)
/
sum(
    rate(persistence_requests{
        service_name="history"
    }[5m])
)
```

### 6.7 System RPC Client QPS by Operation

```promql
sort_desc(
    sum by (operation) (
        rate(client_requests{
            service_name="history",
            namespace="system"
        }[5m])
    )
)
```

## 7. Monitoring Recommendations

Separate system operations from business operations in Grafana dashboards.

| Dashboard Panel | Purpose |
|---|---|
| Total Persistence QPS | Monitor overall persistence request volume |
| System Persistence QPS | Monitor internal system request volume |
| System Persistence QPS by Operation | Identify major sources of internal requests |
| System Persistence Error Ratio | Detect failures in background operations |
| System Persistence Latency | Detect persistence performance degradation |
| System Persistence Request Ratio | Measure the proportion of internal requests |
| Business Persistence QPS by Namespace | Monitor persistence requests attributed to business callers |
| Internal Workflow Persistence QPS | Monitor requests attributed to `temporal-system` |
| System RPC Client QPS | Monitor internal outgoing RPC traffic |

Key considerations:

- Do not exclude `namespace="system"` from cluster-level monitoring.
- System requests generate real persistence workload on Cassandra or other persistence backends.
- System requests are not invalid or unnecessary requests.
- High System QPS does not necessarily indicate a performance problem.
- Namespace labels alone are insufficient for accurate per-Namespace resource consumption accounting.
- Unexpected increases in System QPS should be investigated alongside operation distribution, latency, error rate, and History Shard health.
- Establish a System Persistence QPS baseline before onboarding production workloads.

## 8. Verification and Follow-up

### 8.1 Verify Registered Namespaces

```bash
temporal operator namespace describe --namespace system

temporal operator namespace describe --namespace temporal-system
```

### 8.2 Verify Source Code Locally

```bash
git grep -n 'CallerNameSystem' v1.32.1

git grep -n 'SystemBackgroundHighCallerInfo' v1.32.1

git grep -n 'NamespaceTag(caller)' v1.32.1

git grep -n 'newQueueIOContext' v1.32.1
```

### 8.3 Follow-up Tasks

- [ ] Confirm the actual metric names and labels exposed by the cluster.
- [ ] Identify the top system persistence operations by QPS.
- [ ] Trace the major system operations to their corresponding source code paths.
- [ ] Establish a System Persistence QPS baseline for an idle cluster.
- [ ] Analyze the correlation between System QPS and the number of History Shards.
- [ ] Analyze the correlation between System QPS and business workload.
- [ ] Evaluate the impact of system persistence requests on Cassandra resource consumption.
- [ ] Investigate abnormal system request spikes.
- [ ] Define appropriate alerting thresholds based on observed baselines.
- [ ] Update Grafana dashboards to distinguish system and business workloads.

## 9. Limitations

- The source code explains how the `system` label is generated, but the operation distribution of the actual cluster has not been verified.
- The listed operations are representative examples, not confirmed sources of the observed traffic.
- PromQL queries may require adjustments based on the actual metric names, labels, exporter configuration, and Prometheus relabeling rules.
- Persistence request counts represent logical persistence operations and may not correspond one-to-one with physical Cassandra requests.

## 10. References

All source code references are pinned to Temporal Server v1.32.1.

- [Temporal Server v1.32.1](https://github.com/temporalio/temporal/tree/v1.32.1)
- [CallerInfo Definition](https://github.com/temporalio/temporal/blob/v1.32.1/common/headers/caller_info.go)
- [History Queue Base](https://github.com/temporalio/temporal/blob/v1.32.1/service/history/queues/queue_base.go)
- [Persistence Metric Clients](https://github.com/temporalio/temporal/blob/v1.32.1/common/persistence/persistence_metric_clients.go)
- [History RPC Metric Client](https://github.com/temporalio/temporal/blob/v1.32.1/client/history/metric_client.go)
