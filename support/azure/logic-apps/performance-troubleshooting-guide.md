---
title: Troubleshoot Azure Logic Apps Standard Performance
description: Troubleshoot and tune Azure Logic Apps Standard performance. Learn how to find bottlenecks, collect data, and apply fixes to speed up workflows.
ms.service: azure-logic-apps
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: azla, xuehongg, shakrish, shrahman
ms.custom: sap:Performance and Monitoring
ms.date: 12/07/2026
ai-usage: ai-assisted
# Customer intent: As a developer, I want to troubleshoot and tune Standard logic apps performance.
---
# Troubleshoot and optimize Azure Logic Apps Standard performance

## Summary

This article helps you troubleshoot and optimize Azure Logic Apps Standard performance. Learn how to identify bottlenecks, collect the right data, and apply best practices to run workflows faster and more reliably.

> [!NOTE]
> Every setting in this guide is a public, documented setting for Azure Logic Apps Standard, Azure Functions, or Azure App Service. Before you change anything in production, load-test the change in a non-production app. Host settings apply to **every workflow** in the logic app.

## How Azure Logic Apps Standard performance works

The following table summarizes key concepts and their impact on performance.

| Concept | What it means for performance |
|---|---|
| **Jobs** | Each trigger firing and each action is split into jobs, which are queued in Azure Queue Storage. Run states, inputs, and outputs are kept in **Table** > **Blob Storage** (**Stateful** workflows only). |
| **Job dispatchers** | Each instance (worker virtual machines (VMs)) run a pool of dispatcher workers. The default is **192 per vCPU** (`Jobs.BackgroundJobs.NumWorkersPerProcessorCount`). The dispatchers pick jobs from the queue. When there isn't enough compute, jobs wait in the queue, and **Workflow Job Execution Delay** goes up. |
| **Shared resources** | All workflows in one logic app share the same CPU, memory, storage account and network. All logic apps on the same plan share the same VMs. One "noisy" workflow can slow down every other workflow. |
| **Scaling** | For Workflow Service (WS) plans, the platform adds or removes instances automatically, up to **Maximum burst**. It uses target-based scaling by default, driven by the job queue length, latency, and CPU. For the App Service Environment version 3 plan, there's no dynamic scaling. You must configure autoscale rules yourself. |
| **Stateful** versus **Stateless** | **Stateful** workflows persist every step to storage. They're durable but use storage. **Stateless** workflows keep everything in memory. They're faster, but limited in duration and payload size, and aren't recovered after a restart. |

Plan sizes (per instance) are as follows:

- Workflow Service plan 1 (WS1) has 1 virtual CPU (vCPU) and 3.5 GB.
- WS2 has 2 vCPU and 7 GB.
- WS3 has 4 vCPU and 14 GB.

## Symptoms and likely causes

The following table lists common symptoms, their most likely causes, and links to relevant sections for troubleshooting.

| What you observe | Most likely causes| Go to |
|---|---|---|
| High **Workflow Job Execution Delay** and CPU is greater than 80 percent. | Compute saturation, plan is too small, or scale-out isn't keeping up. | See [CPU saturation or an undersized plan](#cpu-saturation-or-an-undersized-plan) and [Troubleshoot Azure Logic Apps scale-out and scale-in problems](#troubleshoot-azure-logic-apps-scale-out-and-scale-in-problems). |
| Memory near 90–100 percent, app restarts every few minutes, portal shows 503 or 408, run history won't load. | Memory pressure from large payloads, accumulating variables, or stuck runs causing an OutOfMemory crash-restart loop. | See  [Memory pressure and OutOfMemory host restart loops](#memory-pressure-outofmemory-host-restart-loops-and-runs-in-a-stuck-state), and [Large payloads](#large-payloads). |
| A run is running for hours or days, and one action restarts over and over and never completes. | A crash loop on that action (re-dispatched after each crash), or a webhook or wait that never gets a callback. | See [Troubleshoot memory pressure and OutOfMemory host restart loops](#memory-pressure-outofmemory-host-restart-loops-and-runs-in-a-stuck-state) |
| Backlog grows but the instance count stays low or drops while busy. | Scaling configuration, network-restricted storage without runtime scale monitoring, or scale-out limits. | See [Troubleshoot Azure Logic Apps scale-out and scale-in problems](#troubleshoot-azure-logic-apps-scale-out-and-scale-in-problems). |
| Throughput plateaus while CPU is moderate and storage shows throttling (503 or timeouts). | Storage account throttling. | See [Storage account bottleneck](#storage-account-bottleneck). |
| `Do Until` takes much longer than its iterations with gaps of minutes between iterations. | Accumulator variable growing inside the loop, causing memory pressure and restarts. | See [Loops, variables, and inline code](#loops-variables-and-inline-code). |
| Inline JavaScript actions take seconds under load. | Inline code is serialized per instance and becomes a bottleneck. | See [Loops, variables, and inline code](#loops-variables-and-inline-code). |
| Service Bus or Event Hubs trigger can't keep up, or messages are dead-lettered. | Concurrency or batch settings restarts abandoning peek-locked messages. | See [Optimize trigger throughput for Service Bus, Event Hubs, SplitOn, and concurrency](#optimize-trigger-throughput-for-service-bus-event-hubs-spliton-and-concurrency). |
| Runs fail with **413 "request body is too large"** error when trigger concurrency or SplitOn is on. | Trigger content too large to inline in the dispatch queue message. | See [Optimize trigger throughput for Service Bus, Event Hubs, SplitOn, and concurrency](#optimize-trigger-throughput-for-service-bus-event-hubs-spliton-and-concurrency). |
| Stateless runs "stuck", or failed steps not retried and caller gets 499 or 504. | Stateless run ends when the caller disconnects, and caller timeout is shorter than the workflow. | See [Stateless versus Stateful, timeouts, and callers giving up](#stateless-versus-stateful-timeouts-and-callers-giving-up) |
| One specific action is slow and everything else is fine. | Downstream system, connector latency, or throttling (429). | See [Troubleshoot slow downstream systems and connectors](#troubleshoot-slow-downstream-systems-and-connectors). |
| Short outages right after deployments or setting changes. | Host restarts from file or app-setting changes or frequent deployments. | See [Memory pressure, OutOfMemory, host restart loops, and runs in a "stuck" state](#memory-pressure-outofmemory-host-restart-loops-and-runs-in-a-stuck-state). |

## Collect the right data

Do this **before** changing settings, so you have a baseline to compare against.

### Step 1: Get workflow metrics (Azure portal > Logic app > Monitoring > Metrics)

Use the **App Service standard metrics** namespace and search for `Workflow`.

The following table explains the key workflow metrics and how to interpret them.

| Metric | How to read it |
|---|---|
| **Workflow Job Execution Delay** | The time between when a job was scheduled and when it actually ran. This is the most important saturation signal. Sustained seconds or more means jobs are waiting for compute or storage. |
| **Workflow Job Execution Duration** | The time a job took to execute. If this is high but delay is low, the action itself (or the downstream system) is slow. |
| **Workflow Runs Started**, **Workflow Runs Completed**, **Workflow Runs Dispatched Count** | Compare **Started** versus **Completed** to detect a growing backlog or long-running runs. |
| **Workflow Action Completed Count**, **Workflow Actions Failure Rate** | Load and error trends. |
| **Workflow Triggers Completed Count**, **Workflow Triggers Failure Rate** | Trigger health. |

Also check these **App Service plan** metrics: **CPU Percentage**, **Memory Percentage**, and the instance count. Split by **Instance** to find a single hot instance.

### Step 2: Get Application Insights (strongly recommended)

1. Connect Application Insights to the logic app.
1. Enable **enhanced telemetry** in `host.json`. Run the following commands.

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Workflows",
    "version": "[1.*, 2.0.0)"
  },
  "extensions": {
    "workflow": {
      "settings": {
        "Runtime.ApplicationInsightTelemetryVersion": "v2"
      }
    }
  }
}
```

#### Useful queries (Logs blade of Application Insights)

Use the following queries to analyze workflow performance.

Slowest actions per workflow:

```kusto
requests
| where timestamp > ago(24h)
| where customDimensions.Category == "Workflow.Operations.Actions"
| summarize Executions = count(),
            P50_ms = percentile(duration, 50),
            P95_ms = percentile(duration, 95),
            Failures = countif(success == false)
          by Workflow = operation_Name, Action = name
| order by P95_ms desc
| take 25
```

Load trend per workflow (finds the workflow that caused a surge):

```kusto
requests
| where timestamp > ago(2d)
| where customDimensions.Category == "Workflow.Operations.Triggers"
| summarize Triggers = count() by Workflow = operation_Name, bin(timestamp, 15m)
| render timechart
```

Host restarts and memory or thread-pool warnings occur. Depending on your `host.json` logging levels, some of these messages might not be collected.

```kusto
union traces, exceptions
| where timestamp > ago(2d)
| where message has_any ("Host started", "Stopping JobHost", "OutOfMemoryException", "thread pool", "starvation")
     or type has "OutOfMemoryException"
| summarize Count = count() by bin(timestamp, 1h), Signal = case(
        message has "Host started", "HostStarted",
        message has "Stopping JobHost", "HostStopping",
        message has "OutOfMemory" or type has "OutOfMemory", "OutOfMemory",
        "ThreadPool/Starvation")
| render timechart
```

How to read the results:

- Frequent **Host started** errors together with **OutOfMemory** errors means you're in a crash-restart loop. See [Memory pressure, OutOfMemory, host restart loops, and runs in a "stuck" state](#memory-pressure-outofmemory-host-restart-loops-and-runs-in-a-stuck-state).
- **Many host starts without OutOfMemory** usually means configuration changes or deployments. See [Memory pressure, OutOfMemory, host restart loops, and runs in a "stuck" state](#memory-pressure-outofmemory-host-restart-loops-and-runs-in-a-stuck-state).

### Step 3: Diagnose and solve problems

In the [Azure portal](https://portal.azure.com), go to **Logic app > Diagnose and solve problems**. Run the Azure Logic Apps and **Availability and Performance** checks. Look for the following:

- CPU and memory analysis
- App restarts
- Scaling information
- Insights that say the backend is running out of workers or is throttled due to CPU or memory

Treat generic configuration recommendations as hints. Confirm that they match what you see in your metrics.

### Step 4: Run history

For a slow run, open it and sort the actions by duration. Note the following three things:

- Whether one action dominates the run time.
- The size of inputs and outputs (large payloads are a common root cause).
- Whether retries happened. Check the retry history in the action's details.

## Troubleshoot Azure Logic Apps performance bottlenecks by category

The following sections describe common bottlenecks and how to address them.

### CPU saturation or an undersized plan

Signals for this include the following:

- CPU above 80 percent sustained.
- **Job Execution Delay** rising.
- Diagnostics report the backend "throttled due to CPU" or "ran out of workers" errors.

### Troubleshooting

Use the following steps to troubleshoot CPU saturation or an undersized plan:

1. **Find what changed.** Use the load-trend query in [Step 2: Get Application Insights (strongly recommended)](#step-2-get-application-insights-strongly-recommended) to compare a normal day with the bad period, per workflow. A surge in one workflow is the usual cause. For example, a schedule that fires many runs at 00:00, or a backfill. Fix that surge first. Stagger schedules or throttle the upstream producer.
1. **Scale up** to a larger SKU (WS1, WS2, or WS3) for CPU- or memory-heavy workloads such as XML, Liquid, or XSLT transforms, flat-file encoding, inline code, or large JSON manipulation. WS1 (1 vCPU) is generally only suitable for light workloads.
1. **Scale out.** Increase **Maximum burst** on the plan, and increase **Always ready instances** on the logic app. See [Troubleshoot Azure Logic Apps scale-out and scale-in problems](#troubleshoot-azure-logic-apps-scale-out-and-scale-in-problems).
1. **Split the workload.** Move high-volume or heavy workflows into a separate logic app (optionally on its own plan). Each logic app scales independently, so two apps can scale to twice the instances in the same time. Avoid hosting many busy logic apps on one plan.
1. **Make each job cheaper.** Filter data early, avoid redundant Compose or Select copies of large arrays, and move heavy computation to Azure Functions where it makes sense.
1. **For App Service Environment version 3** - Configure autoscale rules on the App Service plan. A common rule keeps vCPU between 50–70 percent.

## Memory pressure, OutOfMemory, host restart loops, and runs in a "stuck" state

This is the most common severe performance problem seen in support cases. It typically happens in the following sequence:

1. A workflow builds very large objects in memory. Examples include reading a large blob, accumulating pages into an array variable, a Compose, Select, or inline-code action over a 50–200 MB payload, or a large transform.
1. The instance runs out of memory and the host process restarts.
1. Because jobs are durable, the same job is re-dispatched after the restart. It runs out of memory again, and the cycle repeats every few minutes.
1. Every other workflow on the app is affected. This includes delays, 503 errors from the runtime endpoint, and the portal or run history timing out.
1. Runs that wait for callbacks (HTTP Webhook, wait or delay, approvals) with no timeout also hold state, and add to memory pressure over time.

Signals of this problem include:

- Memory percentage near 90–100 percent.
- Frequent "Host started" events.
- `OutOfMemoryException` listed in Application Insights.
- One action that shows "Running" again and again, or runs that stay "Running" for days.
- Scaling up or out alone does not help, because the problem payload follows the job to the new instance.

### Troubleshooting

Use the following steps to troubleshoot memory pressure and stuck runs:

1. **Identify the offending runs.** Look for long-running runs, and for actions whose inputs and outputs are tens of MB or more.
1. **Cancel the stuck or looping runs.** This breaks the crash loop. **Stateful** runs can be cancelled from run history.
1. **Restart the app**, or **Stop** and then **Start** it, after cancelling.
1. If memory headroom is the limit, check **Configuration > General settings > Platform**. Switch from **32-bit to 64-bit** if needed. a 32-bit process can't use the memory available on larger SKUs. Then consider scaling up to WS2 or WS3.
   - Bitness is an app-level setting, and changing it restarts the app.
   - 64-bit only adds headroom. It doesn't fix an unbounded payload.
1. If you need to reduce in-flight work while you fix the design, lower `Jobs.BackgroundJobs.NumWorkersPerProcessorCount` (default 192) in `host.json`. This trades throughput for lower peak memory. Test the value before using it in production.

### Considerations

The following considerations can help prevent memory pressure and stuck runs:

- **Don't materialize huge payloads in memory.**
  - Check blob size before reading it (for example, with **Get blob metadata**). Skip or route very large files differently.
  - Use chunked transfer where the connector supports it.
  - Use content links. Pass references, such as the blob path, between workflows instead of the content.
- **Set the correct `Content-Type`** on blobs (for example `application/json` or `text/plain`). Binary and base64 handling inflates memory use by several times.
- **Don't accumulate unbounded data in variables.** Persist each page or item to **Blob Storage** or **Service Bus** as you go, and process items independently.
- **Add timeouts to waiting actions.** HTTP Webhook, approval, and wait patterns should have an action timeout (for example `PT4H`, set in the action settings), so orphaned runs can't live forever.
- **Fix poison inputs.** For example, validate XML against the schema (**XML Validation**) before **Flat File Encoding**, so bad data fails fast instead of retrying.
- **Isolate high-volume or large-payload workflows** in their own logic app or plan, so they can't take down unrelated workflows.

## Troubleshoot Azure Logic Apps scale-out and scale-in problems

In WS plans, target-based scaling is on by default. It sizes the app from the workflow job queue length and latency, and from instance CPU. Scale-out speed is limited and goes from 1 to 100. Instances can take anywhere from 25–50 minutes.

The following table lists key settings and recommendations for scaling logic apps in WS plans.

| Check | Where | Recommendation |
|---|---|---|
| **Maximum burst** | App Service plan > Scale out | Set it above your expected peak. The scaler can't exceed it. |
| **Always ready instances** | Logic app > Scale out (App Service plan) | Use **at least** `2` for production. This avoids single-instance outages during restarts and speeds up the first scale steps. |
| **Prewarmed instances** | Logic app > Scale settings | Prewarmed instances reduce ramp-up time. For predictable peaks, raise them on a schedule (for example, with an automation task) before the peak. |
| **Scale-out limit** | Logic app > Scale out > **Enforce scale out limit** | Make sure it isn't set to `1` (or too low) by accident. |
| **`TARGET_BASED_SCALING_ENABLED`** app setting | Environment variables | If it's set to `0`, the app uses the older, slower incremental scaling. Remove the setting (or set it to `1`) unless you have a specific reason to keep it. Target-based scaling isn't available on App Service Environment. |
| **Runtime scale monitoring** | Configuration > Runtime settings | Required when the storage account or trigger sources are network-restricted (like with virtual networks or private endpoints). Without it, the platform scaler can't read the queue and won't scale correctly. |
| **Storage access tier** | Storage account | Never move the runtime storage account's data to **Archive** or apply lifecycle policies to it. Scaling metrics are stored there. |
| **Azure Key Vault references in app settings** | Environment variables | If scale-out stops at a fixed count and app settings use Key Vault references, review the content-share validation behavior. Setting `WEBSITE_SKIP_CONTENTSHARE_VALIDATION=1` is a documented option. Make sure the content share settings themselves are correct. |

### Advanced tuning (host.json, `extensions.workflow.settings`)

Change the following values only after load testing:

- `Runtime.TargetScaler.TargetScalingFactor` (default `0.3`, range 0.05–1.0) - Higher means more aggressive scale-out.
- `Runtime.TargetScaler.TargetScalingCPU` (default `70`) - The target CPU percentage used to compute per-instance concurrency.
- `Runtime.TargetScaler.TargetConcurrency` (default: dynamic) - A fixed number of jobs per instance. Use only if dynamic concurrency doesn't suit your workload.

### Considerations

The following considerations apply when tuning the target scaler:

- Per-instance CPU varies naturally. Two identical apps in different regions can run with a slightly different instance count which is expected.
- If CPU is very high on every instance, the instances can respond too slowly to the scaler and scale-out can stall. Reduce per-instance load (see [CPU saturation or an undersized plan](#cpu-saturation-or-an-undersized-plan)) and raise **Always ready** instances as a buffer.

## Storage account bottleneck

**Stateful** workflows make many storage transactions. A single storage account handles up to about 2,000 requests per partition and 20,000 requests per account. Beyond that, you often see throttling and rising job delay with moderate CPU.

### Troubleshooting

Follow these steps to troubleshoot storage account bottlenecks:

1. **Use a dedicated, general-purpose v2 storage account** in the **same region**, used only by this logic app. Don't share it with other apps or heavy data workloads.
1. **Shard the work across multiple workflows.** The engine spreads transactions across partitions, and multiple workflows distribute them better than one very hot workflow.
1. **Use multiple storage accounts** for very high throughput. A rough guideline is about **100,000 action executions per minute per storage account**.
   - Configure `Runtime.ScaleUnitsCount` in `host.json` (up to 32 accounts) and the corresponding connection-string app settings.
   - **Set this up before you create or start using the app.** Changing it later can cause data loss or not reaching the expected scale.
1. **Use stateless workflows** for short, synchronous, small-payload flows that don't need durability. They avoid storage input-output (I/O) entirely.
1. **Check storage metrics** (`Transactions` split by `ResponseType`, and `Success E2E Latency`) for throttling or latency spikes.

#### Large payloads

The following table summarizes the limits and settings for handling large payloads.

| Limit (Azure Logic Apps Standard defaults) | Setting |
|---|---|
| Maximum I/O size per trigger or action - **100 MB** | `Runtime.ContentLink.MaximumContentSizeInBytes` |
| Maximum variable size (**Stateful**) - **100 MB characters** | `Runtime.Backend.VariableOperation.MaximumVariableSize` |
| **Stateless** - Best performance happens at greater than or equal to 64 KB total content | Use **Stateful** for larger payloads |

### Recommendations

The following recommendations help optimize performance when handling large payloads:

- Raising these limits doesn't make large payloads cheaper. Memory use is often several times the payload size, because content is deserialized into JSON.
- Use the **claim-check pattern** when possible - Store the payload in **Blob Storage** and pass the Uniform Resource Identifier (URI) or path between steps and workflows.
- Use **chunking** for HTTP and supported connectors to move large content.
- **Filter early.** Use **Filter array**, select only the needed fields, and query only the rows you need at the source.
- Avoid chains of **Compose** actions that each copy the full payload.

## Loops, variables, and inline code

Use the following guidance when working with loops, variables, and inline code:

### Configure For each loops

Use the following guidance **For each** instance:

- The default degree of parallelism is **20** (configurable per loop - 1–50). The app-wide default is `Runtime.Backend.ForeachDefaultDegreeOfParallelism`.
- More parallelism means more concurrent load on both your app and the downstream system.
- For large arrays in **Stateful** workflows, consider debatching with SplitOn at the trigger, or a parent/child pattern, instead of very large **For each** loops.
- Set the variable or append to the variable inside a parallel instance. **For each** serializes access and can produce unexpected results. Use **Compose** or **Select** outputs when possible.

Follow this guidance until the loop completes:

- The loop re-evaluates its condition over the outputs of all iterations. If you append each page to a growing array inside the loop, memory grows with every iteration and can trigger the crash loop described in [Memory pressure, OutOfMemory, host restart loops, and runs in a "stuck" state](#memory-pressure-outofmemory-host-restart-loops-and-runs-in-a-stuck-state).
  - A typical symptom involves minutes-long gaps between iterations, and the loop hitting its timeout.
  - A downstream session (for example, paginated SOAP or REST APIs) then expires during those gaps.
- Write each page out to storage or a queue as you go, and keep the loop state small (a cursor or page token).
- Always set a sensible count and timeout limit.
- Avoid very short **Delay** actions inside **Until** loops that run for a long time. The loop's own polling interval adds latency on top.

#### Inline code (JavaScript) 

Use the following guidance for inline code in JavaScript:

- Inline code runs in one language worker per instance, so heavy synchronous scripts are processed one after another on each instance. Under high load, action duration can become queue wait.
- Keep inline scripts small and fast, and use built-in expressions or Data Operations where possible.
- Batch items instead of running a script per message.
- Move heavy logic to Azure Functions, or to custom .NET code in a dedicated app.
- Use a supported Node.js version (`WEBSITE_NODE_DEFAULT_VERSION` = `~22` or later).

## Optimize trigger throughput for Service Bus, Event Hubs, SplitOn, and concurrency

The following guidance helps optimize trigger throughput and manage concurrency for Azure Logic Apps.

### Concurrency control

Use the following guidance for concurrency control:

- Trigger concurrency (per trigger - `runtimeConfiguration.concurrency.runs`) limits how many runs start in parallel.
- The app-wide defaults are `Runtime.Trigger.MaximumRunConcurrency` (100) and `Runtime.Trigger.MaximumWaitingRuns` (200).
- When concurrency is on, SplitOn is limited to 100 items per trigger firing.
- Use concurrency to protect downstream systems or memory. It's not a way to increase throughput.

### Service Bus (built-in) trigger

Use the following guidance for Service Bus triggers.

- The batch size (`maxMessageBatchSize` or **maximum message count**) and concurrency together decide how much work is in flight per instance.
- On small plans (WS1), large batches plus high concurrency can exhaust CPU and memory, and messages get abandoned or dead-lettered.
- For heavy per-message processing:
  - Lower the batch size and concurrency, or scale up to WS2 or WS3.
  - Increase **Always ready instances** to 2–3.
  - Make processing **idempotent**. After a host restart, peek-locked messages are redelivered.
  - Build a dead-letter reprocessing path.

If you need more throughput from one queue or topic, do the following:

1. Scale out first and raise **Maximum burst**.
1. Split the work and duplicate the workflow (or the logic app). Have each copy read its own queue, partition, or subscription. This helps scale throughput linearly.
1. Reduce per-message cost. Avoid unnecessary **Parse JSON** usage, and use expressions directly on the trigger body where possible.

### 413 "Request body too large" with concurrency control or SplitOn 

With concurrency or SplitOn, trigger content is placed in a queue message, and Azure Queue messages are limited to 64 KB. Large trigger payloads can exceed this.
To further lower the inlining threshold so large content is stored in blob and only a link is queued, run the following command.

```json
"extensions": {
  "workflow": {
    "settings": {
      "Runtime.ScaleUnit.MaximumCharactersForContentInlining": "16192"
    }
  }
}
```

The default on Azure Logic Apps Standard is `32384`. Restart the app after you change it.

## Stateless versus Stateful, timeouts, and callers giving up 

Use the following guidance for **Stateless** versus **Stateful**, timeouts, and callers giving up:

- **Stateless** workflows run synchronously. They live only as long as the caller waits. If the caller disconnects (or times out), the run ends, and failed steps aren't retried later.
  - Use **Stateful** for anything long-running, retry-dependent, or with large data.
  - Don't leave **Debug** or **Run history mode for Stateless** on in production unless you need it.
- For **Request** and **Response** workflows:
  - Make sure every execution path ends in a **Response** action, including error paths (for example, use **Run after** for failures or timeouts).
  - Make sure the response is sent before the caller's timeout. The Azure Logic Apps Standard default outbound HTTP timeout is three minutes, 45 seconds (`Runtime.Backend.HttpOperation.RequestTimeout`). Callers such as Microsoft Power Apps, Azure API Management, or client SDKs often give up much earlier (for example, at 60 seconds).
  - For long work, respond early with **202 + a status URL** (asynchronous pattern), then continue processing.
- For action timeouts and retries:
  - An explicit action `timeout` that is very short (for example, one second) causes premature failures. Remove it, or set it realistically.
  - The default retry policy is exponential with four retries. Tune it per action where the downstream system needs it.
- Long-running built-in operations time out at `Runtime.FlowRunRetryableActionJobCallback.ActionJobExecutionTimeout` (default 10 minutes, maximum two hours). Operations that run as functions also need `functionTimeout`.

## Troubleshoot slow downstream systems and connectors

If **Workflow Job Execution Delay** is low but a specific action's duration is high, time is being spent in the target system and needs adjustment.

### Troubleshooting

Use these steps to troubleshoot slow downstream systems and connectors:

- Compare the action duration over time (the query in [Step 2: Get Application Insights (strongly recommended)](#step-2-get-application-insights-strongly-recommended)), and check the target service's own metrics and limits. Examples include Dataverse service protection limits, Azure SQL Database Database Transaction Units (DTUs) or virtual cores (vCores), SAP, and Office scripts.
- For handling 429 errors or throttling issues:
  - Reduce concurrency (including the trigger and **For each** instances).
  - Spread the load across multiple connections or identities where the target allows it.
  - Use batch APIs where available.
  - Use `Retry-After` when available.
- Use built-in (service provider) connectors on Azure Logic Apps Standard for items such as Service Bus, Event Hubs, Blob, SQL, and Secure File Transfer Protocol (SFTP). They run in-process, avoid the managed connector hop, and usually give higher throughput.
  - Check feature support first. For example, the built-in Blob connector doesn't support Azure Data Lake Storage Gen2 hierarchical namespace accounts.
- Set realistic timeouts per action, so a hung dependency fails fast instead of holding resources.
- For managed connectors, the default request timeout is two minutes (`Runtime.Backend.ApiConnectionOperation.RequestTimeout`).

## Troubleshoot restarts caused by configuration and deployments

Each app-setting change, `host.json` edit, or workflow file change restarts or reloads the host. Frequent restarts cause short outages, interrupt in-flight work, and can increase memory over time.

### Troubleshooting

Use these steps to troubleshoot restarts caused by configuration and deployments:

- Batch configuration changes and deployments. Avoid programmatically creating or updating workflows at high frequency (for example, one deployment per request).
- Use deployment slots and swaps for production deployments of densely populated apps. This minimizes downtime.
- After many incremental deployments, schedule a planned full restart (**Stop** and **Start**) during a maintenance window.
- If app settings use Key Vault references, rotating a secret changes the environment and restarts the app. Plan rotations accordingly.
- When you delete and recreate workflows with API, wait briefly between calls, then verify the workflow list before sending traffic.

## Networking settings that hurt performance

The following table summarizes common networking issues that can hurt performance and their fixes.

| Issue | Fix |
|---|---|
| Network security group (NSG) on the virtual network-integration subnet blocks traffic between instances. | Allow **TCP 20000–30000** within the integration subnet (worker-to-worker communication). |
| Storage account behind a private endpoint without the correct private Domain Name System (DNS) configuration. | Create private DNS zones for blob, file, queue, and table values, or add conditional forwarders on the custom DNS. |
| Storage network-restricted but **Runtime scale monitoring** is off. | Turn it on (see [Troubleshoot Azure Logic Apps scale-out and scale-in problems](#troubleshoot-azure-logic-apps-scale-out-and-scale-in-problems)). |
| Several logic apps on the same plan, integrated with different VNets, are pointing at the same Azure Files share. | Keep apps that share a content share on the same virtual network configuration. |
| Storage account with shared-key access is disabled while `AzureWebJobsStorage` uses a connection string. | Re-enable the shared key, or switch the runtime storage to a supported managed-identity configuration. |

## Design best-practice checklist

Use the following checklist to ensure your logic app is designed and configured for optimal performance.

### Plan and topology

- [ ] Production apps use at least **WS2**, unless the load test shows WS1 is enough.
- [ ] **Always ready** instances greater than or equal to two for production and **Maximum burst** is above the expected peak.
- [ ] High-volume, large-payload or business-critical workflows are isolated in their own logic app (and plan if needed).
- [ ] The app isn't packed with unrelated busy workflows. Group by domain, and split when one workflow dominates resource use.
- [ ] The platform is set to 64-bit for memory-heavy workloads.

### Storage

- [ ] A dedicated general-purpose v2 (GPv2) storage account in the same region, with no Archive tier or lifecycle rules set on runtime data.
- [ ] Multiple storage accounts (`Runtime.ScaleUnitsCount`) are planned before go-live for very high throughput.

### Workflow design

- [ ] Use **Stateless** for short, small, synchronous flows. Use **Stateful** for durable, long, or large flows.
- [ ] Large payloads use the claim-check pattern, data is filtered early, and there are no repeated full-payload Compose copies.
- [ ] No unbounded accumulation occurs in variables inside loops.
- [ ] Every Wait, webhook, or Until instance has an explicit timeout limit.
- [ ] Every Request-triggered path ends in a Response. Long work uses the async (202) pattern.
- [ ] Concurrency is set deliberately, to protect downstream systems and memory.
- [ ] Inline code is light. Heavy logic is in Azure Functions or custom code.
- [ ] Downstream calls have realistic timeouts and retry policies, and processing is idempotent.
- [ ] Schedules are staggered, not all set at 00:00.

### Operations

- [ ] Application Insights is connected with telemetry `v2`.
- [ ] Alerts are in place (see [Recommended monitoring and alerts](#recommended-monitoring-and-alerts)).
- [ ] Changes are load-tested in non-production, compared against a baseline.
- [ ] Deployments are batched and use slots.

## Settings quick reference

The following entries go in `host.json` > `extensions.workflow.settings`, unless they are marked as an **app setting**. In recent portal versions, many of them can also be viewed and edited in **Configuration** > **Workflow runtime settings**. That page shows the value in effect and the default for each setting.

| Setting | Default | Use it to |
|---|---|---|
| `Jobs.BackgroundJobs.NumWorkersPerProcessorCount` | 192 | Lower it to cap per-instance concurrency (less memory and CPU pressure). Raise it only after testing. |
| `Jobs.BackgroundJobs.StatelessNumWorkersPerProcessorCount` | 192 | The same, for stateless runs. |
| `Jobs.BackgroundJobs.NumPartitionsInJobTriggersQueue` | 1 | Spread job queues for very high-scale apps (test first). |
| `Runtime.ScaleUnitsCount` | 1 | Use multiple storage accounts. *Configure before first use.* |
| `Runtime.Trigger.MaximumRunConcurrency` | 100 | App-wide default trigger concurrency. |
| `Runtime.Trigger.MaximumWaitingRuns` | 200 | The waiting-runs queue when concurrency is on. |
| `Runtime.Backend.ForeachDefaultDegreeOfParallelism` | 20 | The default For each parallelism (1 equals sequential). |
| `Runtime.Backend.MaximumUntilLimitCount` | 5000 | The maximum Until iterations (stateful). |
| `Runtime.Backend.FlowRunTimeout` | 90 days | The maximum run duration. Keep it greater than or equal to `Runtime.FlowRetentionThreshold`. |
| `Runtime.FlowRunRetryableActionJobCallback.ActionJobExecutionTimeout` | 00:10:00 | The timeout for long built-in operations (maximum of 02:00:00). |
| `Runtime.Backend.HttpOperation.RequestTimeout` | 00:03:45 | The HTTP action or trigger timeout. |
| `Runtime.Backend.ApiConnectionOperation.RequestTimeout` | 00:02:00 | The managed connector timeout. |
| `Runtime.ContentLink.MaximumContentSizeInBytes` | 104857600 | The maximum I/O size per operation. |
| `Runtime.Backend.VariableOperation.MaximumVariableSize` | 104857600 characters | The maximum variable size (**Stateful**). |
| `Runtime.ScaleUnit.MaximumCharactersForContentInlining` | 32384 | Lower it (for example 16192) to fix 413 errors with concurrency or SplitOn. |
| `Runtime.TargetScaler.TargetScalingFactor` | 0.3 | Scale-out aggressiveness (0.05–1.0). |
| `Runtime.TargetScaler.TargetScalingCPU` | 70 | The target CPU percentage for dynamic concurrency. |
| `Runtime.ApplicationInsightTelemetryVersion` | — | Set it to `v2` for enhanced telemetry. |
| `TARGET_BASED_SCALING_ENABLED` (*app setting*) | Enabled | Don't set it to `0` unless you intend to use incremental scaling. |
| `WEBSITE_NODE_DEFAULT_VERSION` (*app setting*) | — | Use a supported node version (for example `~22`) for inline JavaScript. |


> [!NOTE]
> Editing `host.json` or app settings restarts the app. Apply changes in a maintenance window, one change at a time, and compare against your baseline.

## Recommended monitoring and alerts

The following table lists recommended monitoring metrics and suggested alert thresholds for your Azure Logic Apps instance.

| Alert | Suggested starting threshold |
|---|---|
| **Workflow Job Execution Delay** (average) | greater than 5–10 seconds for 15 minutes (tune to your baseline) |
| **CPU Percentage** (plan, average per instance) | greater than 80 percent for 15 minutes |
| **Memory Percentage** (plan, average per instance) | greater than 80 percent for 10 minutes |
| **Workflow Runs Failure Rate** | Above your normal baseline |
| Host restarts (Application Insights, count of "Host started") | greater than three per hour |
| Long-running runs | Runs in **Running** status longer than your service license agreement (SLA) (for example, four hours) |
| Instance count | At **Maximum burst** for a sustained period (you might need a higher limit or a split app) |
| Storage throttling | Storage transactions where `ResponseType` is a throttling or timeout error |

---

## References

- [Limits and configuration (scale for high throughput, storage, compute)](/azure/logic-apps/logic-apps-limits-and-config)
- [Edit host and app settings for Standard logic apps](/azure/logic-apps/edit-app-settings-host-settings)
- [View workflow metrics](/azure/logic-apps/view-workflow-metrics)
- [Enhanced Application Insights telemetry for Standard workflows](/azure/logic-apps/enable-enhanced-telemetry-standard-workflows)
- [Secure traffic with virtual networks and private endpoints (ports, DNS)](/azure/logic-apps/secure-single-tenant-workflow-virtual-network-private-endpoint)
- [Handle large messages (chunking)](/azure/logic-apps/logic-apps-handle-large-messages)
- [Handle throttling (429)](/azure/logic-apps/handle-throttling-problems-429-errors)
- [Target-based scaling in Logic Apps Standard (announcement & tuning)](https://techcommunity.microsoft.com/blog/integrationsonazureblog/announcement-%e2%80%93-target-based-scaling-support-in-azure-logic-apps-standard/3998712)
- [Scaling Logic Apps Standard for high-throughput scenarios](https://techcommunity.microsoft.com/blog/integrationsonazureblog/scaling-logic-app-standard-for-high-throughput-scenarios/3866731)
- [Load testing and optimization guidance](https://techcommunity.microsoft.com/blog/fasttrackforazureblog/step-by-step-guidance-on-logic-app-standard-load-testing-and-optimization/4193255)
- [Tune the runtime from the portal (Workflow runtime settings)](https://techcommunity.microsoft.com/blog/integrationsonazureblog/tune-your-logic-apps-standard-runtime-from-the-portal/4573619)
- [App settings reference for Azure Functions (`WEBSITE_SKIP_CONTENTSHARE_VALIDATION`, `TARGET_BASED_SCALING_ENABLED`)](/azure/azure-functions/functions-app-settings)
