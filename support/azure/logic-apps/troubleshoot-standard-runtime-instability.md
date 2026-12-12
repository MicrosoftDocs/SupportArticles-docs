---
title: Troubleshoot runtime instability in Azure Logic Apps Standard
description: Troubleshoot runtime instability in Azure Logic Apps Standard. Diagnose delayed workflows, missed triggers, and memory failures, then follow steps to fix them.
ms.service: azure-logic-apps
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.topic: troubleshooting
ms.date: 12/11/2026
ai-usage: ai-assisted
ms.custom:
 - sfi-ropc-nochange
---

# Troubleshoot runtime instability in Azure Logic Apps Standard

## Summary

Use this guide to troubleshoot runtime instability in Azure Logic Apps Standard, where workflows stop progressing because of a host ID collision, a workflow extension bundle that can't load, or an out-of-memory failure. The guide separates those failures from idle-host configuration and Azure service incidents so that you don't mask a startup failure by repeatedly restarting or scaling the app.

## Symptoms

- Several workflows remain in `Running`, or new runs start later than their expected schedule.
- Polling or recurrence triggers stop firing, sometimes resuming temporarily after a restart.
- Host logs contain `System.OutOfMemoryException` or explicitly report a restart caused by memory pressure.
- Host logs report a host ID collision, for example, `A collision for Host ID`.
- Startup logs report that a requested workflow extension bundle version can't be found or loaded.
- App or plan memory increases during the same period that workflow progress stops.

## Prerequisites

- **Scope:** Standard logic apps hosted in Azure public cloud. The scale-up commands in this guide apply only to Workflow Standard plans with SKUs WS1, WS2, or WS3. Don't apply these scaling instructions to Consumption, hybrid, App Service Environment, or other hosting plans.
- **Permissions required:** Reader on the app and plan for resource properties and metrics; Monitoring Reader on the Application Insights resource and access to its underlying workspace for log queries. Reading app settings also requires `Microsoft.Web/sites/config/list/action`, or its slot equivalent; Website Contributor provides app configuration access. For approved changes, use Website Contributor on the app and Web Plan Contributor on the plan, or equivalent permissions. Read subscription Service Health events with subscription-level Reader or equivalent access.
- **Tools:** Azure CLI 2.x in **Bash** in Azure Cloud Shell, `jq`, `python3`, and `sha256sum`. Command and flag availability was checked against Azure CLI 2.94.1. Python is used only to inspect and modify a local deployment archive.
- **What you need before starting:** The affected app or slot, an incident time window in UTC, and its Application Insights component. If telemetry isn't available, don't enable or reconfigure it during these read-only checks; use [Resolution E](#resolution-e) to collect alternate evidence.

| Variable | Description | Example |
|---|---|---|
| `$SUBSCRIPTION` | Subscription containing the logic app | Subscription GUID |
| `$RG` | Resource group containing the logic app | `integration-prod-rg` |
| `$RESOURCE_NAME` | Standard logic app resource name, not a workflow name | `orders-standard` |
| `$SLOT` | Deployment slot name, or the literal `production` | `production` |
| `$START_TIME` | Beginning of the diagnostic window, in UTC | `2026-12-10T07:00:00Z` |
| `$END_TIME` | End of the diagnostic window, in UTC | `2026-12-10T08:00:00Z` |
| `$INSIGHTS_APP_ID` | Application Insights **Application ID**, not instrumentation key or Azure resource ID | Application ID GUID |
| `$ROLE_NAME` | Exact `cloud_RoleName` identifying the affected app or slot in Application Insights Logs | `orders-standard` |
| `$ZIP_PATH` | Bundle repair only: local path to the complete, approved ZIP from the affected deployment | `/home/user/orders-release.zip` |
| `$WORKFLOW_NAME` | Verification only: affected stateful workflow name | `ProcessOrders` |
| `$TRIGGER_NAME` | Verification only: trigger name from that workflow's definition | `Recurrence` |

Derived values such as the app resource ID, plan ID, replacement host ID, and patched ZIP path are calculated by the scripts. Don't paste storage connection strings, keys, payloads, or complete app settings into support messages.

> [!TIP]
> Each script prompts for required inputs and caches them for the Bash session. Use **Try It** to open Cloud Shell. Before switching apps or slots, clear the corresponding cached variables with `unset RESOURCE_NAME SLOT ROLE_NAME`; clear `$RG` and `$SUBSCRIPTION` too if they change. Confirm the target printed by each check.

---

## Diagnostic steps

> **These steps are read-only. They don't make any changes to your environment.**

Run the steps in order. Preserve the incident outputs before making a change. A successful ARM response or an app state of `Running` doesn't prove that the workflow host is healthy.

---

### Step 1

**What this checks:** Whether you're examining a running Standard logic app and the intended deployment slot.

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")

az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" \
  --query "{id:id,kind:kind,state:state,location:location,plan:serverFarmId}" \
  --output json
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| `kind` includes `workflowapp`, `state` is `Running`, and `id` is the intended target | The Standard app exists and is started; runtime health is still unproven | [Step 2](#step-2) |
| `state` isn't `Running` | The site is stopped or unavailable; scaling isn't yet justified | [Resolution E](#resolution-e), including the Activity Log check |
| `kind` doesn't include `workflowapp` | This isn't the Standard workflow app covered in this article | Stop and identify the correct resource; rerun Step 1 |
| `ResourceNotFound`, authorization failure, empty ID, or unexpected slot | The target or access isn't established | Correct the inputs or request the prerequisite permission; rerun Step 1. If blocked, use [Resolution E](#resolution-e) |

---

### Step 2

**What this step checks:** Whether Azure reports a service incident that overlaps the affected service, region, subscription, and incident time.

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$START_TIME" ] && read -rp "Incident window start UTC (YYYY-MM-DDTHH:MM:SSZ): " START_TIME
[ -z "$END_TIME" ] && read -rp "Incident window end UTC (YYYY-MM-DDTHH:MM:SSZ): " END_TIME
QUERY_START=$(jq -rn --arg value "$START_TIME" '$value | @uri')

az rest --subscription "$SUBSCRIPTION" --method get \
  --url "/subscriptions/$SUBSCRIPTION/providers/Microsoft.ResourceHealth/events?api-version=2025-05-01&queryStartTime=$QUERY_START" \
  --output json
```

#### Interpret the result

Inspect event properties, including status, impact times, impacted services and regions, and the published mitigation. Compare the region to Step 1. Don't assume that an unrelated event explains the fault.

| If you see... | Meaning | Next step |
|---|---|---|
| An active event explicitly overlaps your service, region, and symptom window | A platform incident is a supported explanation, not a reason to change app configuration | [Resolution E](#resolution-e); follow the event's published instructions |
| Only resolved events outside the window, unrelated events, or no events | No matching incident was returned; this doesn't exclude an unreported incident | [Step 3](#step-3) |
| `nextLink` is present | Additional events haven't been examined | Repeat this GET with the exact returned `nextLink` as `--url` until all pages are examined |
| Permission error, unsupported API, invalid time, or missing impact detail | Service incident status is unknown | Check **Azure portal > Service Health > Service issues** for the selected subscription and time, then continue to [Step 3](#step-3). Preserve the API error for [Resolution E](#resolution-e) |

---

### Step 3

**What this step checks:** Whether host telemetry identifies a collision, an unavailable bundle, an out-of-memory failure, or a dependency failure.

Use the Application Insights component attached to the affected app. Get its Application ID from **Application Insights > API Access**. First, list the roles that emitted traces during the incident window. Don't select another app's role in a shared component. A slot might use a different component or role.

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$INSIGHTS_APP_ID" ] && read -rp "Application Insights Application ID: " INSIGHTS_APP_ID
[ -z "$START_TIME" ] && read -rp "Incident window start UTC (YYYY-MM-DDTHH:MM:SSZ): " START_TIME
[ -z "$END_TIME" ] && read -rp "Incident window end UTC (YYYY-MM-DDTHH:MM:SSZ): " END_TIME
KQL="traces | where timestamp between (datetime($START_TIME) .. datetime($END_TIME)) | summarize count() by cloud_RoleName | order by count_ desc"
QUERY_STRING=$(jq -rn --arg value "$KQL" '$value | @uri')

az rest --subscription "$SUBSCRIPTION" --method get \
  --resource "https://api.applicationinsights.io" \
  --url "https://api.applicationinsights.io/v1/apps/$INSIGHTS_APP_ID/query?query=$QUERY_STRING" \
  --output json
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| A role that you can identify as the affected app or slot | The role name is available for app-scoped diagnosis | Enter that exact role in the host-telemetry command below |
| Several roles and no way to distinguish the affected app or slot, or a partial-query error | The telemetry can't safely be attributed to this target | [Resolution E](#resolution-e); don't guess a role |
| No rows, an empty role name, authentication failure, or unavailable telemetry | Role discovery hasn't established usable host evidence | Correct component, time, or access and retry. If still unavailable, continue to [Step 4](#step-4), recording that host failure evidence is missing |

Query the identified role for host traces and exceptions in the same window. If a previously cached role belongs to another target, clear it with `unset ROLE_NAME` first.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$INSIGHTS_APP_ID" ] && read -rp "Application Insights Application ID: " INSIGHTS_APP_ID
[ -z "$ROLE_NAME" ] && read -rp "Exact telemetry cloud role name for the affected app or slot: " ROLE_NAME
[ -z "$START_TIME" ] && read -rp "Incident window start UTC (YYYY-MM-DDTHH:MM:SSZ): " START_TIME
[ -z "$END_TIME" ] && read -rp "Incident window end UTC (YYYY-MM-DDTHH:MM:SSZ): " END_TIME
ROLE_LITERAL=$(jq -rn --arg value "$ROLE_NAME" '$value | tojson')
KQL="union (traces | project timestamp, cloud_RoleName, cloud_RoleInstance, text=message), (exceptions | project timestamp, cloud_RoleName, cloud_RoleInstance, text=strcat(type, ': ', outerMessage, ' ', innermostMessage)) | where timestamp between (datetime($START_TIME) .. datetime($END_TIME)) | where cloud_RoleName == $ROLE_LITERAL | order by timestamp asc | project timestamp, cloud_RoleName, cloud_RoleInstance, text"
QUERY_STRING=$(jq -rn --arg value "$KQL" '$value | @uri')

az rest --subscription "$SUBSCRIPTION" --method get \
  --resource "https://api.applicationinsights.io" \
  --url "https://api.applicationinsights.io/v1/apps/$INSIGHTS_APP_ID/query?query=$QUERY_STRING" \
  --output json
```

#### Interpret the result

The response contains column definitions and data rows. Preserve timestamps and instance IDs. Read the actual error, not just a keyword match. If multiple faults are present, handle the first matching row in the following table, then rerun the diagnostics after that repair.

| If you see... | Meaning | Next step |
|---|---|---|
| An explicit **host ID collision** error for this app or slot | The host detected a conflicting identity in its host storage | [Resolution A](#resolution-a) |
| No collision, and startup identifies a specific **workflow extension bundle version** with an explicit version-not-found or HTTP 404 response for that version | The requested bundle might no longer be available; distinguish a pin from networking before deployment | [Resolution B](#resolution-b), starting with B.1 |
| Neither startup blocker above, and `System.OutOfMemoryException` or an explicit memory-pressure recycle message | An allocation failure or memory-triggered recycle occurred | [Resolution C](#resolution-c) |
| DNS, socket, storage authorization, or storage timeout errors, including errors downloading a bundle without version-not-found evidence | Reachability or dependency access is failing; an old pin isn't proven | [Resolution E](#resolution-e), using the setup/connectivity article linked there |
| Other host errors, incomplete results, a partial-query error, or evidence that different slots share an indistinguishable role | The evidence can't safely select a configuration repair | [Resolution E](#resolution-e) |
| Successful results with ordinary host entries but none of the faults above | No listed host failure was captured | [Step 4](#step-4) |
| No rows, wrong role, authentication failure, or unavailable telemetry | Absence of logs isn't proof of a healthy host | Correct component, role, time, or access and retry. If still unavailable, continue to [Step 4](#step-4), recording that host failure evidence is missing |

---

### Step 4

**What this step checks:** The app's idle behavior, worker mode, and runtime scale-monitoring configuration. These settings provide evidence, not a prescription, to enable every scale feature.

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")

az webapp config show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" \
  --query "{alwaysOn:alwaysOn,use32BitWorkerProcess:use32BitWorkerProcess,functionAppScaleLimit:functionAppScaleLimit,minimumElasticInstanceCount:minimumElasticInstanceCount,functionsRuntimeScaleMonitoringEnabled:functionsRuntimeScaleMonitoringEnabled}" \
  --output json
```

#### Interpret the result

Record `alwaysOn` for Step 5. A false or null scale-monitoring value alone doesn't show that a particular trigger stopped or that enabling the setting is supported for that connector and plan.

| If you see... | Meaning | Next step |
|---|---|---|
| `alwaysOn` is `false` | Idle unloading is possible, but memory and startup failures still need to be excluded | [Step 5](#step-5) |
| `alwaysOn` is `true` | Always On is already enabled | [Step 5](#step-5) |
| Worker mode is 32-bit, or scale-monitoring/instance values are false, zero, or null | These values alone don't prove an address-space or trigger-scaling fault | [Step 5](#step-5); retain them for support. Don't remove undocumented address-space limits |
| Missing `alwaysOn`, failed request, or an unsupported configuration surface | Idle configuration is unknown | [Resolution E](#resolution-e) |

---

### Step 5

**What this checks:** Plan size and incident-period memory utilization. Plan-level memory includes other apps and slots on the same workers.

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
PLAN_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" --query serverFarmId --output tsv) &&
[ -n "$PLAN_ID" ] &&
az appservice plan show --subscription "$SUBSCRIPTION" --ids "$PLAN_ID" \
  --query "{id:id,sku:sku,maximumElasticWorkerCount:maximumElasticWorkerCount,numberOfSites:numberOfSites}" \
  --output json
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| `sku.name` is WS1, WS2, or WS3 | This is a Workflow Standard plan | Continue with the metric command below |
| Another SKU, empty plan ID, or failed request | The scale-up path in this guide doesn't apply, or plan access is missing | [Resolution E](#resolution-e) |

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$START_TIME" ] && read -rp "Incident window start UTC (YYYY-MM-DDTHH:MM:SSZ): " START_TIME
[ -z "$END_TIME" ] && read -rp "Incident window end UTC (YYYY-MM-DDTHH:MM:SSZ): " END_TIME
PLAN_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" --query serverFarmId --output tsv) &&
[ -n "$PLAN_ID" ] &&
az monitor metrics list --subscription "$SUBSCRIPTION" --resource "$PLAN_ID" \
  --metrics MemoryPercentage --aggregation Maximum --interval PT1M \
  --start-time "$START_TIME" --end-time "$END_TIME" --output json
```

#### Interpret the result

For routing only, use **three consecutive one-minute samples with maximum memory at or above 90 percent** as an investigation threshold. This threshold isn't an Azure exhaustion limit or proof of a memory leak. A brief allocation failure can also occur below this threshold.

| If you see... | Meaning | Next step |
|---|---|---|
| Three consecutive samples meet the threshold, but Step 3 didn't capture an OOM or memory-pressure recycle | Plan pressure warrants investigation; another app or instance might be responsible | [Resolution E](#resolution-e); don't infer that scaling this app fixes the cause |
| Complete samples don't meet that threshold, Step 4 reported `alwaysOn: false`, and Step 3 returned ordinary host entries without an identified startup or dependency fault | You can correct an observed idle-host configuration risk, without claiming it proves the incident's cause | [Resolution D](#resolution-d) |
| Complete samples don't meet that threshold and `alwaysOn` is already `true` | None of the demonstrated configuration repairs fits | [Resolution E](#resolution-e) |
| Empty time series, null samples, query failure, unsupported metric, missing configuration evidence, or unavailable host telemetry from Step 3 | Memory pressure or a startup fault hasn't been excluded | [Resolution E](#resolution-e); this row takes precedence over a low reported memory value |

---

### Step 6

**What this step checks:** Whether workflow execution actually progresses after a repair or platform recovery.

Wait for the next expected trigger opportunity and the workflow's normal completion duration. For a scheduled trigger, observe at least two expected occurrences. Don't manually fire, resubmit, or replay a production workflow just to test it.

The following queries return status metadata, not payloads. Use an affected **stateful** workflow with persisted history. If a stateless workflow doesn't persist run history, verify its normal invocation outcomes and the app-scoped telemetry from Step 3 instead; an empty history isn't a runtime failure.

<!-- VERIFY: Confirm Microsoft.Web/sites/slots hostruntime workflow runs and trigger histories GET routes with api-version=2024-11-01; production-site routes are documented, slot routes need confirmation. -->

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
[ -z "$WORKFLOW_NAME" ] && read -rp "Affected stateful workflow name: " WORKFLOW_NAME
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")
SITE_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" --query id --output tsv)
WORKFLOW_SEGMENT=$(jq -rn --arg value "$WORKFLOW_NAME" '$value | @uri')
if [ -n "$SITE_ID" ]; then
  az rest --subscription "$SUBSCRIPTION" --method get \
    --url "$SITE_ID/hostruntime/runtime/webhooks/workflow/api/management/workflows/$WORKFLOW_SEGMENT/runs?api-version=2024-11-01&%24top=20" \
    --query "{runs:value[].{name:name,start:properties.startTime,end:properties.endTime,status:properties.status},nextLink:nextLink}" \
    --output json
fi
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| Expected post-change runs start and finish successfully within the workflow's established normal duration | Execution is progressing | Check trigger history in the next section and rerun Step 3 for the post-change window |
| New runs remain `Running` beyond the established normal duration or fail | The issue isn't resolved; `Running` alone isn't proof of a stuck host | [Resolution E](#resolution-e), with run IDs and start times |
| No new runs after an expected occurrence, unavailable runtime API, or ambiguous workflow history | Runtime recovery isn't demonstrated | Check trigger history in the next section; if unexplained, use [Resolution E](#resolution-e) |
| `nextLink` is present and the relevant runs aren't in the returned page | The displayed page doesn't cover the necessary evidence | Repeat the GET using the returned `nextLink`, retaining the same `--query` |

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
[ -z "$WORKFLOW_NAME" ] && read -rp "Affected stateful workflow name: " WORKFLOW_NAME
[ -z "$TRIGGER_NAME" ] && read -rp "Trigger name from the workflow definition: " TRIGGER_NAME
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")
SITE_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" --query id --output tsv)
WORKFLOW_SEGMENT=$(jq -rn --arg value "$WORKFLOW_NAME" '$value | @uri')
TRIGGER_SEGMENT=$(jq -rn --arg value "$TRIGGER_NAME" '$value | @uri')
if [ -n "$SITE_ID" ]; then
  az rest --subscription "$SUBSCRIPTION" --method get \
    --url "$SITE_ID/hostruntime/runtime/webhooks/workflow/api/management/workflows/$WORKFLOW_SEGMENT/triggers/$TRIGGER_SEGMENT/histories?api-version=2024-11-01&%24top=20" \
    --query "{histories:value[].{name:name,start:properties.startTime,end:properties.endTime,status:properties.status,fired:properties.fired,code:properties.code},nextLink:nextLink}" \
    --output json
fi
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| Expected trigger checks resume, eligible events produce runs, and the preceding run query confirms progress | Trigger and run recovery are demonstrated | Monitor through a representative workload period; finish when Step 3 shows no recurring host fault |
| Successful checks with `fired: false` or a skipped check | A poll might have found no eligible work, or a trigger condition might not have matched | Compare to the expected source events and conditions; don't classify this alone as runtime instability. If events were eligible but missed, use [Resolution E](#resolution-e) |
| Failed checks, missing expected checks, or an inaccessible endpoint | Recovery isn't demonstrated | [Resolution E](#resolution-e) |
| `nextLink` is present and the required time isn't covered | More history is available | Repeat the GET with the returned `nextLink`, retaining the same `--query` |

---

## Decision map

| Diagnostic result | Next action |
|---|---|
| Intended Standard app or slot is `Running` in Step 1 | [Step 2](#step-2); runtime health is still unproven |
| Wrong resource, slot, subscription, or permissions in Step 1 | Correct the inputs or access and repeat Step 1; unresolved access goes to [Resolution E](#resolution-e) |
| Site isn't running | [Resolution E](#resolution-e); determine whether it was intentionally stopped |
| Matching active service incident in Step 2 | [Resolution E](#resolution-e); follow the published incident mitigation |
| No matching incident, or incident status is unknown | [Step 3](#step-3) |
| Additional Service Health result pages | Follow `nextLink` in [Step 2](#step-2) |
| Step 3 role discovery identifies the affected app or slot | Run the host-telemetry command in [Step 3](#step-3) with that exact role |
| Step 3 role discovery is ambiguous or returns a partial-query error | [Resolution E](#resolution-e); don't guess a role |
| Step 3 role discovery returns no usable role or fails after correcting inputs and access | [Step 4](#step-4), recording missing host evidence |
| Explicit host ID collision in Step 3 | [Resolution A](#resolution-a) |
| Explicit missing bundle version or version-specific HTTP 404, without a collision | [Resolution B](#resolution-b); confirm the deployed pin before changing it |
| Explicit OOM or memory-pressure recycle without those startup blockers | [Resolution C](#resolution-c) |
| Dependency, storage, other host errors, partial results, or ambiguous telemetry | [Resolution E](#resolution-e) |
| Ordinary host logs, or unavailable logs after correcting query inputs | [Step 4](#step-4); missing logs remain an evidence gap |
| Always On true or false and configuration readable | [Step 5](#step-5) |
| Step 4 reports only 32-bit worker mode or false, zero, or null scale-monitoring/instance values, with `alwaysOn` readable | [Step 5](#step-5); retain the values, but don't infer a fault from them |
| Step 5 returns a WS1, WS2, or WS3 plan | Run the memory metric command in [Step 5](#step-5) |
| Configuration unreadable, unsupported hosting plan, missing metrics, or unavailable host telemetry after Step 5 | [Resolution E](#resolution-e) |
| Plan memory meets the three-sample threshold without explicit OOM evidence | [Resolution E](#resolution-e); determine app and instance attribution |
| Complete samples below the investigation threshold and Always On false, with ordinary host entries and no identified startup or dependency fault | [Resolution D](#resolution-d) |
| Below the threshold and Always On true | [Resolution E](#resolution-e) |
| A repair or service recovery is complete | [Step 6](#step-6), then post-change [Step 3](#step-3) |
| Step 6 shows expected post-change runs completing within their established normal duration | Check trigger history in [Step 6](#step-6) and rerun [Step 3](#step-3) for the post-change window |
| Step 6 returns no new runs, an unavailable runtime API, or ambiguous workflow history | Check trigger history in [Step 6](#step-6); if the gap remains unexplained, use [Resolution E](#resolution-e) |
| Incomplete verification pages | Follow `nextLink` in [Step 6](#step-6) |
| Step 6 shows failed or overdue runs, or trigger-history inspection leaves expected checks or eligible runs absent or failed | [Resolution E](#resolution-e) |
| Step 6 shows successful checks with `fired: false` or skipped checks | Compare expected source events and trigger conditions; this alone isn't runtime instability. If eligible events were missed, use [Resolution E](#resolution-e); otherwise continue normal monitoring |
| Step 6 trigger-history endpoint is inaccessible | [Resolution E](#resolution-e); recovery isn't demonstrated |
| Post-change trigger checks and eligible runs recover, without recurring host faults | Monitor through a representative workload period; don't replay old events automatically |

---

## Resolution A

**Root cause:** The workflow host explicitly reported a host ID collision. Apps or slots that share host storage must have distinct host IDs. Similar long app names can produce the same truncated default ID.

### A.1

**Read the current explicit host ID and host-storage account identifiers without printing storage secrets.**

The command filters app settings locally to return only the host ID, its sticky-setting state, and account identifiers from connection-string or identity-based host storage. It doesn't resolve Key Vault references or print keys, SAS tokens, or complete connection strings. Don't enable shell tracing or CLI debug output while reading settings.

**Azure CLI (read-only):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")

az webapp config appsettings list --subscription "$SUBSCRIPTION" \
  --resource-group "$RG" --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" \
  --output json |
jq '
  def setting($key): map(select(.name == $key))[0].value // "";
  (setting("AzureWebJobsStorage")) as $storage |
  {
    hostId: [.[] | select(.name == "AzureFunctionsWebHost__hostid") |
      {name, value, slotSetting}],
    hostStorage: {
      connectionStringAccountName: ($storage | split(";") |
        map(select(test("^AccountName="; "i"))) | .[0] // "" |
        sub("^[^=]*="; "") | if . == "" then null else ascii_downcase end),
      identityAccountName: (setting("AzureWebJobsStorage__accountName") |
        if . == "" then null else ascii_downcase end),
      identityBlobHost: (setting("AzureWebJobsStorage__blobServiceUri") |
        ((try capture("^https?://(?<host>[^/:?#]+)").host catch null) // null)),
      keyVaultReference: ($storage | startswith("@Microsoft.KeyVault("))
    }
  }'
```

| If you see... | Meaning | Next step |
|---|---|---|
| All account identifiers are null, `keyVaultReference` is true, or identifiers conflict (this row takes precedence) | This check can't establish the effective host-storage account | Resolve the referenced account privately through your approved configuration records; don't print the secret. If unresolved, use [Resolution E](#resolution-e), not an assumed storage match |
| `hostId` contains an explicit ID and at least one host-storage account identifier is present | The override and referenced storage can be compared without sharing credentials | Record the old ID and sticky-setting state. Repeat for each target in the collision log. Compare account names or the account name in the blob hostname, then use [A.2](#a2) with the Step 3 collision evidence |
| `hostId` is empty and at least one host-storage account identifier is present | The runtime generates an ID; the referenced storage can still be compared | Repeat for each target in the collision log. With the collision confirmed in Step 3, use [A.2](#a2) |
| Permission error, parse error, or no JSON output | The previous value or storage comparison isn't established | Stop. Resolve access or use [Resolution E](#resolution-e) |

Repeat this check for each colliding app or slot, changing the cached inputs first. Compare the returned host-storage account identifiers privately. For example, `accountname.blob.core.windows.net` refers to `accountname`. A matching app-name prefix alone isn't a confirmed collision.

### A.2

> **⚠️ WRITE OPERATION — requires customer approval before executing**

> **TIP:** Review the command before approving it. An AI agent must get explicit approval before running this block. Changing host identity restarts the app and can change trigger checkpoints or receipts, causing previously processed events to be processed again. Establish duplicate-handling and event reconciliation before proceeding.

Assign a deterministic 32-character ID derived from the selected app or slot resource ID. The `la` prefix and lowercase hexadecimal suffix satisfy host ID character restrictions. Verify that nobody manually assigned this generated ID to another app sharing storage.

Use a distinct **slot-sticky** ID for every colliding slot, including production. Run this block separately for each approved target, clearing the cached app and slot inputs between targets. Don't copy one slot's ID to another.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")
SITE_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" --query id --output tsv)
if [ -n "$SITE_ID" ]; then
  NEW_HOST_ID="la$(printf '%s' "${SITE_ID,,}" | sha256sum | cut -c1-30)"
  printf 'Target: %s\nReplacement host ID: %s\n' "$SITE_ID" "$NEW_HOST_ID"
  az webapp config appsettings set --subscription "$SUBSCRIPTION" \
    --resource-group "$RG" --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" \
    --slot-settings "AzureFunctionsWebHost__hostid=$NEW_HOST_ID" --output none
fi
```

### A.3

Rerun [A.1](#a1). The selected target must have its generated ID with `slotSetting: true`. Rerun [Step 3](#step-3) for the post-change period: clear cached times with `unset START_TIME END_TIME` so the prompts collect a new window. Confirm that the collision doesn't recur, then complete [Step 6](#step-6).

Don't restore a known-colliding ID as an automatic rollback. If the new ID causes unexpected trigger behavior, stop further changes and use [Resolution E](#resolution-e), including both old and new IDs in the private support request.

---

## Resolution B

**Root cause:** Startup requests a specific workflow extension bundle that the host reports as unavailable. A hard pin or narrow version interval in the deployed `host.json` can prevent the runtime from selecting an available version. A timeout, DNS error, certificate error, or a bundle update near the incident time doesn't prove this cause.

### B.1

**Verify the bundle declaration in the exact complete ZIP used for the affected deployment.**

Use the release artifact that matches the currently deployed content. If you can't establish that match, use [Resolution E](#resolution-e), not an unrelated or older package. This procedure is for bundle-based projects, not NuGet-based custom connector projects.

**Bash (read-only local archive inspection; no Azure CLI equivalent):**
```bash
[ -z "$ZIP_PATH" ] && read -rp "Path to the complete ZIP from the affected deployment: " ZIP_PATH
python3 -c '
import json, sys, zipfile
with zipfile.ZipFile(sys.argv[1]) as archive:
    if archive.namelist().count("host.json") != 1:
        raise SystemExit("STOP: ZIP must contain exactly one root-level host.json.")
    host = json.loads(archive.read("host.json").decode("utf-8-sig"))
    print(json.dumps(host.get("extensionBundle"), indent=2))
' "$ZIP_PATH"
```

| If you see... | Meaning | Next step |
|---|---|---|
| ID `Microsoft.Azure.Functions.ExtensionBundle.Workflows` and a fixed version or narrow interval corresponding to the missing version in Step 3 | The artifact corroborates the unavailable pin | [B.2](#b2) |
| The documented broad range `[1.*, 2.0.0)` is already set | The artifact doesn't show the pin this repair addresses | [Resolution E](#resolution-e); preserve the unavailable version and startup error |
| No bundle declaration, another bundle ID, an unrecognized range, unreadable archive, or unconfirmed artifact provenance | The bundle-based repair isn't established | [Resolution E](#resolution-e) |

### B.2

> **⚠️ WRITE OPERATION — requires customer approval before executing**

> **TIP:** This block creates a new local deployment ZIP; it doesn't deploy to Azure. An AI agent must obtain approval before modifying the artifact. The original ZIP remains unchanged.

The script changes only the workflow bundle version to the documented range `[1.*, 2.0.0)`. Test the resulting artifact through your existing release checks before production deployment. It retains all other archive entries and refuses to package `local.settings.json`.

**Bash (local ZIP modification; no Azure CLI equivalent):**
```bash
[ -z "$ZIP_PATH" ] && read -rp "Path to the complete ZIP from the affected deployment: " ZIP_PATH
python3 -c '
import json, pathlib, sys, zipfile
source = pathlib.Path(sys.argv[1])
target = source.with_name(source.stem + ".aegt-bundle-range.zip")
with zipfile.ZipFile(source) as incoming:
    names = incoming.namelist()
    if len(names) != len(set(names)) or names.count("host.json") != 1:
        raise SystemExit("STOP: ambiguous archive or missing root-level host.json.")
    if any(n.replace("\\", "/").split("/")[-1].lower() == "local.settings.json" for n in names):
        raise SystemExit("STOP: archive contains local.settings.json; use an approved clean release artifact.")
    host = json.loads(incoming.read("host.json").decode("utf-8-sig"))
    bundle = host.get("extensionBundle", {})
    if bundle.get("id") != "Microsoft.Azure.Functions.ExtensionBundle.Workflows":
        raise SystemExit("STOP: not a workflow extension bundle project.")
    print("Previous version:", bundle.get("version"))
    bundle["version"] = "[1.*, 2.0.0)"
    with zipfile.ZipFile(target, "x") as outgoing:
        for entry in incoming.infolist():
            content = (json.dumps(host, indent=2) + "\n").encode() if entry.filename == "host.json" else incoming.read(entry)
            outgoing.writestr(entry, content)
print("Created:", target)
' "$ZIP_PATH"
```

If the output file already exists, stop and inspect its provenance rather than overwriting it. Record the original declaration for rollback.

### B.3

> **⚠️ WRITE OPERATION — requires customer approval before executing**

> **TIP:** An AI agent must get explicit approval before deploying. ZIP deployment replaces app content and can restart all workflows in the selected app or slot. Use this direct deployment command only if ZIP deployment is your established release method. Otherwise, release the corrected complete artifact through your existing approved deployment process.

The command deploys the complete ZIP created in B.2 to the selected app or slot, replacing its deployed content with the bundle-range correction.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
[ -z "$ZIP_PATH" ] && read -rp "Path to the original complete ZIP used in B.2: " ZIP_PATH
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")
PATCHED_ZIP=$(python3 -c 'import pathlib,sys; p=pathlib.Path(sys.argv[1]); print(p.with_name(p.stem + ".aegt-bundle-range.zip"))' "$ZIP_PATH")
if [ -f "$PATCHED_ZIP" ]; then
  az webapp deployment source config-zip --subscription "$SUBSCRIPTION" \
    --resource-group "$RG" --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" \
    --src "$PATCHED_ZIP" --output none
else
  printf 'STOP: patched ZIP not found. Complete B.2 first.\n'
fi
```

### B.4

Rerun [Step 3](#step-3) with a new post-change window and complete [Step 6](#step-6). Confirm that bundle-loading errors disappear and eligible workflows progress. If startup still fails, use [Resolution E](#resolution-e). Don't pin another version based only on a community workaround.

A rollback is another content deployment requiring separate approval. Don't redeploy the original unavailable pin without support guidance.

---

## Resolution C

**Root cause:** Step 3 captured an actual out-of-memory failure or a memory-pressure recycle. This error proves memory-related failure, but it doesn't distinguish insufficient capacity from an app leak, a large payload, excessive concurrency, another app on the plan, or a runtime defect.

### C.1

Rerun the plan and metric commands in [Step 5](#step-5), keeping the original incident window. Record the SKU, capacity, number of sites, and the timing of the failure. A plan average or maximum isn't an individual process's memory working set. Don't restart before saving the logs and instance IDs.

| If you see... | Meaning | Next step |
|---|---|---|
| Confirmed OOM or memory-pressure recycle and current SKU WS1 or WS2 | A one-tier scale-up is available as a capacity mitigation | [C.2](#c2), after reviewing impact on every app sharing the plan |
| Current SKU WS3, another hosting model, missing plan access, or no confirmed OOM/recycle | This scale-up path can't safely fix the problem | [Resolution E](#resolution-e) |

### C.2

> **⚠️ WRITE OPERATION — requires customer approval before executing**

> **TIP:** An AI agent must get explicit approval before scaling. This change affects the shared plan and can recycle workers for every app and slot on it. It reduces capacity pressure; it doesn't prove or fix a memory leak.

The block scales WS1 to WS2 or WS2 to WS3 and explicitly keeps the current worker count. It refuses to scale down or silently reset capacity.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
PLAN_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" --query serverFarmId --output tsv)
if [ -n "$PLAN_ID" ]; then
  PLAN_JSON=$(az appservice plan show --subscription "$SUBSCRIPTION" \
    --ids "$PLAN_ID" --output json) &&
  OLD_SKU=$(printf '%s' "$PLAN_JSON" | jq -r '.sku.name') &&
  OLD_CAPACITY=$(printf '%s' "$PLAN_JSON" | jq -r '.sku.capacity') &&
  {
    TARGET_SKU=""
    case "$OLD_SKU" in
      WS1) TARGET_SKU="WS2" ;;
      WS2) TARGET_SKU="WS3" ;;
      *) printf 'STOP: this guide cannot scale SKU %s upward.\n' "$OLD_SKU" ;;
    esac
    if [ -n "$TARGET_SKU" ] && [[ "$OLD_CAPACITY" =~ ^[1-9][0-9]*$ ]]; then
      printf 'Plan: %s\nOld SKU: %s\nNew SKU: %s\nPreserved capacity: %s\n' \
        "$PLAN_ID" "$OLD_SKU" "$TARGET_SKU" "$OLD_CAPACITY"
      az appservice plan update --subscription "$SUBSCRIPTION" --ids "$PLAN_ID" \
        --sku "$TARGET_SKU" --number-of-workers "$OLD_CAPACITY" \
        --query "{id:id,sku:sku}" --output json
    else
      printf 'No scale change made: unsupported SKU or invalid capacity.\n'
    fi
  }
fi
```

### C.3

Rerun [Step 5](#step-5) to verify the new SKU and unchanged capacity. Clear the cached incident times, then rerun [Step 3](#step-3), the memory query in [Step 5](#step-5), and [Step 6](#step-6) for the post-change window.

Confirm both workflow progress and absence of new OOM/recycle events under representative load. If the fault returns, use [Resolution E](#resolution-e) to get app- and instance-level investigation rather than repeatedly scaling or restarting.

Keep the old SKU and capacity. A scale-down rollback is a separate approved operation and can recreate the exhaustion; don't perform it while pressure continues. Don't apply blanket trigger concurrency, runtime-scale-monitoring, 32-bit worker, or undocumented address-space changes without evidence for that specific setting.

---

## Resolution D

**Root cause:** You set `alwaysOn` to false, which creates an idle-unloading risk for background processing. This risk exists when you explicitly set `alwaysOn` to false. This risk isn't proof that idle behavior caused every missed trigger. This risk is a configuration correction.

### D.1

> **⚠️ WRITE OPERATION — requires customer approval before executing**

> **TIP:** An AI agent must get explicit approval before changing configuration. This change can restart the selected app or slot. It doesn't replay missed schedules, enable a disabled workflow, or repair a host collision, OOM, storage fault, or missing bundle.

The command enables Always On on the selected app or slot by setting `alwaysOn` to `true`. This change reduces the idle-unloading risk for background processing.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")

az webapp config set --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" --always-on true \
  --query "{alwaysOn:alwaysOn}" --output json
```

### D.2

Rerun [Step 4](#step-4); `alwaysOn` must be `true`. Complete [Step 6](#step-6), including an observation period without requests to the app's public endpoint, and query post-change logs with [Step 3](#step-3).

If trigger checks still stop, use [Resolution E](#resolution-e). Don't enable runtime scale monitoring or raise worker limits solely because the corresponding value is false or null. Establish the hosting model, trigger implementation, and supported scale behavior before making those changes.

The previous value was false. Restoring it requires separate approval and reintroduces the idle-unloading risk. It's not a recovery action for persistent instability.

---

## Resolution E

**Root cause:** A platform incident is reported, or the available evidence doesn't safely identify a repair in this guide. A running site, an empty query, or a restart that helps briefly doesn't establish a root cause.

### E.1

**Check the current resource health without modifying the app.**

**Azure CLI (read-only):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")
SITE_ID=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" --query id --output tsv)
if [ -n "$SITE_ID" ]; then
  az rest --subscription "$SUBSCRIPTION" --method get \
    --url "$SITE_ID/providers/Microsoft.ResourceHealth/availabilityStatuses/current?api-version=2025-05-01" \
    --output json
fi
```

| If you see... | Meaning | Next step |
|---|---|---|
| `Unavailable` or `Degraded` with a platform-initiated reason overlapping the incident | Resource Health supports a platform explanation | Correlate with [Step 2](#step-2), record event IDs, and follow published recovery instructions |
| `Available` | The resource's current platform health is available, not necessarily its workflow runtime | Continue to [E.2](#e2); don't discard the earlier incident evidence |
| `Unknown`, no result, a slot unsupported by Resource Health, or request failure | Platform health remains unproven | Check the parent app's **Resource health** and subscription **Service Health** in the portal; continue to [E.2](#e2) |

### E.2

**Check control-plane changes on the selected app or slot, parent app, and hosting plan during the incident.**

The command discovers the selected target and its plan, then queries each distinct resource's Activity Log for the same UTC window. Each output is labeled with its resource ID; a slot query alone doesn't cover parent-app or shared-plan changes.

**Azure CLI (read-only):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
[ -z "$SLOT" ] && read -rp "Slot name, or production: " SLOT
[ -z "$START_TIME" ] && read -rp "Incident window start UTC (YYYY-MM-DDTHH:MM:SSZ): " START_TIME
[ -z "$END_TIME" ] && read -rp "Incident window end UTC (YYYY-MM-DDTHH:MM:SSZ): " END_TIME
SLOT_ARGS=()
[ "$SLOT" != "production" ] && SLOT_ARGS=(--slot "$SLOT")
TARGET_JSON=$(az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" "${SLOT_ARGS[@]}" --query "{id:id,plan:serverFarmId}" --output json) &&
SITE_ID=$(printf '%s' "$TARGET_JSON" | jq -r '.id // empty') &&
PLAN_ID=$(printf '%s' "$TARGET_JSON" | jq -r '.plan // empty') &&
if [ -n "$SITE_ID" ]; then
  PARENT_SITE_ID="${SITE_ID%%/slots/*}"
  ACTIVITY_IDS=("$SITE_ID")
  [ "$PARENT_SITE_ID" != "$SITE_ID" ] && ACTIVITY_IDS+=("$PARENT_SITE_ID")
  if [ -n "$PLAN_ID" ]; then
    ACTIVITY_IDS+=("$PLAN_ID")
  else
    printf 'WARNING: plan ID unavailable; plan Activity Log evidence is missing.\n'
  fi
  for ACTIVITY_ID in "${ACTIVITY_IDS[@]}"; do
    printf '\nActivity Log scope: %s\n' "$ACTIVITY_ID"
    az monitor activity-log list --subscription "$SUBSCRIPTION" \
      --resource-id "$ACTIVITY_ID" --start-time "$START_TIME" --end-time "$END_TIME" \
      --max-events 200 \
      --query "[].{resource:resourceId,time:eventTimestamp,operation:operationName.value,status:status.value,correlation:correlationId}" \
      --output json
  done
else
  printf 'STOP: target ID unavailable; correct the target or access and retry.\n'
fi
```

| If you see... | Meaning | Next step |
|---|---|---|
| A stop, restart, configuration change, deployment, or plan scale operation at the incident time | An app-, slot-, or plan-level control-plane action might explain timing, but correlation isn't proof | Review the resource ID, correlation ID, and change record. Don't start an intentionally stopped app without approval |
| No matching entries in all successfully queried scopes | Runtime recycles, package changes, and dependency faults aren't all captured by these queries | Collect the evidence listed in the next section |
| Exactly 200 entries in any scope, missing plan ID, incomplete scope, or failed query | The record might be incomplete | Use smaller time windows for capped results; correct target or plan access and rerun this block for missing scopes. If still blocked, report the gap with the following evidence |

Open an Azure support request if the issue persists or the cause remains unproven. Include:

- The selected app and slot resource IDs, region, plan SKU and capacity, and incident times in UTC.
- Affected workflow names, trigger names, expected occurrences, actual run IDs, and whether stateful or stateless.
- Sanitized Step 3 error messages with timestamps and role/instance IDs; report missing telemetry explicitly.
- Plan memory samples and known co-hosted apps; request app- and instance-level memory analysis when attribution is missing. For recurring OOM, use **Diagnose and solve problems** to collect the relevant memory investigation data through an approved collection process.
- Host collision text and old/new explicit host IDs, or the requested bundle version and approved artifact's bundle declaration.
- Resource Health and Service Health event IDs, Activity Log correlation IDs, and the exact effect and time of any changes already made.

For storage or private-network errors, follow [Troubleshoot Logic App Standard connectivity to storage private endpoints](/troubleshoot/azure/logic-apps/troubleshoot-storage-private-endpoints). For connector-side failures without host errors, investigate that connector rather than changing the Standard runtime.

Don't repeatedly restart, cancel, replay, or resubmit workflows while the cause is unknown. A regional failover, workflow replay, configuration rollback, or emergency restart requires a separate approved recovery plan that accounts for duplicate processing.

### E.3

After Azure reports mitigation, repeat [Step 2](#step-2) and [E.1](#e1), then complete [Step 6](#step-6). Query a fresh post-mitigation window in [Step 3](#step-3). A resolved incident notice alone doesn't prove that your backlog is clear.

Reconcile missed schedules and eligible source events separately. Don't assume that missed recurrence occurrences are automatically replayed.

---

## Related articles

- [Edit app and host settings for Standard logic apps](/azure/logic-apps/edit-app-settings-host-settings)
- [Host ID considerations for the Azure Functions runtime](/azure/azure-functions/storage-considerations#host-id-considerations)
- [View workflow status and run history](/azure/logic-apps/view-workflow-status-run-history)
- [Limits and configuration for Azure Logic Apps](/azure/logic-apps/logic-apps-limits-and-config)
- [Azure Service Health overview](/azure/service-health/overview)
