---
title: Troubleshoot API server and etcd problems in AKS
description: Troubleshoot AKS API server and etcd latency, timeouts, and throttling using control plane metrics, diagnostics, and audit logs.
ms.date: 12/03/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.service: azure-kubernetes-service
ms.reviewer: kthakar1990, v-weizhu, axelg, josebl, aritraghosh, v-leedennis, v-liuamson, segule, shuyingqin, kaushika
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot API server and etcd problems in Azure Kubernetes Service

## Summary

This article helps you troubleshoot API server and etcd problems in large Azure Kubernetes Service (AKS) deployments. Use it to diagnose high latency, timeouts, and throttling (HTTP 429) errors, and to apply the matching resolution.

Microsoft tests the reliability and performance of the API server at a scale of 5,000 nodes and 200,000 pods. The cluster that contains the API server can automatically scale out and deliver [Kubernetes Service Level Objectives (SLOs)](https://github.com/kubernetes/community/blob/main/sig-scalability/slos/slos.md).

High latency, timeouts, and throttling can result from network connectivity problems, admission webhook failures, etcd capacity pressure, or resource-intensive client requests. Start with resource health and control plane metrics, when available, then follow the matching investigation in this article.

## Prerequisites

Ensure you have the following tools and access for the investigation you plan to perform:

- The [Azure CLI](/cli/azure/install-azure-cli).
- The Kubernetes [kubectl](https://kubernetes.io/docs/reference/kubectl/) tool. To install kubectl by using Azure CLI, run the [az aks install-cli](/cli/azure/aks#az-aks-install-cli) command.
- For detailed metrics-based investigation, [AKS control plane metrics](/azure/aks/control-plane-metrics-monitor) enabled through Azure Monitor managed service for Prometheus. A subset of control plane platform metrics is collected automatically. Managed Prometheus metrics aren't required to use the portal diagnostics described in this article.
- For audit-log queries, the `kube-audit` diagnostic log category enabled and sent to a [Log Analytics workspace](/azure/aks/monitor-aks#aks-control-plane-resource-logs). Check **Diagnostic settings** in the Azure portal to determine whether logs use [resource-specific](/azure/azure-monitor/platform/resource-logs#resource-specific) or [Azure diagnostics](/azure/azure-monitor/platform/resource-logs#azure-diagnostics-mode) mode.
- The Standard tier for production-scale investigations. If you're using the Free tier, the API server and etcd contain limited resources, and clusters don't provide high availability. Consider the [AKS pricing tier guidance](/azure/aks/free-standard-pricing-tiers) when evaluating capacity.
- The [kubectl-aks](https://go.microsoft.com/fwlink/p/?linkid=2259767#install) plugin for running commands directly on AKS nodes without using the Kubernetes control plane.

> [!NOTE]
> The `kube-audit-admin` category excludes `get` and `list` requests and isn't sufficient for investigating LIST traffic. Enable `kube-audit` when you need that coverage. Audit logs can generate substantial ingestion volume and cost. Review collection and retention settings after the investigation.

## Basic health checks

Before troubleshooting API server and etcd problems, perform the following basic health checks:

- Check resource health events

  AKS provides resource health events for critical component downtime. Before you proceed, ensure that [Resource Health](/azure/service-health/resource-health-overview) doesn't report any critical events.  

   :::image type="content" source="media/troubleshoot-apiserver-etcd/resource-health-event.png" alt-text="Screenshot of an AKS resource health event indicating control plane status." lightbox="media/troubleshoot-apiserver-etcd/resource-health-event.png":::

- Diagnose and solve problems

  AKS provides a dedicated troubleshooting category for **Cluster and Control Plane Availability and Performance**.

  :::image type="content" source="media/troubleshoot-apiserver-etcd/cluster-control-plane-availability-performance.png" alt-text="Screenshot of the Cluster and Control Plane Availability and Performance diagnostics category in AKS." lightbox="media/troubleshoot-apiserver-etcd/cluster-control-plane-availability-performance.png":::

## Symptoms

The following table outlines the common symptoms of API server failures.

| Symptom | Description |
|---|---|
| API server pod in `CrashLoopBackOff` status or facing webhook call failures | Verify that you don't have any custom admission webhook (such as the [Kyverno](https://kyverno.io/docs/introduction/) policy engine) that's blocking the calls to the API server. |
| Timeouts from the API server | Requests time out. For example, `kubectl` commands don't complete within their configured timeout. |
| High latencies | High latencies that make the Kubernetes SLOs fail. For example, the `kubectl` command takes more than 30 seconds to list pods. |
| * Elevated HTTP 429 responses from the API server <br> <br> * Following message for **kubectl get** commands: <br> "The server is currently unable to handle the request" | Requests might be throttled. Correlate response codes with API Priority and Fairness (APF) demand, request latency, and diagnostic evidence. See [Cause 4](#cause-4-aks-managed-api-server-guard-was-applied) and [Cause 5](#cause-5-an-offending-client-makes-excessive-list-or-put-calls). |

## Identify the investigation path

After completing the basic health checks, use control plane metrics to narrow the investigation. Compare the affected period with the cluster's normal behavior. When several clusters share an Azure Monitor workspace, filter metrics to the affected cluster.

| What you observe | What to investigate next |
| --- | --- |
| Timeouts without a corresponding increase in API server latency or errors | Check node-to-API-server connectivity under [Cause 1](#cause-1-a-network-rule-blocks-the-traffic-from-agent-nodes-to-the-api-server). Confirm that metrics cover the affected period before ruling out control plane problems. |
| HTTP 500 responses with webhook failure messages | Follow [Cause 2](#cause-2-a-custom-webhook-causes-a-deadlock-in-api-server-pods) to investigate admission webhooks. |
| Growing etcd database size or etcd capacity diagnostics reporting pressure | Follow [Cause 3](#cause-3-an-offending-client-leaks-etcd-objects-and-causes-a-slowdown-of-etcd) to investigate object accumulation and storage usage. |
| Sustained HTTP 429 responses | Check APF demand and concurrency limits. Under [Cause 4](#cause-4-aks-managed-api-server-guard-was-applied), determine whether the AKS managed API server guard is present. Don't assume all throttling comes from the guard. |
| Rising latency together with elevated in-flight requests or APF demand | Investigate request mix and resource-intensive clients under [Cause 5](#cause-5-an-offending-client-makes-excessive-list-or-put-calls). |
| Increased LIST activity or substantially more objects fetched than returned | Use the resource-intensive listing detector and audit-log workflow under [Cause 5](#cause-5-an-offending-client-makes-excessive-list-or-put-calls). |
| An etcd memory alert or high memory usage reported by diagnostics | Follow [Cause 6](#cause-6-high-etcd-memory-usage-per-an-alert) to identify request-related and object-related contributions. |

Metrics identify patterns, not the requesting client or a definitive root cause. Correlate them with diagnostics and logs. A rise in HTTP 5xx responses, for example, might result from an admission webhook failure rather than capacity exhaustion.

For collection prerequisites, supported metrics references, and latency histogram configuration, see [Monitor AKS control plane metrics](/azure/aks/control-plane-metrics-monitor).

> [!NOTE]
> Missing metrics don't indicate healthy values. If collection wasn't enabled during the incident, use the available resource health information, portal diagnostics, and logs. Enabling collection later doesn't provide historical metrics for the earlier period.

## Cause and resolution

### Cause 1: A network rule blocks the traffic from agent nodes to the API server

A network rule can block traffic between the agent nodes and the API server.

To check whether a misconfigured network policy is blocking communication between the API server and agent nodes, run the following [kubectl-aks](https://go.microsoft.com/fwlink/p/?linkid=2259767) commands:

```bash
kubectl aks config import \
    --subscription <mySubscriptionID> \
    --resource-group <myResourceGroup> \
    --cluster-name <myAKSCluster>

kubectl aks check-apiserver-connectivity --node <myNode>
```

The [config import](https://go.microsoft.com/fwlink/p/?linkid=2259867#importing-configuration) command retrieves the Virtual Machine Scale Set information for all the nodes in the cluster. Then, the [check-apiserver-connectivity](https://go.microsoft.com/fwlink/p/?linkid=2259674) command uses this information to verify the network connectivity between the API server and a specified node, specifically for its underlying scale set instance.

> [!NOTE]
> If the output of the `check-apiserver-connectivity` command contains the `Connectivity check: succeeded` message, the network connectivity is unimpeded.

### Solution 1: Fix the network policy to remove the traffic blockage

If the command output indicates that a connection failure occurred, reconfigure the network policy so it doesn't block traffic between the agent nodes and the API server.

### Cause 2: A custom webhook causes a deadlock in API server pods

A custom webhook, such as Kyverno, might cause a deadlock within API server pods.

Check the events that are related to your API server. You might see event messages that resemble the following text:

> Internal error occurred: failed calling webhook "mutate.kyverno.svc-fail": failed to call webhook: Post "https\://kyverno-system-kyverno-system-svc.kyverno-system.svc:443/mutate/fail?timeout=10s": write unix @->/tunnel-uds/proxysocket: write: broken pipe

#### Retrieve API server logs

##### [**Resource-specific**](#tab/resource-specific)

```kusto
AKSControlPlane
| where TimeGenerated between(now(-1h)..now())
| where Category=="kube-apiserver"
| where Message contains "Failed calling webhook, failing closed"
| limit 100
| project TimeGenerated, Level, Message
```

##### [**Azure diagnostics**](#tab/azure-diagnostics)

```kusto
AzureDiagnostics
| where TimeGenerated between(now(-1h)..now())  // When you experienced the problem
| where Category == "kube-apiserver" 
| where log_s  contains "Failed calling webhook, failing closed"
| extend event = parse_json(log_s) 
| limit 100
| project TimeGenerated, event, Category
```
---
In this example, the validating webhook blocks the creation of some API server objects. Because this scenario might occur during bootstrap time, the API server and Konnectivity pods can't be created. Therefore, the webhook can't connect to those pods. This sequence of events causes the deadlock and the error message.

A custom webhook can also fail outside of bootstrap. If a webhook uses `failurePolicy: Fail` and its backend becomes unavailable, the API server rejects every request that matches the webhook rules while the rest of the cluster keeps running. On AKS, the API server reaches the webhook through the Konnectivity tunnel, so an unreachable backend often surfaces as a gateway timeout wrapped in an HTTP 500 error:

> Internal error occurred: failed calling webhook "\<name\>": failed to call webhook: Post "https\://\<host\>/validate?timeout=\<n\>s": proxy error from localhost:9443 while dialing \<host\>, code 504: 504 Gateway Timeout

Because controllers can't create objects, the impact spreads. For example, a Deployment's ReplicaSet reports `ReplicaFailure` with `FailedCreate` events that carry the same webhook error. To confirm, ensure kube-audit diagnostics logs are enabled and sent to a Log Analytics workspace (see [Prerequisites](#prerequisites)), and then query the `AKSAudit` table for the failing operations:

##### [**Resource-specific**](#tab/resource-specific)

```kusto
AKSAudit
| where TimeGenerated between(now(-1h)..now()) // When you experienced the problem
| where ResponseStatus.code == 500
| where ResponseStatus.message has "failed calling webhook"
| extend Resource = tostring(ObjectRef.resource), User = tostring(User.username)
| project TimeGenerated, Verb, Resource, User, Message = tostring(ResponseStatus.message)
```

##### [**Azure diagnostics**](#tab/azure-diagnostics)

```kusto
AzureDiagnostics
| where TimeGenerated between(now(-1h)..now())  // When you experienced the problem
| where Category == "kube-audit"
| extend event = parse_json(log_s)
| where event.responseStatus.code == 500
| where event.responseStatus.message has "failed calling webhook"
| extend Resource = tostring(event.objectRef.resource), User = tostring(event.user.username)
| project TimeGenerated, Verb = tostring(event.verb), Resource, User, Message = tostring(event.responseStatus.message)
```
---

### Solution 2: Delete webhook configurations

To fix this problem, delete the validating and mutating webhook configurations. To delete these webhook configurations in Kyverno, review the [Kyverno troubleshooting article](https://kyverno.io/docs/guides/troubleshooting/).

### Cause 3: An offending client leaks etcd objects and causes a slowdown of etcd

A common situation is that objects are continuously created even though existing unused objects in the etcd database aren't removed. This situation can cause performance problems if etcd handles too many objects (more than 10,000) of any type. A rapid increase of changes on such objects could also cause the etcd database to exceed its size limit (8 GB by default).

To check the etcd database usage, go to **Diagnose and Solve problems** > **Cluster and Control Plane Availability and Performance** in the Azure portal. Run the **Etcd Capacity Issues** and **Etcd Performance Issues** diagnosis tool. The diagnosis tool shows the usage breakdown and the total database size.

:::image type="content" source="media/troubleshoot-apiserver-etcd/etcd-detector.png" alt-text="Screenshot of the Etcd Capacity Issues diagnosis tool in the AKS Azure portal experience." lightbox="media/troubleshoot-apiserver-etcd/etcd-detector.png":::

To get a quick view of the current size of your etcd database in bytes, run the following command:

```bash
kubectl get --raw /metrics | grep -E "etcd_db_total_size_in_bytes|apiserver_storage_size_bytes|apiserver_storage_db_total_size_in_bytes"
```

> [!NOTE]
> If your control plane is unavailable, the kubectl commands don't work. Use **Diagnose and Solve problems** in Azure portal as shown in the section above. 

The metric name in the previous command is different for different Kubernetes versions. For Kubernetes 1.25 and earlier versions, use `etcd_db_total_size_in_bytes`. For Kubernetes 1.26 and 1.27, use `apiserver_storage_db_total_size_in_bytes`. For Kubernetes 1.28 and later, use `apiserver_storage_size_bytes`. The `grep` command above matches all three names, so it returns a value regardless of your cluster version. An etcd database with size greater than two (2) gigabytes is considered a large etcd db.

### Solution 3: Define quotas for object creation, delete objects, or limit object lifetime in etcd

To prevent etcd from reaching capacity and causing cluster downtime, limit the maximum number of resources that you create. You can also slow the number of revisions that are generated for resource instances. To limit the number of objects that you can create, [define object quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/#quota-on-object-count).

If you identify objects that are no longer in use but consume resources, consider deleting them. For example, delete completed jobs to free up space:

```bash
kubectl delete jobs --field-selector status.successful=1
```

For objects that support [automatic cleanup](https://kubernetes.io/docs/concepts/architecture/garbage-collection/), set Time to Live (TTL) values to limit the lifetime of these objects. You can also label your objects so that you can bulk delete all the objects of a specific type by using label selectors. If you establish [owner references](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/) among objects, any dependent objects are automatically deleted after the parent object is deleted.

Also refer to [Solution 6](#solution-6-use-existing-diagnostic-tools-to-identify-and-resolve-the-underlying-cause) for object size reduction techniques.

### Cause 4: AKS managed API server guard was applied

If you see a high rate of HTTP 429 errors, one possible cause is that AKS applies a managed API server guard. AKS applies this guard by using a FlowSchema and PriorityLevelConfiguration named **"aks-managed-apiserver-guard"**. This safeguard triggers when the API server encounters frequent out-of-memory (OOM) events after scaling efforts on the API server fail to stabilize it. This guard acts as a last-resort measure to protect the API server by throttling non-system client requests to the API server and preventing it from becoming completely unresponsive. For more information, see [Control plane safeguards](/azure/aks/concepts-scale#control-plane-safeguards).

- Check the cluster for the presence of **"aks-managed-apiserver-guard"** FlowSchema and PriorityLevelConfiguration. 

> [!NOTE]
> Kubectl commands might take longer than expected or time out when the API server is overloaded. Retry if it fails.

```bash
kubectl get flowschemas
kubectl get prioritylevelconfigurations
```
<br>

:::image type="content" source="media/troubleshoot-apiserver-etcd/flow-schema.png" alt-text="Screenshot of the aks-managed-apiserver-guard FlowSchema configuration in an AKS cluster." lightbox="media/troubleshoot-apiserver-etcd/flow-schema.png":::

<br>

:::image type="content" source="media/troubleshoot-apiserver-etcd/priority-level-configuration.png" alt-text="Screenshot of the aks-managed-apiserver-guard PriorityLevelConfiguration in an AKS cluster." lightbox="media/troubleshoot-apiserver-etcd/priority-level-configuration.png":::

<br>

- Check Kubernetes events. 

```bash
kubectl get events -n kube-system aks-managed-apiserver-throttling-enabled
```
HTTP 429 responses don't, by themselves, establish that the managed guard is active. Correlate the guard's presence and events with APF demand, concurrency limits, request latency, and throttling during the affected period.

Use audit logs to identify clients receiving throttled responses. Choose the query for your destination mode and replace `<aks-resource-id>` with the full Azure resource ID of the affected cluster. Adjust the time range to the affected period.

##### [**Resource-specific**](#tab/resource-specific)

```kusto
AKSAudit
| where TimeGenerated > ago(1h)
| where _ResourceId =~ "<aks-resource-id>"
| where Stage == "ResponseComplete"
| extend Code = toint(ResponseStatus.code),
         Caller = tostring(User.username)
| summarize
    CompletedRequests = count(),
    ThrottledRequests = countif(Code == 429)
  by Caller, UserAgent, Verb
| top 20 by ThrottledRequests desc
```

##### [**Azure diagnostics**](#tab/azure-diagnostics)

```kusto
AzureDiagnostics
| where TimeGenerated > ago(1h)
| where _ResourceId =~ "<aks-resource-id>"
| where Category == "kube-audit"
| extend event = parse_json(log_s)
| where tostring(event.stage) == "ResponseComplete"
| extend Code = toint(event.responseStatus.code),
         Caller = tostring(event.user.username),
         UserAgent = tostring(event.userAgent),
         Verb = tostring(event.verb)
| summarize
    CompletedRequests = count(),
    ThrottledRequests = countif(Code == 429)
  by Caller, UserAgent, Verb
| top 20 by ThrottledRequests desc
```

---

Sort by `CompletedRequests` to inspect overall completed-request volume. A client receiving many HTTP 429 responses isn't necessarily the client creating the most load. Correlate these results with request patterns and the investigation under [Cause 5](#cause-5-an-offending-client-makes-excessive-list-or-put-calls).

### Solution 4: Identify unoptimized clients and mitigate 

#### Step 1: Identify unoptimized clients

- To identify problematic clients and refine their LIST call patterns, see [Cause 5](#cause-5-an-offending-client-makes-excessive-list-or-put-calls). Investigate clients that generate high-frequency or high-latency requests, and correlate their activity with the affected period before attributing overload. For more guidance on client optimization, refer to the [best practices](/azure/aks/best-practices-performance-scale-large#kubernetes-client-best-practices).

#### Step 2: Mitigation

- Scale down the cluster to reduce the load on the API server. 
- If you identify a recently added controller, CRD, or DaemonSet as the primary driver of API server overload, remove the associated object from the cluster.
- Use [control plane metrics](/azure/aks/control-plane-metrics-monitor) to track throttling, request latency, in-flight requests, and APF demand while applying mitigations. Don't use reduced throttling alone as evidence of recovery; verify that requests complete successfully and latency improves.
- When you complete the preceding steps, delete aks-managed-apiserver-guard.
```bash
kubectl delete flowschema aks-managed-apiserver-guard
kubectl delete prioritylevelconfiguration aks-managed-apiserver-guard
```
> [!WARNING]
> Avoid scaling the cluster back to the originally intended scale point until you optimize client call patterns. Refer to the [best practices](/azure/aks/best-practices-performance-scale-large#kubernetes-client-best-practices). Premature scaling might cause the API server to crash again.

- You can also [modify the aks-managed-apiserver-guard FlowSchema and PriorityLevelConfiguration](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/#good-practice-apf-settings) by applying the label **aks-managed-skip-update-operation: true**. This label preserves the modified configurations and prevents AKS from reconciling them back to default values. This setting is relevant if you're applying a custom FlowSchema and PriorityLevelConfiguration tailored to your cluster's requirements as specified in [solution 5b](#solution-5b-throttle-a-client-thats-overwhelming-the-control-plane) and don't want AKS to automatically manage client throttling.

```bash
kubectl label prioritylevelconfiguration aks-managed-apiserver-guard aks-managed-skip-update-operation=true
kubectl label flowschema aks-managed-apiserver-guard aks-managed-skip-update-operation=true
```


### Cause 5: An offending client makes excessive LIST or PUT calls

If etcd isn't overloaded with too many objects as defined in [Cause 3](#cause-3-an-offending-client-leaks-etcd-objects-and-causes-a-slowdown-of-etcd), an offending client might be making too many `LIST` or `PUT` calls to the API server.
If you experience high latency or frequent timeouts, follow these steps to pinpoint the offending client and the types of API calls that fail.

Use request volume by verb and resource, LIST object fan-out, and request latency to narrow the affected operations. Then use the following detector and audit-log procedures to identify clients. High request volume alone doesn't prove that a client is causing overload.

Control plane metrics don't include the requesting client's user agent. Use audit logs for client attribution, and use the same cluster scope and investigation time window when correlating metrics with logs. For metrics collection and configuration, see [Monitor AKS control plane metrics](/azure/aks/control-plane-metrics-monitor).

#### <a id="identifytopuseragents"></a> Step 1: Identify top user agents by the number of requests

To identify which clients generate the most requests (and potentially the most API server load), run a query that resembles the following code. These queries list the top 10 user agents by the number of API server audit records. If your workspace contains logs from multiple clusters, filter by `_ResourceId` as shown in [Cause 4](#cause-4-aks-managed-api-server-guard-was-applied).

##### [**Resource-specific**](#tab/resource-specific)

```kusto
AKSAudit
| where TimeGenerated between(now(-1h)..now()) // When you experienced the problem
| summarize count() by UserAgent
| top 10 by count_
| project UserAgent, count_
```

##### [**Azure diagnostics**](#tab/azure-diagnostics)

```kusto
AzureDiagnostics
| where TimeGenerated between(now(-1h)..now())  // When you experienced the problem
| where Category == "kube-audit" 
| extend event = parse_json(log_s) 
| extend UserAgent = tostring(event.userAgent)
| summarize count() by UserAgent
| top 10 by count_ 
| project UserAgent, count_
```
---

> [!NOTE]
> If your query returns no results, you might have selected the wrong table to query diagnostics logs. In resource-specific mode, data is written to individual tables, depending on the category of the resource. Diagnostics logs are written to the `AKSAudit` table. In Azure diagnostics mode, all data is written to the `AzureDiagnostics` table. For more information, see [Azure resource logs](/azure/azure-monitor/platform/resource-logs).

Although it's helpful to know which clients generate the highest request volume, high request volume alone might not be a cause for concern. The response latency that clients experience can provide more insight into the load associated with their requests.

> [!NOTE]
> Audit record counts aren't necessarily counts of distinct requests because a request can generate records at multiple audit stages. Long-running watches can stream many objects without generating a corresponding volume of audit records. The listing detector in the next section identifies resource-intensive LIST activity; it doesn't measure all WATCH traffic. Top rows might include health-check agents such as `Envoy/HC` or `kube-probe`, which can be normal.

#### Step 2: Identify and analyze latency for a user agent
**Using Diagnose and Solve on Azure portal** 

AKS now provides a built-in analyzer, the API Server Resource Intensive Listing Detector, to help you identify agents that make resource-intensive LIST calls. These calls are a leading cause of API server and etcd performance issues.

To access the detector, follow these steps:

1. Open your AKS cluster in the Azure portal.
1. Go to **Diagnose and solve problems**.
1. Select **Cluster and Control Plane Availability and Performance**.
1. Select **API server resource intensive listing detector**.

The detector analyzes recent API server activity and highlights agents or workloads that generate large or frequent LIST calls. It provides a summary of potential effects, such as request timeouts, increased numbers of "408" and "503" errors, node instability, health probe failures, and OOM-Kills in API server or etcd.

 :::image type="content" source="media/troubleshoot-apiserver-etcd/resource-intensive-listing-analyzer-1.png" alt-text="Screenshot of the API server resource-intensive listing detector summary in AKS diagnostics." lightbox="media/troubleshoot-apiserver-etcd/resource-intensive-listing-analyzer-1.png":::

:::image type="content" source="media/troubleshoot-apiserver-etcd/resource-intensive-listing-analyzer-2.png" alt-text="Screenshot of the detailed view for API server resource-intensive listing analysis in AKS." lightbox="media/troubleshoot-apiserver-etcd/resource-intensive-listing-analyzer-2.png":::

**How to interpret the detector output**

- **Summary:**  
  Indicates if resource-intensive LIST calls were detected and describes possible impacts on your cluster.
- **Analysis window:**  
  Shows the 30-minute window analyzed, with peak memory and CPU usage.
- **Read types:**  
  Explains whether LIST calls were served from the API server cache (preferred) or required fetching from etcd (most impactful).
- **Charts and tables:**  
  Identify which agents, namespaces, or workloads are generating the most resource-intensive LIST calls.

> [!NOTE]
> * The API server resource intensive listing detector is available to users who have access to the AKS resource in the Azure portal. It doesn't require audit-log collection in a Log Analytics workspace.
> * Only successful LIST calls are counted. Failed or throttled calls are excluded. Use audit logs to investigate those requests.
> * After you identify the offending agents and apply the recommendations, you can use [the API Priority and Fairness feature](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/) to throttle or isolate problematic clients. Alternatively, refer to [Cause 3](#cause-3-an-offending-client-leaks-etcd-objects-and-causes-a-slowdown-of-etcd).

**Using Logs**

To identify the average latency of API server requests per user agent, as plotted on a time chart, run the following query.

##### [**Resource-specific**](#tab/resource-specific)

```kusto
AKSAudit
| where TimeGenerated between(now(-1h)..now()) // When you experienced the problem
| extend start_time = RequestReceivedTime
| extend end_time = StageReceivedTime
| extend latency = datetime_diff('millisecond', end_time, start_time)
| summarize avg(latency) by UserAgent, bin(start_time, 5m)
| render timechart
```

##### [**Azure diagnostics**](#tab/azure-diagnostics)

```kusto
AzureDiagnostics
| where TimeGenerated between(now(-1h)..now())  // When you experienced the problem
| where Category == "kube-audit" 
| extend event = parse_json(log_s) 
| extend UserAgent = tostring(event.userAgent)
| extend start_time = todatetime(event.requestReceivedTimestamp)
| extend end_time = todatetime(event.stageTimestamp)
| extend latency = datetime_diff('millisecond', end_time, start_time)
| summarize avg(latency) by UserAgent, bin(start_time, 5m)
| render timechart 
```
---

These queries follow the queries in the ["Identify top user agents by the number of requests"](#identifytopuseragents) section. Use them to identify patterns that need further investigation.

> [!NOTE]
> The latency calculated here is elapsed time to the recorded audit stage. For completed-request latency, filter to `Stage == "ResponseComplete"` in `AKSAudit`, or `tostring(event.stage) == "ResponseComplete"` after parsing `log_s` in `AzureDiagnostics`. Consider long-running WATCH requests separately.

#### Step 3: Identify unoptimized API calls for a given user agent

Run the following query to tabulate the 99th percentile (P99) latency of API calls across different resource types for a given client.

##### [**Resource-specific**](#tab/resource-specific)

```kusto
AKSAudit
| where TimeGenerated between(now(-1h)..now()) // When you experienced the problem
| extend HttpMethod = Verb
| extend Resource = tostring(ObjectRef.resource)
| where UserAgent == "DUMMYUSERAGENT" // Filter by name of the useragent you are interested in
| where Resource != ""
| extend start_time = RequestReceivedTime
| extend end_time = StageReceivedTime
| extend latency = datetime_diff('millisecond', end_time, start_time)
| summarize p99latency=percentile(latency, 99) by HttpMethod, Resource
| render table
```

##### [**Azure diagnostics**](#tab/azure-diagnostics)

```kusto
AzureDiagnostics
| where TimeGenerated between(now(-1h)..now())  // When you experienced the problem
| where Category == "kube-audit" 
| extend event = parse_json(log_s) 
| extend HttpMethod = tostring(event.verb) 
| extend Resource = tostring(event.objectRef.resource) 
| extend UserAgent = tostring(event.userAgent)
| where UserAgent == "DUMMYUSERAGENT"  // Filter by name of the useragent you are interested in
| where Resource != ""
| extend start_time = todatetime(event.requestReceivedTimestamp)
| extend end_time = todatetime(event.stageTimestamp)
| extend latency = datetime_diff('millisecond', end_time, start_time)
| summarize p99latency=percentile(latency, 99) by HttpMethod, Resource 
| render table  
```
---

Replace `DUMMYUSERAGENT` with the user-agent string you want to investigate. The queries above rely on `ObjectRef.resource`. If that field isn't populated for the requests you're investigating, inspect `RequestUri` in `AKSAudit` or `event.requestURI` in parsed Azure diagnostics events instead of filtering out those records. The audit-stage and WATCH considerations in Step 2 also apply to these latency results.

The results can help identify API calls with high latency. In some cases, a client makes too many LIST calls on a large set of objects or on objects that are too large. API server and etcd scalability limits are multidimensional. For more information, see [Kubernetes scalability thresholds](https://github.com/kubernetes/community/blob/main/sig-scalability/configs-and-limits/thresholds.md).

### Solution 5a: Tune your API call pattern

To reduce the pressure on the control plane, consider tuning your client's API server call pattern. Refer to [best practices](/azure/aks/best-practices-performance-scale-large#kubernetes-client-best-practices).

### Solution 5b: Throttle a client that's overwhelming the control plane

If you can't tune the client, use the [Priority and Fairness](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/) feature in Kubernetes to throttle the client. This feature can help preserve the health of the control plane and prevent other applications from failing.

The following procedure assigns an offending client's LIST Pods requests to a low-share priority level. Concurrency shares are relative weights, not a fixed limit of five concurrent calls.

1. Create a [FlowSchema](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/#flowschema) that matches the API call pattern of the offending client:

    ```yaml
    apiVersion: flowcontrol.apiserver.k8s.io/v1
    kind: FlowSchema
    metadata:
      name: restrict-bad-client
    spec:
      priorityLevelConfiguration:
        name: very-low-priority
      distinguisherMethod:
        type: ByUser
      rules:
      - resourceRules:
        - apiGroups: [""]
          namespaces: ["default"]
          resources: ["pods"]
          verbs: ["list"]
        subjects:
        - kind: ServiceAccount
          serviceAccount:
            name: bad-client-account
            namespace: default 
    ```

1. Create a lower priority configuration to throttle bad API calls of the client:

    ```yaml
    apiVersion: flowcontrol.apiserver.k8s.io/v1
    kind: PriorityLevelConfiguration
    metadata:
      name: very-low-priority
    spec:
      limited:
        nominalConcurrencyShares: 5
        limitResponse:
          type: Reject
      type: Limited
    ```

1. Observe the throttled call in the API server metrics:

    ```bash
    kubectl get --raw /metrics | grep "restrict-bad-client"
    ```

### Cause 6: High etcd memory usage (per an alert)

You might receive an alert that states that etcd memory usage exceeds 20 GiB. This alert indicates that your cluster is experiencing an intensive API server load. The load can cascade and overwhelm etcd memory capacity. If the excessive load isn't resolved promptly, it can cause performance degradation or outages.

To check the current etcd memory usage and understand the specific factors that contribute to the high memory consumption, go to **Diagnose and Solve Problems** in the Azure portal. Run the **Etcd Performance Analyzer** by searching for "_etcd performance_" in the Search box. The analyzer shows you the memory usage breakdown and helps identify whether the cause of the problem is high request rates, large object counts, or large object sizes.

:::image type="content" source="media/troubleshoot-apiserver-etcd/etcd-performance-analyzer.png" alt-text="Screenshot of the Etcd Performance Analyzer showing memory usage breakdown and top contributors in AKS." lightbox="media/troubleshoot-apiserver-etcd/etcd-performance-analyzer.png":::

The root cause of high etcd memory usage is typically intensive API server load. This problem overlaps the other causes that this article discusses. To identify the specific problem that's affecting your cluster, use the following solution.

### Solution 6: Use existing diagnostic tools to identify and resolve the underlying cause

**Determine the primary contributing factor**

The etcd memory alert can trigger due to any combination of factors. Identify which factor is most problematic in your situation. 

- **If excessive LIST or PUT calls are identified**: Follow the [Cause 5](#cause-5-an-offending-client-makes-excessive-list-or-put-calls) solution to tune API call patterns or throttle problematic clients.
- **If too many objects are stored in etcd**: Follow the [Cause 3](#cause-3-an-offending-client-leaks-etcd-objects-and-causes-a-slowdown-of-etcd) solution to clean up objects and implement retention policies.
- **If large objects consume excessive memory**: Focus on the following object size reduction techniques.

    - To reduce pod specification sizes, move environment variables from pod specifications to ConfigMaps.
    - Split large secrets or ConfigMaps into smaller, more manageable pieces.
    - Review and optimize resource specifications in your applications.
    - Reduce revision counts.

    ```bash
    # Example: Clean up completed jobs that may have large specifications
    kubectl delete jobs --field-selector status.successful=1
    
    # Example: Clean up failed pods that may be consuming memory
    kubectl delete pods --field-selector status.phase=Failed
    ```

> [!TIP]
> The etcd memory alert often indicates a combination of factors. Start with the **API server resource intensive listing detector** to investigate expensive LIST activity. Then, use the **Etcd Performance Analyzer** and **Etcd Capacity Analyzer** to understand object-related contributions to memory usage.

> [!IMPORTANT]
> Severe etcd memory pressure can cause the API server to become unresponsive. This condition might prevent you from performing the diagnostic steps that are provided in this article. In this situation, contact Azure support immediately to request assistance to clean up problematic objects or throttle excessive requests.

## Verify recovery

After applying a mitigation, compare the affected cluster with its pre-incident baseline over a representative workload period.

1. Verify that previously affected operations, such as listing resources or creating workloads, complete successfully.
1. Confirm that request latency improves and HTTP 429 and 5xx responses no longer remain elevated.
1. Check that in-flight requests and APF demand return toward baseline. Inspect individual API server series if aggregate metrics hide remaining contention.
1. For LIST-related incidents, rerun the listing detector and audit-log investigation to confirm that the identified client's request pattern changed.
1. For etcd-related incidents, review capacity and performance diagnostics to confirm that the object or memory pressure is improving.
1. Configure alerts for sustained deviations and review temporary audit-log collection settings.

A reduction in request volume or throttling alone doesn't prove recovery. Confirm that expected workload operations continue to succeed and that telemetry is still being collected.

[!INCLUDE [Third-party contact disclaimer](../../../includes/third-party-contact-disclaimer.md)]

[!INCLUDE [Third-party disclaimer](../../../includes/third-party-disclaimer.md)]

 
