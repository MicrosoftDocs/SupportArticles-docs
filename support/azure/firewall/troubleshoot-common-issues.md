---
title: Troubleshoot common Azure Firewall issues
description: Troubleshoot common Azure Firewall issues, including failed updates, Failed state, denied traffic, dropped connections, SNAT, routing, and missing logs. Learn how to fix them.
ms.service: azure-firewall
ms.topic: troubleshooting
ms.date: 12/01/2026
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: msrini, duau
ai-usage: ai-assisted
---

# Troubleshoot common Azure Firewall issues

## Summary

This article helps you troubleshoot common Azure Firewall issues that you might experience when you deploy, update, or operate [Azure Firewall](/azure/firewall/overview). Each section describes a symptom, how to find the cause, and how to resolve it so that you can restore firewall traffic quickly.

| Symptom | Section |
|---|---|
| An update to a firewall or firewall policy fails | [Firewall or firewall policy update fails](#firewall-or-firewall-policy-update-fails) |
| The firewall or firewall policy shows a **Failed** provisioning state | [Firewall or firewall policy is in a Failed state](#firewall-or-firewall-policy-is-in-a-failed-state) |
| Azure Resource Manager (ARM) template, Bicep, or Terraform deployments fail with conflict or throttling errors | [Infrastructure-as-code deployments fail](#infrastructure-as-code-deployments-fail) |
| Traffic is denied unexpectedly | [Traffic is denied unexpectedly](#traffic-is-denied-unexpectedly) |
| Connections drop intermittently or are slow | [Connections drop intermittently or are slow](#connections-drop-intermittently-or-are-slow) |
| Traffic bypasses the firewall or return traffic is dropped | [Traffic bypasses the firewall or routing is asymmetric](#traffic-bypasses-the-firewall-or-routing-is-asymmetric) |
| Connections drop or outbound IP addresses change after a configuration change | [Connections drop or outbound IP addresses change after a change](#connections-drop-or-outbound-ip-addresses-change-after-a-change) |
| An external partner or service blocks traffic from the firewall | [Destinations see an unexpected source IP address](#destinations-see-an-unexpected-source-ip-address) |
| Microsoft services such as Microsoft Entra ID, Microsoft 365, or Microsoft Intune don't work through the firewall | [Microsoft services are blocked](#microsoft-services-are-blocked) |
| Firewall logs are missing or in an unexpected table | [Firewall logs are missing](#firewall-logs-are-missing) |

For known platform issues and limitations, see [Azure Firewall known issues and limitations](firewall-known-issues.md).

## Firewall or firewall policy update fails

The following sections describe common Azure Firewall issues, their symptoms, and how to resolve them.

### Symptoms

An update to a firewall, firewall policy, rule collection group, or IP Group fails in the Azure portal, Azure CLI, Azure PowerShell, or a template deployment. Azure PowerShell might return `Long running operation failed with status 'Failed'`. The specific error code is recorded in the activity log.

### Resolution

Follow these steps to troubleshoot and resolve the issue.

**Step 1: Find the error code and correlation ID**

Every operation in the [Azure activity log](/azure/azure-monitor/fundamentals/activity-log) has an error code, an error message, and a **correlation ID** that identifies the operation. Use the error code to decide the next step, and keep the correlation ID in case you need to open a support request.

Follow these steps to find the error code and correlation ID in the [Azure portal](https://portal.azure.com):

1. In the Azure portal, go to the firewall or firewall policy, and then select **Activity log**.
1. Set **Timespan** to include the time of the failure. To show only failed operations, select **Add filter**, select **Event severity**, and then select **Error**.
1. Select the failed operation, such as **Create or Update Azure Firewall** or **Create or Update Firewall Policy**.
1. On the **Summary** tab, review the error message.
1. Select the **JSON** tab. Find the `correlationId` value and the `statusMessage` property, which contains the error code and message.

To find them by using Azure PowerShell or Azure CLI, replace `<resource-id>` in the following commands with the resource ID of the firewall or firewall policy. To find the resource ID, open the resource in the Azure portal and select **JSON View** on the **Overview** page.

### [Azure PowerShell](#tab/azure-powershell)

Run the following command to get the activity log for the specified resource.

```azurepowershell
Get-AzActivityLog -ResourceId "<resource-id>" -StartTime (Get-Date).AddDays(-1) -Status Failed |
    Select-Object EventTimestamp, OperationName, CorrelationId
```

To see the full error for an operation, run the following command, and review the `Properties` value in the output.

```azurepowershell
Get-AzActivityLog -CorrelationId "<correlation-id>" -Status Failed | Format-List
```

### [Azure CLI](#tab/azure-cli)

Run the following command to get the activity log for the specified resource.

```azurecli
az monitor activity-log list --resource-id "<resource-id>" --offset 1d --status Failed \
    --query "[].{time:eventTimestamp, operation:operationName.localizedValue, correlationId:correlationId}" \
    --output table
```

To see the full error for an operation, run the following command, and review the `properties.statusMessage` value.

```azurecli
az monitor activity-log list --correlation-id "<correlation-id>" --status Failed
```

---

**Step 2: Resolve the error**

Use the following table to decide the next step.

| Error code or message | What it usually means | What to do |
|---|---|---|
| `InternalServerError` or "An error occurred" | A transient or platform-side failure | Check [Azure Service Health](/azure/service-health/overview) and [Resource Health](/azure/service-health/resource-health-overview) for an active incident. If there's no incident, wait 15 to 30 minutes and retry again. |
| `FirewallPolicyUpdateFailed` with "faulted referenced firewalls" | A firewall that's associated with the policy is in a **Failed** state | Recover each associated firewall first, and then retry the policy update. For more information, see [Firewall or firewall policy is in a Failed state](#firewall-or-firewall-policy-is-in-a-failed-state). |
| `AnotherOperationInProgress` or "HTTP 409 (Conflict)" | Another update to the same firewall, policy, rule collection group, or IP Group is still running | Wait for the running operation to finish, and then retry. For more information, see [Infrastructure-as-code deployments fail](#infrastructure-as-code-deployments-fail). |
| `RequestDisallowedByPolicy` | An Azure Policy assignment denied the change | Review the assignment that's named in the error with its owner, or request an exemption. |
| `ScopeLocked` | A resource lock blocks the change | Remove or adjust the lock on the firewall, policy, virtual network, or resource group. |
| `AuthorizationFailed` or `LinkedAuthorizationFailed` | The caller lacks permission on the firewall or on a linked resource, such as a public IP address, IP Group, or parent policy | Grant the required permissions. For more information, see [Roles and permissions for Azure Firewall](/azure/firewall/roles-permissions). |

For other error codes, see [Troubleshoot common Azure deployment errors](/azure/azure-resource-manager/troubleshooting/common-deployment-errors).

**Step 3: Open a support request if the error persists**

If the retry fails with the same error, or the resource is still **Failed** after about an hour, [open a support request](https://portal.azure.com/#view/Microsoft_Azure_Support/HelpAndSupportBlade/~/overview). In the description, include the following details:

- The correlation ID from step 1.
- The time of the failed operation, in Coordinated Universal Time (UTC).
- The error code and the full error message.
- The resource ID of the firewall or firewall policy.

## Firewall or firewall policy is in a "Failed" state

### Symptoms

The firewall or firewall policy shows a provisioning state of **Failed**. Later updates to the firewall, or to a policy that the firewall uses, also fail.

### Cause

The last configuration update didn't complete on every backend instance. The firewall continues to process traffic, but its configuration might be inconsistent. A policy update fails while any firewall that references the policy is **Failed**.

### Resolution

To return the resources to the **Succeeded** state, reapply their current configuration without changes. Azure then retries the configuration on every backend instance.

> [!IMPORTANT]
> Always retrieve the current configuration (`Get`) immediately before you reapply it (`Set` or `Update`). Running a `Set` command without a current `Get`, or with an outdated version of Azure PowerShell or the Azure CLI, can overwrite settings with default values. Update to the latest version before you start.

**Step 1: Check for a service incident**

Check [Azure Service Health](/azure/service-health/overview) for an active incident in the region of the firewall. If there's an incident, wait until it's mitigated. Reapplying the configuration during an incident usually fails again.

**Step 2: Find the resources that aren't in the Succeeded state**

A firewall policy update fails while any firewall that uses the policy is **Failed**, so check all the related resources, not only the one that shows the error.

In the Azure portal, open [Azure Resource Graph Explorer](https://portal.azure.com/#view/HubsExtension/ArgQueryBlade), and run the following query. It lists the firewalls, firewall policies, rule collection groups, IP Groups, and virtual hubs that aren't in the **Succeeded** state in the subscriptions that you can access.

```kusto
resources
| where type in~ ("microsoft.network/azurefirewalls", "microsoft.network/firewallpolicies", "microsoft.network/firewallpolicies/rulecollectiongroups", "microsoft.network/ipgroups", "microsoft.network/virtualhubs")
| extend provisioningState = tostring(properties.provisioningState)
| where provisioningState !~ "Succeeded"
| project name, type, provisioningState, resourceGroup, subscriptionId
```

Depending on the results, do the following:

- **Failed**: Recover the resource in step 3.
- **Updating** or **Deleting**: An operation is still running. Wait for it to finish, and then run the query again before you continue.

To list the firewalls that use a specific policy, or to check the rule collection groups of a policy directly, run the following Azure CLI commands:

```azurecli
az network firewall policy show --name "<policy-name>" --resource-group "<resource-group>" --query "firewalls[].id" --output tsv

az network firewall policy rule-collection-group list --policy-name "<policy-name>" --resource-group "<resource-group>" \
    --query "[].{name:name, provisioningState:provisioningState}" --output table
```

**Step 3: Reapply the configuration in order**

Recover the resources in the following order. Run each command only for the resources that step 2 shows as **Failed**, and wait for each command to finish before you run the next one.

1. The secured virtual hub, if the firewall is deployed in Azure Virtual wide-area network (WAN).
1. The firewall.
1. The IP Groups that the policy uses.
1. The firewall policy. If the policy inherits from a parent policy, recover the parent policy first.
1. The rule collection groups of the policy.

### [Azure PowerShell](#tab/azure-powershell)

Run the following commands. Replace the placeholders that are in angle brackets (`<` `>`) with the names of your resources.

```azurepowershell
# 1. Secured virtual hub (Virtual WAN resources use Update, not Set)
Get-AzVirtualHub -Name "<hub-name>" -ResourceGroupName "<resource-group>" | Update-AzVirtualHub

# 2. Firewall
Get-AzFirewall -Name "<firewall-name>" -ResourceGroupName "<resource-group>" | Set-AzFirewall

# 3. IP Group (repeat for each IP Group that's in a Failed state)
$ipGroup = Get-AzIpGroup -Name "<ip-group-name>" -ResourceGroupName "<resource-group>"
Set-AzIpGroup -IpGroup $ipGroup

# 4. Firewall policy
Get-AzFirewallPolicy -Name "<policy-name>" -ResourceGroupName "<resource-group>" | Set-AzFirewallPolicy

# 5. Rule collection group (repeat for each rule collection group that's in a Failed state)
$rcg = Get-AzFirewallPolicyRuleCollectionGroup -Name "<rule-collection-group-name>" `
    -AzureFirewallPolicyName "<policy-name>" -ResourceGroupName "<resource-group>"
Set-AzFirewallPolicyRuleCollectionGroup -Name $rcg.Name -FirewallPolicyName "<policy-name>" `
    -ResourceGroupName "<resource-group>" -Priority $rcg.Properties.Priority `
    -RuleCollection $rcg.Properties.RuleCollection
```

### [Azure CLI](#tab/azure-cli)

The `az network firewall` commands use the `azure-firewall` extension. The Azure CLI prompts you to install it the first time that you run one of these commands. Replace the placeholders that are in angle brackets (`<` `>`) with the names of your resources.

```azurecli
# 1. Secured virtual hub
az network vhub update --name "<hub-name>" --resource-group "<resource-group>"

# 2. Firewall
az network firewall update --name "<firewall-name>" --resource-group "<resource-group>"

# 3. IP Group (repeat for each IP Group that's in a Failed state)
az network ip-group update --name "<ip-group-name>" --resource-group "<resource-group>"

# 4. Firewall policy
az network firewall policy update --name "<policy-name>" --resource-group "<resource-group>"

# 5. Rule collection group (repeat for each rule collection group that's in a Failed state)
az network firewall policy rule-collection-group update --name "<rule-collection-group-name>" \
    --policy-name "<policy-name>" --resource-group "<resource-group>"
```

---

**Step 4: Verify the provisioning state**

Run the Resource Graph query from step 2 again, and check the provisioning state of each resource that you recovered using the following guidelines:

- If the query returns no results, all the resources are in the **Succeeded** state, and you can resume updates.
- If a resource is still **Updating**, wait for the operation to finish, and then run the query again. Don't start other updates to the firewall, policy, or IP Groups until every resource is **Succeeded**.
- If a resource is still **Failed** after a command that completes without an error, [open a support request](https://portal.azure.com/#view/Microsoft_Azure_Support/HelpAndSupportBlade/~/overview). Include the information that's listed in step 3.

For more information about provisioning states, see [Troubleshoot Azure Microsoft.Network failed provisioning state](/azure/networking/troubleshoot-failed-state).

## Infrastructure-as-code deployments fail

### Symptoms

ARM template, Bicep, or Terraform deployments that change firewall policies, rule collection groups, or IP Groups fail with conflict (**HTTP 409**) or throttling (**HTTP 429**) errors, or leave resources in a **Failed** state.

### Cause

Changes to a firewall policy and its rule collection groups are applied to every associated firewall. When several updates to the rule collection groups of the same policy run in parallel, or when a deployment starts while another operation on the same resource is still running, the updates can conflict.

### Resolution

When deploying firewall policies, rule collection groups, or IP Groups using infrastructure-as-code, follow these guidelines to avoid conflicts and throttling errors:

- Deploy the rule collection groups of a policy one at a time:
  - **ARM templates** - Use a `copy` loop that has `"mode": "serial"` and `"batchSize": 1`, or chain the resources by using `dependsOn`. For more information, see [Resource iteration in ARM templates](/azure/azure-resource-manager/templates/copy-resources).
  - **Bicep** - Add the `@batchSize(1)` decorator to the loop, or use explicit `dependsOn`. For more information, see [Iterative loops in Bicep](/azure/azure-resource-manager/bicep/loops).
  - **Terraform** - Add `depends_on` between `azurerm_firewall_policy_rule_collection_group` resources.
- Azure Firewall supports updating up to 20 IP Groups in parallel, including alongside firewall or firewall policy updates. Check each IP Group's provisioning state independently. For supported combinations, see [Parallel IP Group updates](/azure/firewall/ip-groups#parallel-ip-group-updates).
- Retry **HTTP 409** and **HTTP 429** errors after a back-off delay instead of starting another deployment in parallel.
- ARM and Bicep deployments are in incremental mode and don't delete rule collection groups that you remove from a template. Delete them explicitly, or review the [deployment mode](/azure/azure-resource-manager/templates/deployment-modes).

## Traffic is denied unexpectedly

### Symptoms

An application, a new destination, or a migrated workload can't connect through the firewall, even though you expect a rule to allow the traffic.

### Resolution

Follow these steps to troubleshoot unexpected traffic denial:

1. Confirm that the traffic reaches the firewall. Check the [effective routes](/azure/virtual-network/diagnose-network-routing-problem) or use [Network Watcher next hop](/azure/network-watcher/next-hop-overview) on the source virtual machine. The firewall doesn't log traffic that doesn't reach it.
1. Find out which log format the firewall uses. In the Azure portal, go to the firewall, select **Diagnostic settings**, and then select **Edit setting** for each setting that sends logs to a Log Analytics workspace. Check the **Destination table** option:
   - **Resource specific** - The logs are in the structured `AZFW*` tables. Use the query in [Query structured logs](#query-structured-logs).
   - **Azure diagnostics** - The logs are in the legacy `AzureDiagnostics` table. Use the query in [Query legacy Azure diagnostics logs](#query-legacy-azure-diagnostics-logs).

   If the firewall has settings of both types, you can use either query. If no diagnostic setting sends logs to a Log Analytics workspace, the logs aren't available for querying. See [Firewall logs are missing](#firewall-logs-are-missing).
1. In the Azure portal, go to the firewall, select **Logs**, and run the matching query that follows. Before you run it, replace the values in the first lines, which are described in the following table.

   | Line | What to enter |
   |---|---|
   | `startTime`, `endTime` | The start and end of the period when the problem occurred, in UTC. Keep the window short, such as 30 minutes, so that the results are easy to review. Log timestamps are in UTC, not your local time zone. |
   | `firewallName` | The name of the firewall, which limits the results to that firewall if the workspace receives logs from several firewalls. |
   | `sourceIp` | The private IP address of the client that can't connect. For inbound traffic through a DNAT rule, enter the public IP address of the external client. |

1. Interpret the result. See [Interpret the results](#interpret-the-results).

#### Query structured logs

This query searches all the structured rule tables at the same time. The `isfuzzy=true` setting lets the query run even if some tables don't exist in the workspace, for example because Intrusion Detection and Prevention System (IDPS) isn't enabled. Run the following query after replacing the placeholder values.

```kusto
let startTime = datetime(2026-11-30T10:00:00Z);
let endTime = datetime(2026-11-30T10:30:00Z);
let firewallName = "<firewall-name>";
let sourceIp = "<source-ip-address>";
union isfuzzy=true AZFWNetworkRule, AZFWApplicationRule, AZFWNatRule, AZFWThreatIntel, AZFWIdpsSignature
| where TimeGenerated between (startTime .. endTime)
| where _ResourceId endswith strcat("/azurefirewalls/", firewallName)
| where SourceIp == sourceIp
| project TimeGenerated, Type, SourceIp, DestinationIp, DestinationPort, Fqdn, Protocol, Action, ActionReason, Policy, RuleCollectionGroup, RuleCollection, Rule
| order by TimeGenerated asc
```

Each line of the query does the following.

| Line | Purpose |
|---|---|
| `union isfuzzy=true ...` | Combines the network rule, application rule, DNAT rule, threat intelligence, and IDPS tables. The `Type` column in the results shows which table each row comes from. |
| `where TimeGenerated between ...` | Keeps only the entries in the time window. |
| `where _ResourceId endswith ...` | Keeps only the entries from the specified firewall. |
| `where SourceIp == sourceIp` | Keeps only the traffic from the client. To search by destination instead, replace this line with `where DestinationIp == "<destination-ip-address>" or Fqdn has "<destination-fqdn>"`. |
| `project ...` | Shows the columns that identify the flow, the action, and the rule that matched. Columns that don't apply to a table are empty. |
| `order by TimeGenerated asc` | Sorts the entries from oldest to newest. |

#### Query legacy Azure diagnostics logs

In the legacy format, each entry is stored as a text message in the `msg_s` column, for example `TCP request from 10.1.0.4:52345 to 13.107.21.200:443. Action: Deny.` The `OperationName` column shows the type of entry, such as `AzureFirewallNetworkRuleLog`, `AzureFirewallApplicationRuleLog`, `AzureFirewallNatRuleLog`, `AzureFirewallThreatIntelLog`, or `AzureFirewallIDSLog`.

Run the following query after replacing the placeholder values with your own.

```kusto
let startTime = datetime(2026-11-30T10:00:00Z);
let endTime = datetime(2026-11-30T10:30:00Z);
let firewallName = "<firewall-name>";
let sourceIp = "<source-ip-address>";
AzureDiagnostics
| where TimeGenerated between (startTime .. endTime)
| where ResourceType == "AZUREFIREWALLS" and Resource =~ firewallName
| where Category in ("AzureFirewallNetworkRule", "AzureFirewallApplicationRule")
| where msg_s contains strcat("from ", sourceIp, ":")
| project TimeGenerated, OperationName, msg_s
| order by TimeGenerated asc
```

Each line of the query does the following.

| Line | Purpose |
|---|---|
| `where TimeGenerated between ...` | Keeps only the entries in the time window. |
| `where ResourceType ... and Resource =~ ...` | Keeps only the entries from the specified firewall. |
| `where Category in (...)` | Keeps the network rule and application rule categories, which also contain the DNAT, threat intelligence, and IDPS entries. |
| `where msg_s contains strcat("from ", sourceIp, ":")` | Keeps only the traffic from the client. The `from` text and the trailing colon make sure that, for example, `10.1.0.4` doesn't also match `10.1.0.40`. To search by destination instead, replace this line with `where msg_s contains "<destination-ip-address-or-fqdn>"`. |
| `project ...` | Shows the time, the type of entry, and the message, which contains the action and the matching rule collection and rule. |
| `order by TimeGenerated asc` | Sorts the entries from oldest to newest. |

#### Interpret the results

For entries from network rules and application rules, see the following guidelines:

- **The action is `Deny` and a rule name is shown** - The named rule matched. Adjust the rule, or add a higher-priority allow rule.
- **The action is `Deny` and the `ActionReason` column is `Default Action`** - No rule matched the traffic, so the firewall denied it by default. Add an allow rule. In the legacy format, the message contains `No rule matched. Proceeding with default action`.

For entries from threat intelligence (`AZFWThreatIntel` or `AzureFirewallThreatIntelLog`) and IDPS (`AZFWIdpsSignature` or `AzureFirewallIDSLog`), use the following guidelines to check the recorded action before you conclude that the feature blocked the traffic:

- **The action is `Deny` or `Drop`** - Threat intelligence or IDPS in **Alert and Deny** mode blocked the traffic. An allow rule doesn't resolve this block. If the traffic is legitimate, review the matched indicator or signature. For more information, see [Threat intelligence-based filtering](/azure/firewall/threat-intel) and [IDPS](/azure/firewall/premium-features#idps).
- **The action is `Alert`** - The feature only logged the traffic and didn't block it. Look for another entry that explains the block.

If the query returns no results, the traffic didn't reach the firewall, or the time window or IP address is wrong. Check step 1 again, and widen the time window.

Common causes include the following:

- **Rule processing order** - Azure Firewall processes Destination Network Address Translation (DNAT) rules, then network rules, then application rules, regardless of rule collection group priority. When a network rule matches, application rules aren't evaluated. For more information, see [Configure Azure Firewall rules](/azure/firewall/rule-processing).
- **Fully qualified domain names (FQDNs) in network rules without DNS proxy** - FQDN filtering in network rules requires a DNS proxy, and clients must use the firewall as their DNS server. For more information, see [Azure Firewall DNS settings](/azure/firewall/dns-details).
- **HTTPS clients that don't send Server Name Indication (SNI)** - Application rules for HTTPS rely on the SNI header. For more information, see [FQDN filtering](/azure/firewall/domain-filtering-overview).
- **New or changed Microsoft service endpoints** - For more information, see [Microsoft services are blocked](#microsoft-services-are-blocked).

## Connections drop intermittently or are slow

### Symptoms

Connections through the firewall reset, time out, or become slow at irregular intervals. Long-running database, remote desktop, or messaging sessions are especially affected.

### Resolution

Check the following causes in order:

1. **Idle timeout** - The default Transmission Control Protocol (TCP) idle timeout is four minutes for north-south traffic and a fixed five minutes for east-west traffic. Configure TCP keep-alives below the applicable timeout. For north-south traffic, you can request an extension to a maximum of 15 minutes through support; the east-west timeout can't be changed. For more information, see [TCP idle timeout behavior](/azure/firewall/tcp-session-behavior).
1. **Source Network Address Translation (SNAT) port exhaustion** - Check the **SNAT port utilization** metric. Each public IP address provides 2,496 SNAT ports per firewall instance. To add capacity, add public IP addresses. For a firewall in a virtual network, you can also [integrate a NAT gateway](/azure/firewall/integrate-with-nat-gateway). NAT gateway isn't supported for a firewall in a secured virtual hub.
1.  **Asymmetric routing** - If the return traffic doesn't pass through the same firewall, the firewall drops it. Check the routes in both directions. For more information, see [Traffic bypasses the firewall or routing is asymmetric](#traffic-bypasses-the-firewall-or-routing-is-asymmetric).
1.  **Scale-in and maintenance** - These events can interrupt long-running connections. During scale-in, TCP resets are sent during the final 45 seconds of the 90-second drain period, before the instance is recycled. Check the **Firewall health state** metric and [Resource Health](/azure/service-health/resource-health-overview). Consider [prescaling](/azure/firewall/prescaling) and [customer-controlled maintenance](/azure/firewall/customer-controlled-maintenance). For more information, see [TCP session behavior](/azure/firewall/tcp-session-behavior).
1.  **Load and latency** - Check the **Throughput** and **Latency Probe** metrics. For more information, see [Azure Firewall performance](/azure/firewall/firewall-performance).

If you open a support request, include the source and destination IP addresses and ports, the UTC times of the failures, whether keep-alives are configured, and packet captures that are taken at the same time at the source and destination. To capture information on the firewall itself, see [Packet capture on Azure Firewall](/azure/firewall/packet-capture).

## Traffic bypasses the firewall or routing is asymmetric

### Symptoms

Traffic between spokes, or between on-premises networks and spokes, doesn't appear in the firewall logs, or connections half-open and then reset.

### Resolution

Use the following guidelines to check the route tables in your hub-and-spoke network:

- **Spoke subnets** - Add a 0.0.0.0/0 route, and routes for other spokes if needed, that have the firewall's private IP address as the next hop (**Virtual appliance**). If on-premises traffic must pass through the firewall, disable gateway route propagation on the spoke route table.
- **GatewaySubnet** - Add a route for each spoke prefix that has the firewall's private IP address as the next hop. Without these routes, traffic from on-premises networks to the spokes bypasses the firewall or becomes asymmetric.
- **AzureFirewallSubnet** - You can associate a route table. Unless you use [forced tunneling](/azure/firewall/forced-tunneling) with a [management NIC](/azure/firewall/management-nic), the 0.0.0.0/0 route must have the next hop type **Internet**. If the subnet learns a default route through BGP, override it by using a 0.0.0.0/0 user-defined route that has the next hop type **Internet**.
- **Symmetry** - Traffic in both directions must pass through the same firewall.

To verify a route, use [effective routes](/azure/virtual-network/diagnose-network-routing-problem) or [Network Watcher next hop](/azure/network-watcher/next-hop-overview). For more patterns, see [Use Azure Firewall to route a multi-hub and spoke topology](/azure/firewall/firewall-multi-hub-spoke) and [Deploy and configure Azure Firewall in a hybrid network](/azure/firewall/tutorial-hybrid-portal-policy).

## Connections drop or outbound IP addresses change after a change

### Symptoms

Existing sessions drop, or external services see a different source IP address, after you change the firewall configuration.

### Resolution

Use the following table to plan changes.

| Change | Effect | Recommendation |
|---|---|---|
| Change a rule to deny previously allowed traffic. | Existing sessions that match the rule are dropped. | Make the change in a maintenance window. |
| Add a public IP address. | Outbound SNAT can use the new address. | Ask external partners to allow the new address before you add it. |
| Remove a public IP address | Connections that use the address stop working. | Remove the address from DNAT rules and partner allowlists first. |
| Stop and start the firewall, including to enable the management network interface card (NIC). | Traffic stops until the firewall is running again. The private IP address might change, and the start can fail in some cases. | Plan a maintenance window, and check these risks first. In [capacity-restricted regions](firewall-known-issues.md), you might not be able to start the firewall again. Start fails while private IP DNAT rules are configured, so remove them before you stop the firewall and re-create them after it starts. If the private IP address changes, update the user-defined routes that point to the firewall. For more information, see [Management NIC](/azure/firewall/management-nic). |
| Change the SKU by using the **Change SKU** feature. | There's no downtime if the firewall has four or fewer instances. | Scale down to four or fewer instances first. For more information, see [Change Azure Firewall SKU](/azure/firewall/change-sku). |
| Scale-in or platform maintenance. | Long-running connections can be interrupted. During scale-in, the instance stops accepting new connections and then sends TCP resets to active connections during the final 45 seconds of the 90-second drain period. | Use keep-alives and client retry logic, and consider [prescaling](/azure/firewall/prescaling). For details, see [TCP session behavior](/azure/firewall/tcp-session-behavior). |
| Switch IDPS or threat intelligence to **Alert and Deny**. | Traffic that matches a signature or indicator is blocked. | Review the alerts in **Alert** mode first. |

## Destinations see an unexpected source IP address

### Symptoms

An external partner, software as a service (SaaS), or private destination rejects traffic from the firewall because the source IP address isn't on its allowlist.

### Resolution

The source IP address that a destination sees depends on the destination and on which type of rule allows the traffic. See the following guidance:

- **Internet destinations** - Azure Firewall SNATs outbound traffic to one of its public IP addresses. If the firewall has multiple addresses, it randomly selects one, so partners must allow every address. To allow a single range instead, create the addresses from a [public IP address prefix](/azure/virtual-network/ip-services/public-ip-address-prefix). For a firewall in a virtual network that has a NAT gateway associated with `AzureFirewallSubnet`, outbound traffic uses the NAT gateway's public IP addresses instead. NAT gateway isn't supported for a firewall in a secured virtual hub.
- **Private destinations, traffic allowed by network rules** - By default, Azure Firewall doesn't SNAT traffic to Internet Assigned Numbers Authority (IANA) Request for Comments (RFC) 1918 or RFC 6598 ranges, so the destination sees the original source IP address. For destinations in other ranges that your organization uses privately, such as public IP ranges, it uses SNAT to connect to a firewall instance's private IP address in `AzureFirewallSubnet`. To change which ranges use SNAT, see [SNAT private IP address ranges](/azure/firewall/snat-private-range).
- **Any destination, traffic allowed by application rules** - Application rules always use SNAT to send the traffic through a transparent proxy, regardless of the destination IP address. Private destinations see a firewall instance's private IP address in `AzureFirewallSubnet`, so allow the whole subnet range.
- **Traffic that matches a DNAT rule that has any (`*`) as the source** - An implicit network rule matches traffic between virtual networks and always uses SNAT to send it. For more information, see [Azure Firewall known issues and limitations](firewall-known-issues.md).

SNAT capacity is 2,496 ports per public IP address per firewall instance. SNAT port usage doesn't trigger scale-out. Monitor the **SNAT port utilization** metric, and add public IP addresses before you run out. For a firewall in a virtual network, you can also use a NAT gateway. For zone-redundant firewalls, see [Scale SNAT ports with zone redundancy](/azure/firewall/integrate-with-nat-gateway-v2).

## Microsoft services are blocked

### Symptoms

Sign-in, device management, Microsoft 365, or Azure Monitor agents fail for clients behind the firewall.

### Resolution

See the following guidance:

- Use [service tags](/azure/firewall/service-tags) in network rules for Azure services, such as `AzureActiveDirectory` or `AzureMonitor`. Service tags update automatically when Microsoft changes the addresses.
- Use [FQDN tags](/azure/firewall/fqdn-tags) in application rules where one exists, such as `WindowsUpdate`.
- For services that publish their own endpoint lists, follow the authoritative list:
  - [Microsoft 365 URLs and IP address ranges](/microsoft-365/enterprise/urls-and-ip-address-ranges). See also [Use Azure Firewall to protect Office 365](/azure/firewall/protect-office-365).
  - [Network endpoints for Microsoft Intune](/intune/fundamentals/endpoints).
  - [Azure Monitor endpoint access and firewall configuration](/azure/azure-monitor/fundamentals/azure-monitor-network-access).
- Allow the certificate revocation list (CRL) and Online Certificate Status Protocol (OCSP) endpoints that many services require for Transport Layer Security (TLS).

To find what's still blocked, query the logs for denied FQDNs and destinations as described in [Traffic is denied unexpectedly](#traffic-is-denied-unexpectedly).

## Firewall logs are missing

### Symptoms

You can't find Azure Firewall logs in your Log Analytics workspace, or the logs appear in a different table than you expect.

### Resolution

See the following guidance:

- **No diagnostic setting** - Azure Firewall sends logs only when you configure a [diagnostic setting](/azure/azure-monitor/data-collection/diagnostic-settings) that has the log categories and destination that you need.
- **Wrong table** - In **Resource specific** mode, logs go to the structured `AZFW*` tables, such as `AZFWNetworkRule`. In **Azure diagnostics** mode, the legacy logs go to the `AzureDiagnostics` table, where each entry is a text message in the `msg_s` column. Check every diagnostic setting on the firewall, and query the tables that match its mode. For example queries for both formats, see [Traffic is denied unexpectedly](#traffic-is-denied-unexpectedly). For more information, see [Monitor Azure Firewall](/azure/firewall/monitor-firewall).
- **Ingestion delay** - Logs typically appear in a Log Analytics workspace after a few minutes. For more information, see [Log data ingestion time in Azure Monitor](/azure/azure-monitor/logs/data-ingestion-time).
- **Traffic doesn't reach the firewall** - The firewall logs only traffic that it processes. Verify the routes from the source.
- **DNS query logs are missing** - The firewall generates DNS proxy logs only when DNS proxy is enabled. For more information, see [Azure Firewall DNS settings](/azure/firewall/dns-details).

Platform metrics are available in the Azure portal without a diagnostic setting. For the available metrics and log tables, see [Azure Firewall monitoring data reference](/azure/firewall/monitor-firewall-reference).

## References

- [Azure Firewall known issues and limitations](firewall-known-issues.md)
- [Azure Firewall FAQ](/azure/firewall/firewall-faq)
- [Best practices for Azure Firewall performance](/azure/firewall/firewall-best-practices)
