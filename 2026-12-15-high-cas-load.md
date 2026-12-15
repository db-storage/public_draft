
2. 建议增加三个 Panel，定位根因
Panel 1：Timer Task Processing QPS by Type
这是目前最重要的一个 Panel，看看实际在执行什么 Timer Task。
sum by (operation) (
  rate(task_requests{
    service_name="history",
    operation=~"Timer.*"
  }[$__rate_interval])
)


可能看到的任务类型包括：
Timer Task	含义
UserTimer	Workflow 主动设置的 Timer
ActivityTimeout	Activity 超时检查
ActivityRetry	Activity 重试
WorkflowTaskTimeout	Workflow Task 超时检查
WorkflowRunTimeout	Workflow Run 超时检查
WorkflowBackoff	Workflow 延迟启动
DeleteHistoryEvent	历史数据清理

Temporal 的 task_requests 支持通过 operation 区分具体内部任务类型。
GitHub+2

Panel 2：Timer Task Processing QPS by Namespace
看看是不是某个业务 Namespace 导致的。
sum by (namespace, operation) (
  rate(task_requests{
    service_name="history",
    operation=~"Timer.*"
  }[$__rate_interval])
)


Panel 3：Timer Queue Read Error QPS
排除失败和重试导致的读请求放大。
sum(
  rate(persistence_errors{
    service_name="history",
    namespace="system",
    operation="GetTimerTasks"
  }[$__rate_interval])
)



# Temporal History System Requests - Detailed Monitoring

## 1. Objective

Identify the actual operations behind the large number of requests with
`namespace="system"` in Temporal History Service.

The analysis is based on Temporal Server v1.32.1.

No Temporal Server code changes or additional metric instrumentation are
required. Existing metrics can be aggregated by the `operation` label.

## 2. System Persistence QPS by Operation

This panel identifies the persistence operations performed by History
Service on behalf of the internal system caller.

### PromQL

```promql
sum by (operation) (
    rate(persistence_requests{
        service_name="history",
        namespace="system"
    }[$__rate_interval])
)
```

### Grafana Configuration

| Setting | Value |
|---|---|
| Title | History - System Persistence QPS by Operation |
| Visualization | Time series |
| Unit | requests/sec |
| Legend | {{operation}} |
| Stack series | Normal |
| Legend mode | Table |
| Legend values | Mean, Max, Last |

Stacked series make it easier to observe both total system QPS and
the contribution of individual operations.

### Operation Interpretation

| Operation | Description | Type |
|---|---|---|
| `GetTimerTasks` | Retrieves scheduled timer tasks | Read |
| `GetTransferTasks` | Retrieves pending transfer tasks | Read |
| `GetVisibilityTasks` | Retrieves pending visibility update tasks | Read |
| `GetReplicationTasks` | Retrieves cross-cluster replication tasks | Read |
| `GetArchivalTasks` | Retrieves archival tasks | Read |
| `GetOutboundTasks` | Retrieves outbound tasks, including Nexus tasks | Read |
| `RangeComplete*Tasks` | Batch deletion of completed internal tasks | Delete |
| `UpdateShard` | Persists Shard metadata and processing progress | Write |
| `GetOrCreateShard` | Retrieves or initializes Shard metadata | Read/Write |
| `GetWorkflowExecution` | Retrieves Workflow Mutable State | Read |
| `UpdateWorkflowExecution` | Updates Workflow Mutable State | Write |
| `ReadHistoryBranch` | Reads Workflow Event History | Read |

Source code:

- [persistence_metric_clients.go](https://github.com/temporalio/temporal/blob/v1.32.1/common/persistence/persistence_metric_clients.go#L391)

## 3. Why System Requests Exist in an Idle Cluster

History Service performs background operations independently of incoming
business requests.

These operations include:

- Internal task queue polling.
- Scheduled task lookahead.
- Shard metadata persistence.
- Queue checkpoint persistence.
- Completed task cleanup.
- Shard ownership management.

### 3.1 Scheduled Queue Lookahead

A representative example is `scheduledQueue.lookAheadTask()`.

Source code:

- [queue_scheduled.go](https://github.com/temporalio/temporal/blob/v1.32.1/service/history/queues/queue_scheduled.go#L215)

This function queries persistence to identify upcoming scheduled tasks,
using a batch size of 1.

Even if no task is found, subsequent polling can generate additional
persistence requests.

Therefore, an idle Temporal cluster may still generate significant
persistence read traffic.

### 3.2 Expected Operations in an Idle Cluster

| Operation | Potential Source |
|---|---|
| `GetTimerTasks` | Periodic lookahead and timer queue polling |
| `GetTransferTasks` | Transfer queue polling |
| `GetVisibilityTasks` | Visibility queue polling |
| `UpdateShard` | Shard metadata and queue checkpoint persistence |
| `RangeComplete*Tasks` | Queue cleanup and processing progress advancement |

The volume of these operations may be influenced by:

- Number of History Shards.
- Number of active queue processors.
- Queue polling intervals.
- Checkpoint intervals.
- Queue configuration.
- Workflow activity.
- Persistence failures and retries.

## 4. History Task Processing QPS by Operation

Persistence metrics describe database operations, but they do not
directly explain which internal tasks are being executed.

The existing `task_requests` metric provides additional visibility
into History task processing.

### PromQL

```promql
sum by (operation) (
    rate(task_requests{
        service_name="history"
    }[$__rate_interval])
)
```

### Grafana Configuration

| Setting | Value |
|---|---|
| Title | History - Task Processing QPS by Operation |
| Visualization | Time series |
| Unit | tasks/sec |
| Legend | {{operation}} |
| Stack series | Normal |
| Legend mode | Table |
| Legend values | Mean, Max, Last |

Do not restrict this query to `namespace="system"` because actual
task execution may be attributed to business Namespaces.

### Interpretation

Depending on the task type and instrumentation, the operation label
can distinguish different internal task execution paths, including
active and standby processing.

Comparing task processing QPS with persistence QPS helps distinguish
background polling from actual task execution.

## 5. Additional Monitoring Panels

### 5.1 System Persistence P99 Latency by Operation

```promql
histogram_quantile(
    0.99,
    sum by (le, operation) (
        rate(persistence_latency_bucket{
            service_name="history",
            namespace="system"
        }[$__rate_interval])
    )
)
```

Purpose:

- Identify slow persistence operations.
- Detect Cassandra performance degradation.
- Correlate high request volume with increasing latency.

### 5.2 System Persistence Error QPS by Operation

```promql
sum by (operation) (
    rate(persistence_errors{
        service_name="history",
        namespace="system"
    }[$__rate_interval])
)
```

Purpose:

- Identify failing persistence operations.
- Detect retry-related workload amplification.
- Investigate abnormal system request spikes.

### 5.3 System Persistence Error Ratio by Operation

```promql
sum by (operation) (
    rate(persistence_errors{
        service_name="history",
        namespace="system"
    }[$__rate_interval])
)
/
sum by (operation) (
    rate(persistence_requests{
        service_name="history",
        namespace="system"
    }[$__rate_interval])
)
```

Purpose:

- Identify operations with abnormal failure ratios.
- Distinguish high error counts caused by high traffic from actual
  reliability degradation.

Grafana unit: Percent (0.0-1.0).

### 5.4 History Task Queue P99 Latency

```promql
histogram_quantile(
    0.99,
    sum by (le, operation) (
        rate(task_latency_queue_bucket{
            service_name="history"
        }[$__rate_interval])
    )
)
```

Purpose:

- Detect internal task processing delays.
- Identify potential queue backlogs.
- Correlate persistence performance with task processing delays.

### 5.5 History Task Error QPS

```promql
sum by (operation) (
    rate(task_errors{
        service_name="history"
    }[$__rate_interval])
)
```

Purpose:

- Identify failing internal task types.
- Investigate task execution failures.
- Detect potential retry amplification.

### 5.6 System Persistence Request Ratio

```promql
sum(
    rate(persistence_requests{
        service_name="history",
        namespace="system"
    }[$__rate_interval])
)
/
sum(
    rate(persistence_requests{
        service_name="history"
    }[$__rate_interval])
)
```

Purpose:

- Measure the proportion of persistence traffic attributed to
  internal system operations.
- Establish an operational overhead baseline.
- Observe changes after onboarding business workloads.

### 5.7 System RPC Client QPS by Operation

```promql
sum by (operation) (
    rate(client_requests{
        service_name="history",
        namespace="system"
    }[$__rate_interval])
)
```

Purpose:

- Identify outgoing internal RPC operations.
- Distinguish persistence workload from inter-service communication.

## 6. Metric Semantics

| Metric | Question Answered |
|---|---|
| `persistence_requests` | What persistence operations is History Service performing? |
| `persistence_latency` | How long do persistence operations take? |
| `persistence_errors` | Which persistence operations are failing? |
| `task_requests` | Which internal tasks is History Service processing? |
| `task_latency_queue` | How long are internal tasks waiting for processing? |
| `task_errors` | Which internal task executions are failing? |
| `service_requests` | Which incoming RPC requests is History Service handling? |
| `client_requests` | Which outgoing RPC requests is History Service generating? |

## 7. Troubleshooting Matrix

| Observation | Potential Cause | Further Investigation |
|---|---|---|
| High GetTimerTasks QPS, low Task QPS | Background polling or lookahead | Shard count, polling configuration |
| High GetTransferTasks QPS, low Task QPS | Empty queue polling | Queue polling intervals |
| High UpdateShard QPS | Frequent metadata persistence | Checkpoint configuration, Shard ownership |
| High persistence QPS and high Task QPS | Active Workflow processing | Workflow workload and task distribution |
| High persistence QPS and high Error QPS | Persistence failures or retries | Cassandra health, timeout, throttling |
| High persistence latency and high queue latency | Potential persistence bottleneck | Cassandra latency, CPU, disk, network |
| High task error QPS | Internal task execution failures | Task type, logs, downstream dependencies |
| Sudden increase in system QPS after deployment | Potential Shard redistribution or initialization | Pod restarts, Shard ownership changes |
| High system QPS with stable latency and low error rate | Potentially normal background overhead | Compare with idle cluster baseline |

These observations indicate possible causes rather than definitive
diagnoses. Correlate multiple metrics before drawing conclusions.

## 8. Recommended Dashboard Panels

| Panel | Metric | Group By | Priority |
|---|---|---|---|
| System Persistence QPS by Operation | `persistence_requests` | operation | P0 |
| History Task Processing QPS | `task_requests` | operation | P0 |
| System Persistence P99 Latency | `persistence_latency_bucket` | operation | P1 |
| System Persistence Error QPS | `persistence_errors` | operation | P1 |
| System Persistence Error Ratio | `persistence_errors`, `persistence_requests` | operation | P1 |
| History Task Queue P99 Latency | `task_latency_queue_bucket` | operation | P1 |
| History Task Error QPS | `task_errors` | operation | P1 |
| System Persistence Request Ratio | `persistence_requests` | N/A | P2 |
| System RPC Client QPS | `client_requests` | operation | P2 |

Start with the two P0 panels to identify the actual persistence
operations and distinguish background polling from task execution.

## 9. Follow-up Tasks

### Phase 1: Identify the Workload

- [ ] Verify actual metric names and labels in Prometheus.
- [ ] Add System Persistence QPS by Operation panel.
- [ ] Add History Task Processing QPS panel.
- [ ] Identify the top persistence operations by QPS.
- [ ] Trace the major operations to the corresponding source code.
- [ ] Determine whether the traffic is primarily polling or task execution.

### Phase 2: Establish a Baseline

- [ ] Measure System Persistence QPS in an idle cluster.
- [ ] Measure QPS per History Shard.
- [ ] Analyze the relationship between QPS and History Shard count.
- [ ] Analyze the relationship between QPS and queue polling intervals.
- [ ] Analyze the relationship between QPS and business workload.
- [ ] Measure the corresponding Cassandra read/write workload.
- [ ] Establish normal operating ranges.

### Phase 3: Improve Observability

- [ ] Add persistence latency panels.
- [ ] Add persistence error panels.
- [ ] Add task queue latency panels.
- [ ] Add task error panels.
- [ ] Add System Persistence Request Ratio panel.
- [ ] Define alerting thresholds based on the observed baseline.
- [ ] Document troubleshooting procedures.

## 10. Limitations

- The actual operation distribution of the target cluster has not yet
  been verified.
- The listed operations are representative examples.
- Metric names and labels may need adjustment depending on the
  exporter configuration and Prometheus relabeling rules.
- Histogram units should be verified before configuring Grafana units.
- Logical persistence requests do not necessarily correspond one-to-one
  with physical Cassandra requests.
- Task request counts may include execution attempts and retries,
  rather than unique successfully completed tasks.
- The `namespace="system"` label indicates caller attribution, rather
  than the actual Namespace associated with the underlying data.
- High system QPS alone does not indicate a performance problem.

## 11. References

All source code references are pinned to Temporal Server v1.32.1.

- [Temporal Server v1.32.1](https://github.com/temporalio/temporal/tree/v1.32.1)
- [Temporal Service Metrics Reference](https://docs.temporal.io/references/service-metrics)
- [CallerInfo Definition](https://github.com/temporalio/temporal/blob/v1.32.1/common/headers/caller_info.go)
- [Persistence Metric Clients](https://github.com/temporalio/temporal/blob/v1.32.1/common/persistence/persistence_metric_clients.go)
- [History Queue Base](https://github.com/temporalio/temporal/blob/v1.32.1/service/history/queues/queue_base.go)
- [History Scheduled Queue](https://github.com/temporalio/temporal/blob/v1.32.1/service/history/queues/queue_scheduled.go)
- [History Immediate Queue](https://github.com/temporalio/temporal/blob/v1.32.1/service/history/queues/queue_immediate.go)
- [History RPC Metric Client](https://github.com/temporalio/temporal/blob/v1.32.1/client/history/metric_client.go)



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
