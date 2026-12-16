---
title: Troubleshoot and configure Azure Logic Apps built-in Azure Event Hubs connector 
description: Troubleshoot and configure the built-in Event Hubs connector in Azure Logic Apps Standard. Use the checklist and symptom guide to fix issues fast.
ms.service: azure-logic-apps
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: azla, xuehongg, shakrish, shrahman
ms.custom:
 - sap:Connectors/Event Hubs
 - sfi-ropc-nochange
ms.date: 12/14/2026
ai-usage: ai-assisted
# Customer intent: As a developer, I want to troubleshoot the built-in Event Hubs connector and apply best practices.
---

# Troubleshoot and configure the Azure Logic Apps built-in Azure Event Hubs connector

**Applies to** - Azure Logic Apps Standard, built-in Event Hubs connector, the trigger *When events are available in Event Hub*, and the actions *Send Event*, *Send Multiple Events*, and *Replicate events*.

> [!NOTE]
> This guide isn't about the managed (shared) Event Hubs connector. Much of the published content online describes the managed connector. Be sure to check which connector you have before you go further ([Is your connector built-in or managed?](#is-your-connector-built-in-or-managed))

## Configuration checklist

Use the following checklist to ensure your built-in Event Hubs connector is configured correctly before going live.

### Before go-live

- [ ] Each reader has its own consumer group. This requirement includes every logic app, workflow, Azure Functions app, local development run, and tool that reads the event hub.
- [ ] Set the start position deliberately if needed. Without a checkpoint, the trigger reads from the start of the stream, which replays the whole retention window. Use the `initialOffsetOptions` setting.
- [ ] Set `maxEventBatchSize`. The built-in default value is **10**, not the **100** value that Azure Functions uses.
- [ ] Size the partition count for peak load. Azure Logic Apps instances  don't read faster beyond the number of partitions.
- [ ] Processing is idempotent because delivery is scoped to at-least-once.
- [ ] There's a failure path (a scope plus an error store). Failed batches aren't retried, and Event Hubs has no dead-letter queue.
- [ ] Payloads are UTF-8 text or JSON. Binary data is Base64-encoded.
- [ ] Authentication uses managed identity. Use **Data Receiver** for the trigger, **Data Sender** for the actions.
- [ ] Outbound Transmission Control Protocol (TCP) 5671 and 443 to Event Hubs are open. The send actions always need a value of 5671.
- [ ] On the trigger, don't combine **Split on** with **Concurrency control**. Use a **For each** loop instead to process the batch.

When something is wrong, see [Troubleshoot Event Hubs connector issues by symptom](#troubleshoot-event-hubs-connector-issues-by-symptom). Most problems come down to one of the following: 

- Network
- Domain Name System (DNS)
- Permissions
- A shared consumer group
- The default start position
- Batch size

## Is your connector built-in or managed?

Use the following table to compare the built-in and managed Event Hubs connectors.

| Aspect | Built-in (this article) | Managed |
|---|---|---|
| workflow.json trigger | `"type": "ServiceProvider"`, `serviceProviderId: /serviceProviders/eventHub` | `"type": "ApiConnection"` |
| connections.json | `serviceProviderConnections` | `managedApiConnections` |
| Runs in | Your logic app's instances (Azure Functions Event Hubs extension) | Shared connector infrastructure |
| Trigger model | Continuous receiver per partition, no recurrence | Polling with a recurrence interval |
| Reading position | Checkpoint blobs in your storage account | Internal trigger state, which resets when you save the trigger |
| Network source | Your app's outbound IPs or virtual network (VNet) | `AzureConnectors` service tag |

Settings such as **maximum events count**, **partition key range**, **recurrence**, or **state reset on save** apply to the managed connector only.

## How the built-in trigger works

The trigger runs on the Azure Functions Event Hubs extension, so most Azure Functions Event Hubs guidance (like host.json settings, checkpointing, or scaling) applies. The extension version comes with the Azure Logic Apps extension bundle.

Use the following table to understand the behavior of the built-in trigger.

| Topic | Behavior |
|---|---|
| **Batches** | One trigger firing is equivalent to one batch from one partition. The output `body` is an array of events. The default batch size is **10**. |
| **Ordering** | Partitions are processed in parallel. Within a partition, batches are processed in order, one at a time. |
| **Parallelism** | Event Hubs allows one active reader per partition per consumer group, so more instances than partitions add no read parallelism. For stateful workflows, the extra instances still run workflow actions. |
| **Stateful** | A batch counts as handed off once its runs are created. The trigger doesn't wait for the runs to finish, so intake is high. A failed run doesn't rewind the checkpoint, but its trigger outputs keep the events, so you can resubmit the run. |
| **Stateless** | A batch counts as handed off only when the run completes. A slow run blocks its partition. |
| **Checkpoint** | Written after every batch whether the hand-off succeeded or failed. A failed batch is skipped. There's no retry or dead-letter queue. Delivery is at-least-once. Duplicates can appear around restarts, scaling, and rebalancing. |
| **Checkpoint storage** | `AzureWebJobsStorage`, container `azure-webjobs-eventhub`, path `<namespace>.servicebus.windows.net/<eventhub>/<consumergroup>/checkpoint/<partitionId>`, with an `ownership/` folder alongside. The key doesn't include the workflow name. |
| **Concurrency control** | Supported. When the waiting-run limit is reached, the receiver pauses, which adds latency. Once concurrency is on, you can't turn it off. You need to recreate the trigger. |
| **Scaling** | Both the Event Hubs target-based scaler (unprocessed events) and the Azure Logic Apps runtime scaler (job backlog) add instances. |

### Checkpoint key consequences

The following scenarios illustrate the consequences of the checkpoint key:

- Editing, disabling, or recreating the workflow keeps its reading position.
- Changing the namespace, event hub, or consumer group starts over from `initialOffsetOptions`, which defaults to the start of the stream.
- Two workflows or apps that read the same event hub and consumer group with the same storage account split the partitions between them. Each one gets only part of the events.

## Set up connections, permissions, and network for Event Hubs

Use the following steps to configure connections, permissions, and network settings for the Event Hubs connector.

### Step 1: Configure connections.json

Run these commands to configure the connections for the Event Hubs connector.

```jsonc
"serviceProviderConnections": {
  // Managed identity (recommended)
  "eventHub": {
    "displayName": "eh-mi",
    "parameterSetName": "ManagedServiceIdentity",
    "parameterValues": {
      "fullyQualifiedNamespace": "@appsetting('EventHub_Namespace')",   // <ns>.servicebus.windows.net, no sb:// and no trailing slash
      "authProvider": {
        "Type": "ManagedServiceIdentity"
        // User-assigned identity: add the identity's full RESOURCE ID (not its client ID), for example
        // "Identity": "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.ManagedIdentity/userAssignedIdentities/<name>"
        // The identity must also be assigned to the logic app.
      }
    },
    "serviceProvider": { "id": "/serviceProviders/eventHub" }
  },
  // Connection string
  "eventHubCs": {
    "displayName": "eh-cs",
    "parameterSetName": "connectionString",
    "parameterValues": { "connectionString": "@appsetting('EventHub_ConnectionString')" },
    "serviceProvider": { "id": "/serviceProviders/eventHub" }
  }
}
```

A third connection type, Microsoft Entra ID using Open Authorization (OAuth) with an app registration, is also available.

See the following guidance to configure and use the Event Hubs connector correctly:

- **Trigger with a connection string** - The value must be exactly `@appsetting('<name>')`. Anything else fails on save with **"…only 'appsetting' is allowed"**.
- **Connection strings** - Namespace-level and event hub-level both work. The event hub name always comes from the operation's `eventHubName` parameter.

### Step 2: Determine permissions

Use the following table to determine the required roles and shared access signature (SAS) claims for different operations with the Event Hubs connector.

| Used for | Role-based access control (RBAC) | SAS claim |
|---|---|---|
| Trigger | Event Hubs data receiver | Listen |
| Send, Send Multiple, and Replicate | Event Hubs data sender | Send |
| Checkpoints, if `AzureWebJobsStorage` is identity-based | Storage blob data owner (or contributor) | – |

`Contributor` and `Reader` are control-plane roles and don't grant data access. RBAC changes can take a few minutes to take effect.

### Step 3: Connectivity and network

Use the following table to determine the required connectivity and network settings for the logic app.

| From the logic app to | Ports | Notes |
|---|---|---|
| Event Hubs namespace | TCP 5671 (Advanced Message Queuing Protocol (AMQP over TLS)) and 443 | 443 only works for the trigger if you set `transportType: amqpWebSockets` - the send actions always use 5671. |
| Microsoft Entra ID | 443 | Token acquisition for managed identity and OAuth |
| Storage account (`AzureWebJobsStorage`) | 443 and 445 | Checkpoints and partition ownership use blob storage - the runtime also needs the other storage services |
| Other instances in the plan | 20000–30000 within the integration subnet | Needed when network security groups (NSGs) restrict the subnet |

Be sure to consider the following guidance:

- **Private endpoints** - Link `privatelink.servicebus.windows.net` to the integration VNet, along with the blob, queue, table, and file storage zones if storage is private. From inside the app, `<ns>.servicebus.windows.net` must resolve to the private IP. The Azure Event Hubs Basic tier doesn't support private endpoints.
- **Event Hubs firewall** - Allow the app's outbound IPs or its VNet. Built-in traffic doesn't come from the `AzureConnectors` service tag.
- **Scale-out with a network-restricted event hub** - Ensure **Runtime scale monitoring** under **Workflow runtime settings** in the **Configuration** blade is turned on.

## Best practices

The following best practices help ensure reliable and scalable processing of Event Hubs events in Azure Logic Apps.

### Design

- **Idempotency** - Deduplicate on a business key, or on the partition ID plus `x-opt-sequence-number`.
- **Failure path** - Put processing in a scope. Add a second scope that runs *after the first fails or times out* and writes the original event to a durable store (Service Bus, blob, or table) so it can be replayed. Keep the event hub's retention long enough to replay the data.
- **One consumer group per reader** - This setup includes local development runs pointed at production. The Azure Event Hubs Basic tier only supports `$Default`.
- **Debatching** - Use **For each** instead of `triggerBody()`. Use **Split on** only if you don't use concurrency control.
- **Stateful by default** - Use stateless workflows only for short, fast processing and for replication.
- **Decouple slow work** - If downstream calls are slow or throttled, have the trigger workflow hand items off to Service Bus or a child workflow. Don't let it run long processing itself.
- **Payload format** - Send UTF-8 text or JSON. `contentData` arrives as a string, so use `json(...)` to parse it. For binary data, Base64-encode it at the producer and use `base64ToBinary()` in the workflow.

### Throughput and scale

- **Partitions** - The partition count limits read parallelism. On Azure Event Hubs Basic and Azure Event Hubs Standard you can't change it after the event hub is created. On Azure Event Hubs Premium and Azure Event Hubs Dedicated you can add partitions. You can never remove partitions.
- **Batch size** - Raise `maxEventBatchSize` to around 50–100, along with `prefetchCount`. Load-test your own workflow.
- **`batchCheckpointFrequency`** - Keep it at **1**. Higher values inflate the apparent lag which can block scale-in and cause more replays after restarts.
- **Event Hubs capacity** - Check throughput units (TU) (The default capacity of Azure Event Hubs Basic and Azure Event Hubs Standard is 1TU), throttled requests, and hot partitions. Use auto-inflate or Azure Logic Apps Premium if needed.
- **Logic app capacity** - Check CPU and memory per instance, maximum burst, and **Always ready** instances, so you aren't waiting for a cold scale-out. Check that the platform is 64-bit and use service plan WS2 or WS3 for large batches. Heavy inline code becomes the bottleneck at high volume.
- **Concurrency control** - Protects downstream systems. It doesn't increase intake.

### Operations

- **Monitoring** - Use Application Insights (see the queries in [Diagnostic tools](#diagnostic-tools)). Track the Event Hubs metrics incoming and outgoing messages, throttled requests, server errors, and user errors. Be aware of alerts on failed runs and failed trigger executions.
- **Storage hygiene** - Exclude `azure-webjobs-eventhub` from lifecycle management rules and cleanup scripts. Deleted checkpoints cause a replay. Deleted ownership blobs cause rebalancing.
- **Planned replay** - Stop the app and then either delete or adjust that consumer group's checkpoint blobs. Alternatively, use a new consumer group together with `fromEnqueuedTime`. Never edit checkpoint blobs while the app is running.

## Troubleshoot Event Hubs connector issues by symptom

Use the following symptom-based approach to diagnose and resolve common issues with the Event Hubs trigger in Azure Logic Apps.

### The trigger never fires

Start with Application Insights or the log stream and look for **The listener for function 'Functions.\<workflow\>' was unable to start**. The inner exception points to the cause. See the following table for details.

| Inner error | Cause | Fix |
|---|---|---|
| `TimeoutException`, `SocketException`, **RequestResponseAmqpLink did not complete** | DNS or network - wrong or public IP, 5671 blocked, or missing a private endpoint | In the Kudu console, run `nameresolver <ns>.servicebus.windows.net` and `tcpping <ns>.servicebus.windows.net:443`. Fix DNS or NSG rules, or use `amqpWebSockets` for the trigger. |
| **Unauthorized**, **claims required**, `amqp:unauthorized-access` | Missing role, SAS listen claim, or wrong user-assigned identity resource ID | See [Step 3: Connectivity and network](#step-3-connectivity-and-network). |
| **Not found**, consumer group errors | Wrong name, or a non-`$Default` consumer group on the Azure Event Hubs Basic tier | Fix the name or the tier. |
| Storage errors (403, timeouts on blob) | `AzureWebJobsStorage` unreachable or unauthorized | Check storage DNS, private endpoints, and roles. Without blob access the trigger can't claim partitions. |
| Exceptions from the Event Hubs scaler | Usually a side effect of the errors previously listed | Fix connectivity or authorization first. |

### Events missing (sent, but no run)

Use the following guidance to identify why events are missing and how to recover them:

- **Failed trigger executions** in the same time window. Each failure is a skipped batch.
- **Another reader** on the same consumer group. This could be another app, workflow, Azure Functions app, or local run.
- **Failed runs** (stateful) - The events are in the run's trigger outputs. Resubmit the run.
- **Recovery** - If the events are still within retention, replay that window with a new consumer group and use `fromEnqueuedTime`, or rewind the checkpoint while the app is stopped.

### Duplicates or old events

Use the following table to understand why duplicates or old events might appear.

| Clue | Cause |
|---|---|
| Burst of old events right after a deployment or rename | A new consumer group, event hub, or namespace, reads from the default start of the stream. |
| A few duplicates around instance changes | At-least-once delivery happened during restart, scaling, or rebalancing (expected). |
| Two systems process the same events and there are frequent `ReceiverDisconnected` errors | Another reader on the same consumer group with a different storage account, for example a local run, an Azure Functions app, or another logic app. Neither reader sees the other's partition claims, so they keep taking partitions from each other and each re-reads from its own checkpoint. |
| The same sequence numbers fire again and again | **Split on** combined with **Concurrency control**. Remove **Split on** and use a **For each** instead to process batch. |

### Lag or low throughput

Use the following list in this order to determine the cause of the lag or low throughput:

1. Event Hubs throttling, TUs, and hot partitions.
1. `maxEventBatchSize` is still set to **10** (unless you changed it).
1. Stateless runs blocking their partition.
1. **Concurrency control** pausing the receiver.
1. Instances relative to partitions, CPU, and runtime scale monitoring (if the app is VNet-only).
1. Other slow actions in the workflow, such as HTTP latency, inline code, and **For each** loops without parallelism.

### ReceiverDisconnected, ConsumerDisconnected, and QuotaExceeded occurring

Another process is reading partitions in the same consumer group. Each partition supports at most five receivers. Give every reader its own consumer group. A few disconnects during scale-out are normal.

### Send actions fail

Use the following table to troubleshoot send action failures.

| Status or error | Cause | Fix |
|---|---|---|
| 400 or "Message size exceeded" | The event, or the entire **Send Multiple Events** array is over the limit. Limits include one MB on Azure Event Hubs Standard and Azure Event Hubs Premium, 256 KB on Azure Event Hubs Basic. Azure Event Hubs Dedicated has 20 MB message size limit. | Loop over `chunk(<array>, <n>)`, or reduce the payload. |
| 400, "Unauthorized", or "Send claim required" | There's a missing data sender role or SAS Send claim |See [Step 3: Connectivity and network](#step-3-connectivity-and-network). |
| 400 or "Not found" | There's a wrong event hub or namespace name. | Fix the name. |
| 502, "Timeout", or "Server busy" | This is a transient error and the action's retry policy is retrying it. | Check throttling and TUs, and that 5671 is reachable. |
| Works in one environment, not another | 5671 is blocked in one network (`amqpWebSockets` doesn't apply to actions). | Open outbound TCP 5671. |

400 errors aren't retried but 502 errors are. Use **Send Multiple Events** instead of **Send Event** inside a loop as it makes fewer calls.

### Garbled content

Use the following guidelines to troubleshoot garbled content in Event Hubs messages:

- **Binary corrupted** - The body is decoded as UTF-8. Use Base64.
- **JSON is a string** - Wrap it in `json()`.
- **Consumers receive indented JSON** - An object or array in `contentData` is sent as indented JSON. Build the string yourself (for example, using `string(...)`).

### Waiting runs over the MaximumWaitingRuns setting or one instance stuck

Use the following guidelines to troubleshoot waiting runs over the maximum or stuck instances:

- With **Split on** plus **Concurrency**, the waiting-run count can overshoot the limit. You can turn off **Split on** and switch to a **For each** loop to process the batch.
- A restart usually clears a stuck instance that holds partitions.

## Diagnostic tools

The following tools can help you diagnose issues with Event Hubs in Azure Logic Apps.

| Tool | What to look at |
|---|---|
| **Run history** | Trigger outputs  `systemProperties`, including partition key, `x-opt-sequence-number`, offset, and `x-opt-enqueued-time`. The designer doesn't show them. Comparing enqueued time with the run start time gives you the pickup lag. |
| **Checkpoint blobs** | `.../checkpoint/<pid>`, metadata `sequencenumber`, and `offset`. Use Event Hubs Data Explorer and compare the partition's last enqueued sequence number to get the lag. For `.../ownership/<pid>` with a metadata value of `ownerid` - If it frequently changes, partitions are rebalancing or a competing reader is present. |
| **Kudu console** | Use `nameresolver` and `tcpping <host>:443` against the namespace and the storage account. |
| **Event Hubs metrics** | See incoming and outgoing messages, throttled requests, server and user errors, and active connections that are split by entity. |
| **Diagnose and solve problems** | Search for and run both of the following detectors: **Logic App Down or Reporting Errors** and **Network Troubleshooter**. |
| **Application Insights** | Discover insights about your workflow runs, trigger outcomes, action outcomes, errors, and exceptions. |

## Event Hubs settings in host.json (extensions.eventHubs)

Use the following settings for the `extensions.eventHubs` section in `host.json`.

| Setting | Default | Notes |
|---|---|---|
| `maxEventBatchSize` | **10** (Azure Functions default value - **100**) | Main throughput setting |
| `minEventBatchSize`, `maxWaitTime` | **1**, 00:01:00 | Wait for fuller batches at the cost of latency |
| `prefetchCount` | **300** | Raise together with the batch size - can increase throughput but uses more memory |
| `batchCheckpointFrequency` | **1** | Keep at **1** |
| `initialOffsetOptions.type` | `fromStart` | `fromEnd` or `fromEnqueuedTime` with `enqueuedTimeUtc` - Applies only when no checkpoint exists |
| `transportType` | `amqpTcp` | `amqpWebSockets` uses port 443, for the trigger only - Required when you use `webProxy` |
| `clientRetryOptions` | Three retries, 0.8 second delay, one minute maximum delay, one minute try timeout | Receiver client retries |
| `targetUnprocessedEventThreshold` | – | Per-instance target for target-based scaling |

The following command shows how to configure the `extensions.eventHubs` section in `host.json` for optimal throughput and checkpointing.

```json
{
  "version": "2.0",
  "extensionBundle": { "id": "Microsoft.Azure.Functions.ExtensionBundle.Workflows", "version": "[1.*, 2.0.0)" },
  "extensions": {
    "eventHubs": {
      "maxEventBatchSize": 100,
      "prefetchCount": 500,
      "batchCheckpointFrequency": 1,
      "initialOffsetOptions": { "type": "fromEnd" }
    }
  }
}
```

The waiting-run limit for concurrency control is `Runtime.Trigger.MaximumWaitingRuns` (default value of **200** under `extensions.workflow.settings`), or the trigger's own concurrency settings in the workflow designer. 

---

## Common misconceptions about the built-in Event Hubs trigger

The following table lists common misconceptions about the built-in Event Hubs trigger and the reality for each.

| Misconception | Reality for the built-in trigger |
|---|---|
| "The trigger polls with a recurrence, and saving it resets the offset." | That's the **managed** connector. The built-in trigger receives continuously and keeps its position in checkpoint blobs that survive edits. |
| "Default batch size is **100**." | It's **10** in Azure Logic Apps unless you set it. |
| "Failed runs are retried from the event hub." | No. The checkpoint still moves forward. Resubmit stateful runs, or replay from retention. |
| "Use `amqpWebSockets` if 5671 is blocked." | Fixes the trigger only. Send actions still need 5671. |
| "Only event hub-level connection strings work." | Namespace-level connection strings and managed identity also work. |
| "Only stateful workflows are supported." | Both are supported. The replication trigger requires stateless. |
| "Add instances beyond the partition count to read faster." | Read parallelism is capped by partitions. Extra instances only help with workflow action processing. |

## References

- [Built-in Event Hubs connector reference](/azure/logic-apps/connectors/built-in/reference/eventhub/)
- [Connect workflows to event hubs in Azure Logic Apps](/azure/connectors/connectors-create-api-azure-event-hubs)
- [Edit app and host settings for Standard logic apps in single-tenant Azure Logic Apps](/azure/logic-apps/edit-app-settings-host-settings)
- [Secure traffic between Standard logic apps and Azure virtual networks using private endpoints](/azure/logic-apps/secure-single-tenant-workflow-virtual-network-private-endpoint)
- [Scaling Logic Apps Standard – Sustained Event Processing System](https://techcommunity.microsoft.com/blog/integrationsonazureblog/scaling-logic-apps-standard-%e2%80%93-sustained-event-processing-system/3876663)
- [Azure Event Hubs trigger and bindings for Azure Functions](/azure/azure-functions/functions-bindings-event-hubs)
- [Reliable event processing with Azure Functions and Event Hubs](/azure/azure-functions/functions-reliable-event-processing)
- [Target-based scaling](/azure/azure-functions/functions-target-based-scaling)
- [Troubleshoot issues in Azure Event Hubs](/azure/event-hubs/troubleshooting-guide)
