---
title: Troubleshoot connector and endpoint network connectivity in Azure Logic Apps
description: Troubleshoot network connectivity in Azure Logic Apps. Resolve connector timeouts, private endpoint DNS failures, and outbound blocks. Start here.
ms.service: azure-logic-apps
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.topic: troubleshooting
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Troubleshoot connector and endpoint network connectivity in Azure Logic Apps

## Summary

This article helps you troubleshoot network connectivity failures between an Azure Logic Apps workflow and a destination service. Use it to find and fix common causes, including the wrong connector network path, incorrect private endpoint name resolution, blocked outbound traffic, and destination access restrictions.

Start with the failed action, not the logic app's inbound networking settings. A Standard logic app's virtual network integration provides outbound connectivity for its runtime-hosted actions; it doesn't place Azure-managed connectors inside that virtual network.

## Symptoms

- An action fails with `BadGateway`, a connection timeout, or a connection-refused error.
- An action can't resolve the destination hostname.
- Calls stop working after you disable public access or introduce a private endpoint.
- An endpoint returns HTTP `403` after an access restriction or outbound IP change.
- A built-in action works, but a managed connector to the same service fails.
- A request reaches the destination but continues to return HTTP `401` or `403`.

The outer error alone doesn't identify the cause. For example, `BadGateway` can wrap a downstream network, TLS, or service error, while `403` can come from either a network access policy or application authorization.

| Problem | Error or observation | Start here |
|---|---|---|
| Connector uses a different network path | Managed connector fails against a private-only destination, although Standard VNet integration exists | [Step 1](#step-1), then [Use a supported connector network path](#use-a-supported-connector-network-path) |
| Standard runtime has no outbound private path | HTTP or built-in action times out against a private endpoint | [Step 2](#step-2) |
| Private endpoint isn't usable | Connection is pending or rejected, or its target/subresource is incorrect | [Step 3](#step-3) |
| Private name resolution is incorrect | Hostname doesn't resolve, or resolves to an unexpected public or private address | [Step 3](#step-3) |
| Custom DNS isn't answering correctly | The zone contains the expected record, but runtime resolution fails | [Fix custom DNS resolution](#fix-custom-dns-resolution) |
| Outbound traffic is blocked | Name resolution is correct, but the connection times out | [Step 4](#step-4) |
| Public endpoint rejects the caller | App Service or Function App main-site restrictions deny the actual source | [Step 5](#step-5) |
| Network permits the request but authorization fails | Correlated destination records show an allowed request with `401` or `403` | [Fix authentication and authorization failures](#fix-authentication-and-authorization-failures) |

## Prerequisites

- Access to the failed workflow run, action error details, and destination resource configuration. Record the UTC failure time, action type, destination hostname, protocol, and port. Don't copy credentials, signed URLs, request bodies, or bearer tokens.
- Reader access to the logic app, destination, virtual network, private endpoint, private DNS zone, NSG, and route table. Existing destination logs can require additional log-reading permissions.
- Permission to change only the resource implicated by the investigation. Typical roles include Website Contributor, Network Contributor, and Private DNS Zone Contributor at the relevant resource scope. Private endpoint approval requires permission on the destination service.
- For the optional commands, an authenticated Azure CLI session in Bash. Commands read configuration; remediation procedures use the portal.
- This article covers Consumption and Standard logic apps. For a deployment slot, inspect that slot's settings and network configuration rather than substituting the production app. Legacy Integration Service Environment deployments need their own network investigation.

The following values are requested only by the optional command examples. Prompts cache values for the Bash session. Open a new session when switching apps or destinations so that old values aren't reused.

| Variable | Description | Example |
|---|---|---|
| `$LOGIC_APP_ID` | Complete ARM resource ID of the affected logic app | Copy from the resource's **Properties** page |
| `$SUBSCRIPTION` | Subscription containing the Standard logic app | Copy the subscription ID from **Overview** |
| `$RG` | Standard logic app resource group | `integration-prod` |
| `$RESOURCE_NAME` | Standard logic app resource name | `orders-workflows` |
| `$PE_ID` | Complete ARM resource ID of the destination private endpoint | Copy from the private endpoint's **Properties** page |
| `$SUBNET_ID` | Complete ARM ID of the Standard app's integration subnet | Copy from **Networking** > **Virtual network integration** |
| `$TARGET_ID` | Complete ARM ID of the destination App Service or Function App | Copy from the destination's **Properties** page |
| `$CONNECTION_ID` | Complete ARM ID of the failed action's managed API connection | Copy from the API connection's **Properties** page |
| `$DNS_SUBSCRIPTION` | Subscription containing the private DNS zone | Copy the zone's subscription ID |
| `$DNS_ZONE_RG` | Private DNS zone resource group | `shared-dns` |
| `$DNS_ZONE` | Destination service's existing private DNS zone | `privatelink.azurewebsites.net` |

Portal menu labels can differ slightly by resource type. Use the portal resource search to open a referenced NSG, route table, private endpoint, or DNS zone when its link isn't shown on the app page.

## Diagnostic steps

These investigations read existing configuration and failure records. Don't resubmit a failed production run merely to investigate connectivity: resubmission can repeat completed business operations.

### Step 1

**What this step checks:** Whether the failed action runs in managed connector infrastructure or in the Standard runtime.

1. In the Azure portal, open the affected logic app.
1. Open **Workflows** for Standard, select the workflow, and open **Run history**. For Consumption, open the workflow's **Run history** directly. For a trigger failure, inspect **Trigger history** instead.
1. Open the failed run and failed action. Expand the error details and record the inner error, destination hostname, and time in UTC.
1. Open the workflow in the designer or code view. Locate the exact failing action, including actions inside a scope or loop, and inspect its `type`. Don't identify an action solely by its display name.
1. For `ApiConnection` or `ApiConnectionWebhook`, identify the API connection referenced by that action. On Standard, follow the connection reference through `connections.json` where applicable. Open that API connection and record its region.

Use the following optional query to confirm that you're investigating the correct hosting resource. This query doesn't inspect the action implementation.

```azurecli-interactive
[ -z "$LOGIC_APP_ID" ] && read -rp "Logic app ARM resource ID: " LOGIC_APP_ID
az resource show --ids "$LOGIC_APP_ID" \
  --query "{id:id,type:type,kind:kind,location:location}" --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| Action type `ApiConnection` or `ApiConnectionWebhook` | Destination calls use managed connector infrastructure; the Standard app's VNet integration isn't their destination path | [Use a supported connector network path](#use-a-supported-connector-network-path); for a public App Service destination, also use [Step 5](#step-5) |
| Resource type `Microsoft.Web/sites`, `kind` containing `workflowapp`, and action type `ServiceProvider` or `Http` | The action runs in the Standard runtime | [Step 2](#step-2) |
| Resource type `Microsoft.Logic/workflows` and action type `Http` | The HTTP action runs in the Consumption multitenant service, not in your Standard integration subnet | For a public App Service destination, use [Step 5](#step-5); for a private-only destination, use [Use a supported connector network path](#use-a-supported-connector-network-path) |
| A different action type, unlocated nested action, slot, or legacy hosting model | The execution path hasn't been established | [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| Resource not found, wrong resource kind, or access denied | Resource selection or management-plane permissions are incorrect; this condition isn't a destination connectivity result | Correct the resource ID or permissions and repeat this step |

### Step 2

**What this step checks:** Whether a Standard runtime action has the intended outbound network configuration.

1. Open the Standard logic app and select **Networking**.
1. Under outbound traffic configuration, open **Virtual network integration**. Record the VNet and integration subnet. An inbound private endpoint on this logic app doesn't provide outbound integration.
1. Open the destination resource's **Networking** page. Determine whether the action should use its public endpoint or a private endpoint.
1. If the destination is private-only, confirm that the integrated VNet has a supported route to its private endpoint. A private endpoint in another VNet isn't reachable merely because both resources belong to the same subscription.
1. Review the app's outbound routing settings. Don't enable routing of all traffic simply because a timeout occurs. Changing that setting can send additional public and platform traffic through subnet routes and firewalls.

```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Standard logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard logic app name: " RESOURCE_NAME
az webapp show --subscription "$SUBSCRIPTION" --resource-group "$RG" \
  --name "$RESOURCE_NAME" \
  --query "{integrationSubnet:virtualNetworkSubnetId,routeAll:vnetRouteAllEnabled,outboundIps:outboundIpAddresses,possibleOutboundIps:possibleOutboundIpAddresses}" \
  --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| Empty `integrationSubnet` and a private destination is required | The Standard runtime has no integrated outbound VNet path | [Configure outbound VNet integration](#configure-outbound-vnet-integration) |
| Nonempty `integrationSubnet` and a private destination is required | Integration is configured, but DNS and delivery aren't established | [Step 3](#step-3) |
| Public destination with public access enabled | An integration subnet isn't inherently required for that destination | For App Service or Function App, use [Step 5](#step-5); for other services, use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) and the destination's firewall guidance |
| Destination public access is disabled but the action is intended to use the public endpoint | IP allowlisting can't override disabled public access | Establish the approved private architecture through [Use a supported connector network path](#use-a-supported-connector-network-path) or [Configure outbound VNet integration](#configure-outbound-vnet-integration); don't enable public access as a diagnostic shortcut |
| `routeAll` is false or absent | This field alone doesn't prove a failure; review current portal routing settings and the destination route | Continue to [Step 3](#step-3) for a private destination, or [Step 5](#step-5) for public App Service |
| Query fails or the intended destination path is unknown | There isn't enough evidence to change integration or routing | Correct selection or permissions, or use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |

The app's listed outbound addresses apply to its runtime, not managed connectors. When traffic traverses NAT Gateway or a firewall, the destination can instead see that device's translated public IP.

### Step 3

**What this step checks:** Private endpoint approval, destination mapping, and the DNS configuration used by the Standard runtime.

1. Open the **destination service**, then select **Networking** > **Private endpoint connections**. Confirm that the intended connection is **Approved**.
1. Open the private endpoint. On **Overview** and **DNS configuration**, confirm the destination resource ID, target subresource, private IP, and expected DNS names. A similarly named endpoint can point to the wrong service or subresource.
1. Open the associated private DNS zone. Confirm that the expected record exists and that its address matches the intended private endpoint. Preserve the service's normal hostname and expected CNAME chain; don't replace an HTTPS hostname with a raw private IP.
1. In the zone, open **Virtual network links**. If the app uses Azure-provided DNS, confirm a completed link to its integration VNet. VNet peering doesn't automatically share private DNS zone links.
1. Open the integration VNet's **DNS servers** page. If custom DNS servers are configured, record their addresses and continue with [Fix custom DNS resolution](#fix-custom-dns-resolution). A link to the app's VNet alone doesn't prove that a custom resolver can answer the query.
1. In the logic app's **Configuration** or **Environment variables** page, inspect existing `WEBSITE_DNS_SERVER` and `WEBSITE_DNS_ALT_SERVER` overrides. Also inspect any DNS settings exposed on its networking page. Don't export all app settings, because unrelated settings can contain secrets.

The optional endpoint query shows both automatically and manually requested connections. If its DNS information is empty, inspect the endpoint's network interface and its IP configurations in the portal; don't infer an address from the subnet range.

```azurecli-interactive
[ -z "$PE_ID" ] && read -rp "Destination private endpoint ARM resource ID: " PE_ID
az network private-endpoint show --ids "$PE_ID" \
  --query "{connections:privateLinkServiceConnections,manualConnections:manualPrivateLinkServiceConnections,dns:customDnsConfigs,nics:networkInterfaces[].id}" \
  --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| `Pending`, `Rejected`, or `Disconnected` connection state | The private endpoint isn't an approved usable connection | [Repair private endpoint and DNS configuration](#repair-private-endpoint-and-dns-configuration) |
| Wrong destination ID/subresource, absent address, or mismatched DNS record | Endpoint and DNS mapping aren't established | [Repair private endpoint and DNS configuration](#repair-private-endpoint-and-dns-configuration); inspect the endpoint NIC if its IP isn't exposed here |
| Approved matching endpoint and correct record, but missing integration-VNet zone link with Azure-provided DNS | The VNet can't use that zone through the expected direct link | [Repair private endpoint and DNS configuration](#repair-private-endpoint-and-dns-configuration) |
| Custom DNS server or app DNS override | Resolution depends on that resolver and its forwarding path | [Fix custom DNS resolution](#fix-custom-dns-resolution) |
| Approved endpoint, matching record, Azure-provided DNS, and completed correct VNet link | Configuration is consistent; this doesn't prove a runtime lookup succeeded | For an existing name-resolution error, use [Fix custom DNS resolution](#fix-custom-dns-resolution); otherwise continue to [Step 4](#step-4) |
| Link or endpoint provisioning is still in progress | Configuration isn't ready | Wait for completion; failed or persistently incomplete provisioning goes to [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| Query fails or endpoint identity is uncertain | No safe DNS repair can yet be selected | Correct the ID/permissions or use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |

To list the existing zone links without changing them:

```azurecli-interactive
[ -z "$DNS_SUBSCRIPTION" ] && read -rp "Private DNS zone subscription ID: " DNS_SUBSCRIPTION
[ -z "$DNS_ZONE_RG" ] && read -rp "Private DNS zone resource group: " DNS_ZONE_RG
[ -z "$DNS_ZONE" ] && read -rp "Existing private DNS zone name: " DNS_ZONE
az network private-dns link vnet list --subscription "$DNS_SUBSCRIPTION" \
  --resource-group "$DNS_ZONE_RG" --zone-name "$DNS_ZONE" \
  --query "[].{name:name,vnet:virtualNetwork.id,state:virtualNetworkLinkState,provisioning:provisioningState}" \
  --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| Integration VNet ID with `Completed` and `Succeeded` | That zone link is ready | Continue with DNS-server review above; then [Step 4](#step-4) if resolution isn't the failing signal |
| No matching link and Azure-provided DNS is in use | The required direct visibility is missing | [Repair private endpoint and DNS configuration](#repair-private-endpoint-and-dns-configuration) |
| Only a peered VNet is linked, or custom DNS is in use | The app's DNS path needs separate analysis | [Fix custom DNS resolution](#fix-custom-dns-resolution) |
| Pending/failed provisioning or a query error | Zone visibility isn't established | Wait for pending provisioning; otherwise correct access or use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |

### Step 4

**What this step checks:** Outbound NSG, route, firewall, and destination-side controls after the private destination is identified.

1. Open the Standard app's integration VNet, then **Subnets**, and select the integration subnet. Record the attached NSG, route table, and NAT Gateway.
1. Open the NSG's **Outbound security rules**. Evaluate rules in increasing priority number for the actual source, destination IP, protocol, and destination port. Include source-port conditions, address ranges, service tags, and application security groups. A visible deny rule isn't proof that it matches this connection; an earlier matching allow can take precedence.
1. Open the attached route table and inspect routes that can cover the destination. Include more-specific routes and known propagated routes. A configured route-table listing isn't a complete effective-path result for the app.
1. If the path traverses Azure Firewall or another network appliance, review existing logs for the failure time, source address, resolved destination, and port. Check applicable network/application rules, name-resolution dependencies, and return routing.
1. At the destination, confirm that the service listens on the expected port. Review destination-side controls, including applicable private endpoint subnet policies and NSG rules. An integration-subnet allow doesn't override a destination-side block.
1. For custom DNS, separately inspect traffic from the runtime toward the resolver on both UDP and TCP port 53. Permitting HTTPS to the endpoint doesn't permit DNS.

```azurecli-interactive
[ -z "$SUBNET_ID" ] && read -rp "Standard integration subnet ARM resource ID: " SUBNET_ID
az network vnet subnet show --ids "$SUBNET_ID" \
  --query "{id:id,prefix:addressPrefix,prefixes:addressPrefixes,nsg:networkSecurityGroup.id,routeTable:routeTable.id,natGateway:natGateway.id}" \
  --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| An attached NSG or route table | These controls to inspect, not evidence that they caused the failure | Complete the numbered investigation; a correlated block goes to [Resolve NSG, firewall, and routing blocks](#resolve-nsg-firewall-and-routing-blocks) |
| A deny log matching the failed connection, or an unambiguous first matching NSG deny for its actual tuple | A specific network policy blocks the traffic | [Resolve NSG, firewall, and routing blocks](#resolve-nsg-firewall-and-routing-blocks) |
| A route to a dropping or unverified next hop | Delivery and return routing need investigation | [Resolve NSG, firewall, and routing blocks](#resolve-nsg-firewall-and-routing-blocks); don't remove the route speculatively |
| No NSG, or a matching allow with continued timeout | Other controls or the listener can still block delivery | Review firewall, destination, and return-path records; unresolved cases go to [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| Partial source membership, unresolved service-tag membership, missing logs, or incomplete routes | The blocking control isn't established | [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures); don't add an allow based on an assumed whole-subnet match |
| Query fails | Subnet configuration wasn't obtained | Correct the subnet ID or permissions and repeat this step |

Don't use a successful lookup from Cloud Shell or a connection from an unrelated VM as proof of the logic app's path. Those environments can use different DNS servers, routes, source addresses, and policies.

### Step 5

**What this step checks:** Whether a public App Service or Function App destination rejects the action's actual egress source.

1. Open the **destination** App Service or Function App, and then select **Networking** > **Access restrictions** under inbound traffic configuration.
1. Confirm that public network access is enabled for the intended architecture. If it's disabled, adding an IP rule doesn't enable it. Private endpoint requests follow the private path rather than these public endpoint restrictions.
1. Inspect **Main site** rules and the unmatched-rule action. Main-site rules govern calls to the application API. **Advanced tool site** or **SCM site** restrictions govern deployment and diagnostic access. Changing SCM rules doesn't repair API calls.
1. Open existing destination logs for the failed action's UTC window. If access restriction audit records are already available, inspect `AppServiceIPSecAuditLogs` for the caller address, decision, and matched rule. Correlate with the destination resource, request timing, hostname/path where recorded, and existing request identifiers. A shared IP and timestamp alone might not identify one workflow.
1. Compare the observed source with the correct execution path:
   - **Managed connector:** Use the failed API connection's region and its documented regional connector outbound ranges, not the Standard app's outbound IP list.
   - **Standard HTTP or built-in action:** Inspect app outbound IPs and the configured NAT Gateway/firewall path. Corroborate the actual translated source with destination or network logs.
   - **Consumption HTTP action:** Use the documented Logic Apps runtime outbound ranges for its region, not AzureConnectors ranges.
1. If logs are missing or don't identify the request, don't label a `403` as an IP restriction failure. Existing application logs might instead identify authentication or authorization rejection.

The following optional command reads a production destination's restrictions. For a slot, inspect that specific slot in the portal instead.

```azurecli-interactive
[ -z "$TARGET_ID" ] && read -rp "Destination App Service or Function App ARM resource ID: " TARGET_ID
TARGET_SUBSCRIPTION=$(printf '%s' "$TARGET_ID" | cut -d/ -f3)
TARGET_RG=$(printf '%s' "$TARGET_ID" | cut -d/ -f5)
TARGET_NAME="${TARGET_ID##*/}"
az webapp config access-restriction show --subscription "$TARGET_SUBSCRIPTION" \
  --resource-group "$TARGET_RG" --name "$TARGET_NAME" --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| Main-site deny correlated to the failed request and a verified source | An access restriction is the identified blocker | [Allow the verified caller through endpoint restrictions](#allow-the-verified-caller-through-endpoint-restrictions) |
| Only SCM restrictions differ | The application API's restriction hasn't been implicated | Inspect main-site policy and destination logs. Unresolved cases go to [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| Correlated request is allowed but receives `401` or `403` | Access restriction allowance doesn't grant application permission | [Fix authentication and authorization failures](#fix-authentication-and-authorization-failures) |
| Configured deny/default deny without a correlated caller record | Policy could reject the request, but this request and source aren't established | Complete source/log correlation. If unavailable, use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| No matching record, ambiguous shared source, or no audit table | Lack of logs proves neither allowance nor rejection | [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| Public access is disabled | Public IP allow list can't restore this path | Return to [Step 1](#step-1) and establish the supported private architecture |
| Query fails or the target isn't App Service/Function App | This command doesn't establish the service's network decision | Correct access/selection, or use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) with service-specific firewall guidance |

## Decision map

| Diagnostic result | Next action |
|---|---|
| Managed action or Consumption HTTP requires private-only reachability | [Use a supported connector network path](#use-a-supported-connector-network-path) |
| Standard runtime requires private access but lacks integration | [Configure outbound VNet integration](#configure-outbound-vnet-integration) |
| Private endpoint approval, mapping, record, or direct Azure DNS zone link is wrong | [Repair private endpoint and DNS configuration](#repair-private-endpoint-and-dns-configuration) |
| Custom resolver, DNS override, or continuing name-resolution error | [Fix custom DNS resolution](#fix-custom-dns-resolution) |
| Correlated outbound network block or confirmed route problem | [Resolve NSG, firewall, and routing blocks](#resolve-nsg-firewall-and-routing-blocks) |
| Correlated public main-site rejection of the verified caller | [Allow the verified caller through endpoint restrictions](#allow-the-verified-caller-through-endpoint-restrictions) |
| Correlated allowed request with persistent authorization failure | [Fix authentication and authorization failures](#fix-authentication-and-authorization-failures) |
| Resource query fails or resource selection is incorrect | Correct the ID/scope or management permissions and repeat the corresponding step |
| Provisioning is pending | Wait for completion; failed or persistently incomplete provisioning goes to [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |
| Public destination isn't App Service, path is uncertain, source/rule membership is ambiguous, logs are absent, or consistent configuration doesn't explain the failure | [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) |

## Use a supported connector network path

**Root cause:** The action's execution infrastructure doesn't have the assumed destination network path.

1. Reopen the exact failing action and confirm its type by using [Step 1](#step-1). A connector can offer both built-in and managed implementations with similar names.
1. For a managed connector, review that connector's documented private-network or on-premises data gateway support. Support varies by connector and operation. An API connection's presence doesn't establish private endpoint reachability.
1. If a supported gateway is required, review its host's DNS, destination reachability, connection configuration, and gateway health. The gateway path and its observed source replace assumptions about direct regional connector egress.
1. If the managed implementation doesn't support the required private access, identify a supported Standard built-in implementation or HTTP/API architecture. Check operation availability, authentication, trigger behavior, and payload contract before choosing a replacement.
1. For Consumption HTTP to a private-only target, establish a supported private-network architecture; the workflow can't acquire Standard VNet integration through an inbound private endpoint setting.

> Changing connector implementation, gateway association, or workflow architecture can change authentication and business behavior. Make an approved workflow change rather than editing only the action's `type` property. Don't enable public destination access merely to bypass an unsupported private path.

For managed connector calls to a supported **public** destination, use the failed API connection's region to inspect the available connector source ranges:

```azurecli-interactive
[ -z "$CONNECTION_ID" ] && read -rp "Failed action's managed API connection ARM resource ID: " CONNECTION_ID
CONNECTION_LOCATION=$(az resource show --ids "$CONNECTION_ID" --query location --output tsv) || exit 1
CONNECTION_SUBSCRIPTION=$(printf '%s' "$CONNECTION_ID" | cut -d/ -f3)
printf 'API connection region: %s\n' "$CONNECTION_LOCATION"
az network list-service-tags --subscription "$CONNECTION_SUBSCRIPTION" \
  --location "$CONNECTION_LOCATION" \
  --query "values[?starts_with(name, 'AzureConnectors')].{name:name,region:properties.region,prefixes:properties.addressPrefixes}" \
  --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| Regional entry matching the API connection's region | These are candidate regional managed connector ranges, not proof of this request's source | Correlate with destination logs in [Step 5](#step-5) |
| Entries for other regions | The discovery location doesn't filter the returned list to that region | Select the matching regional entry; don't use all returned ranges |
| No matching regional entry, unexpected region, or query failure | The connector source isn't established | [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures); don't substitute AzureCloud or the app's runtime addresses |

These shared infrastructure ranges aren't unique to your workflow. Network allowance must remain separate from endpoint authentication.

## Configure outbound VNet integration

**Root cause:** A Standard HTTP or built-in action needs outbound VNet connectivity, but integration is absent or points to the wrong network.

> Integration changes can affect active runs and all runtime outbound destinations. Use a planned change; don't replace an existing integration without reviewing its dependencies.

1. Identify an approved App Service integration subnet in a supported VNet and region. Confirm address capacity, compatible subnet use, and delegation to `Microsoft.Web/serverFarms`. Don't select the private endpoint subnet as a shortcut.
1. In the Standard logic app, open **Networking** > **Virtual network integration**, then select **Add** or **Add virtual network integration**.
1. Select the approved VNet and integration subnet, review the selection, and save. If a delegation or capacity error occurs, correct the subnet design with the network owner rather than removing unrelated resources.
1. If integration already exists, first establish whether peering, transit routing, or the destination location is the actual gap. Replacing integration isn't the generic repair for an unreachable remote VNet.
1. Reopen integration settings and confirm the expected subnet is selected. Continue with [Step 3](#step-3) for endpoint/DNS and [Step 4](#step-4) for delivery.

Expected outcome: the runtime has an outbound network attachment to the intended VNet. This doesn't by itself approve a private endpoint, create a DNS record, or override a firewall.

## Repair private endpoint and DNS configuration

**Root cause:** The private endpoint lifecycle, destination mapping, or Azure-provided DNS visibility is incorrect.

> Approving an endpoint grants private connectivity; modifying a private DNS zone can affect every linked VNet. Confirm the resource identity and intended access before saving changes.

1. **Pending connection:** On the destination service's **Private endpoint connections** page, select the intended request, verify its requesting subscription/resource and target subresource, and approve it only if authorized. Wait until both approval and provisioning complete.
1. **Rejected or disconnected connection:** Review the recorded reason with the destination owner. Don't assume every service permits reapproval in place. If replacement is required by that service, preserve the rejected connection's details and follow its documented endpoint creation process.
1. **Wrong resource or subresource:** Establish which endpoint the application must use. Correct the endpoint design through the destination's private endpoint procedure; don't point a DNS record at an unrelated endpoint to hide the mismatch.
1. **Missing or stale record:** On the intended private endpoint's **DNS configuration** page, compare its assigned IP with the linked private DNS zone. Review its DNS zone group association. Repair the service-specific zone-group/record association, removing stale addresses only after identifying their owners. Don't guess the private zone suffix.
1. **Missing link with Azure-provided DNS:** Open the existing correct private DNS zone, select **Virtual network links** > **Add**, and select the Standard app's integration VNet. Leave auto-registration disabled for this private endpoint zone. Save and wait for link provisioning to complete.
1. Keep the service's normal FQDN in the action. Don't create a broad private replacement for a public namespace such as `azurewebsites.net`; use the destination's documented private zone and DNS chain.

Expected outcome: the correct endpoint is approved and its expected address is represented in the correct DNS zone visible to the resolver. Revisit [Step 3](#step-3). If custom DNS is used, continue with [Fix custom DNS resolution](#fix-custom-dns-resolution), even when the zone link is healthy.

## Fix custom DNS resolution

**Root cause:** The runtime resolver can't get the correct answer or can't reach the DNS forwarding path.

1. Record the **exact hostname from the failed action**, without its scheme, path, port, or credentials. Include documented redirect or secondary service hostnames if the existing error identifies them.
1. Identify the app's DNS configuration: integration VNet DNS servers, app-level overrides, and any site DNS server settings. A setting present in an app isn't proof that the configured server is reachable or used by the failing process.
1. Review existing runtime diagnostics and resolver query logs for that exact hostname and failure time. Distinguish:
   - **No answer/timeout:** Resolver reachability or upstream response is missing.
   - **NXDOMAIN:** The resolver or authoritative path says the name doesn't exist. Inspect the queried name, zone, and forwarding path.
   - **Public address when private access is intended:** The expected private DNS chain isn't visible through this resolver.
   - **Incorrect private address:** A stale record, wrong zone, or wrong endpoint mapping exists.
   - **Expected private address:** Continue to [Step 4](#step-4); DNS success doesn't prove TCP or TLS success.
1. For a custom DNS server, check both UDP and TCP 53 reachability from the integration subnet to that server. Review NSGs, UDRs, firewall policies, and return routing. TCP DNS can be required even when some UDP queries succeed.
1. Check the resolver's conditional forwarding for the destination's documented DNS namespace and CNAME chain. Confirm it forwards to an upstream that can resolve the required Azure private zone, without a forwarding loop.
1. If forwarding uses Azure DNS Private Resolver, check the configured inbound endpoint, resolver VNet's private DNS zone links, and any applicable forwarding ruleset/VNet links. Linking the private zone only to the client VNet doesn't necessarily make it visible to a different resolver VNet.
1. For an on-premises resolver, verify the supported forwarding path into Azure. Don't configure an on-premises DNS server to use `168.63.129.16` directly as though it were a routable on-premises upstream.

> Repair only the identified resolver address, forwarding rule, zone link, record, or DNS network policy. Resolver and zone changes can affect other applications. Don't replace enterprise DNS with a public resolver: public DNS won't resolve Azure private zones.

After an approved DNS change, account for record TTLs and runtime caches. If the platform requires an app restart to pick up a DNS configuration change, schedule that restart because it can interrupt execution.

There isn't a universal resolver repair command: Azure DNS Private Resolver, Windows DNS, BIND, and network appliances have different configuration surfaces. If existing diagnostics can't show what the affected runtime resolved, use [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures) to get runtime-scoped DNS investigation. Don't claim a Cloud Shell lookup proves the runtime answer.

## Resolve NSG, firewall, and routing blocks

**Root cause:** An identified outbound policy, route, network appliance, or destination-side control blocks the intended flow.

> NSG and route changes affect other workloads sharing the subnet. Firewall changes can affect shared paths. Keep existing controls until the blocking rule or routing fault is identified.

1. Record the destination IP/FQDN, protocol, destination port, actual source scope, UTC failure time, and the matching rule or routed device. A single worker address doesn't prove coverage for future workers or every subnet address.
1. **Confirmed NSG deny:** Open the implicated NSG's applicable inbound or outbound rules. Add or adjust only an approved rule for the required source, destination, protocol, and destination port. Select an unused priority that precedes the identified deny. Preserve appropriate source-port handling; the client's ephemeral source port isn't the service destination port.
1. **Confirmed firewall deny:** Open the policy associated with the actual firewall. Modify the applicable rule collection for the supported service path. Check whether it requires a network rule, application rule, additional service hostname, or DNS correction. Don't add a broad Internet allow.
1. **Confirmed route/next-hop fault:** Open the associated route table and review the specific destination prefix and next hop. Correct only the identified route or appliance/return-path configuration. Don't delete a default route to bypass an enterprise firewall.
1. **Destination-side block:** Change the destination-side policy only when it applies to the actual connection. Private endpoint subnet NSG/route behavior depends on enabled network policies; don't assume all destination subnet rules apply identically.
1. **Connection refused rather than timeout:** Review destination listener health, port, and service bindings. A network allow won't start a stopped listener or correct a wrong port.

Expected outcome: the required flow is permitted across every applicable control and the return path exists. If logs already show delivery to the intended listener, don't add further subnet rules. Investigate TLS, service health, or application errors through [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures).

## Allow the verified caller through endpoint restrictions

**Root cause:** A public App Service or Function App main-site access policy rejects the verified caller.

> Allowlisting shared connector ranges permits more than one workflow's infrastructure to reach the endpoint. Keep application authentication enabled and don't override an intentional organizational deny without authorization.

1. Complete [Step 5](#step-5) and identify the actual rejected source. Don't trust an arbitrary source simply because it appears near the failure time.
1. Open the destination's **Networking** > **Access restrictions** > **Main site** rules.
1. Select **Add** and use the smallest approved stable source scope:
   - For a managed connector, use the documented regional connector ranges or a supported applicable regional service tag, after confirming the connection region and destination support. Don't use the Standard runtime's IP list.
   - For Standard runtime traffic through NAT Gateway or firewall SNAT, use the approved stable translated egress addresses.
   - For direct runtime egress, review the documented outbound address set and scale/change implications. One observed address might not cover future execution.
   - For Consumption HTTP, use its documented runtime regional ranges rather than managed connector ranges.
1. Give the rule a unique name and an unused priority before the identified matching deny. Review service-tag, virtual-network, and header-filter conditions; an IP match alone might not satisfy a rule with extra conditions.
1. Save without changing SCM restrictions, disabling authentication, or setting unrestricted public access. If the required source can't be expressed within the approved policy, review the network architecture instead.
1. Reopen the main-site rules and confirm the saved source and ordering. Use existing subsequent operational records to determine whether the request is still network-denied or now reaches application authorization. Don't replay a non-idempotent production action merely to obtain a log entry.

Expected outcome: the verified caller isn't rejected by the public main-site policy. If the correlated request is allowed but still returns `401` or `403`, continue with [Fix authentication and authorization failures](#fix-authentication-and-authorization-failures). If a new rule is ineffective, remove only that newly added rule under an approved rollback; don't remove pre-existing restrictions.

## Fix authentication and authorization failures

**Root cause:** The request passes the inspected network restriction but fails identity, token, or service authorization checks.

1. Establish that the allowed destination log entry belongs to the failing request, not another workflow sharing its source IP. An allowed access restriction record proves only that layer's decision.
1. Inspect the failed action and its referenced connection to identify the actual authentication method and principal. The workflow's managed identity isn't necessarily the identity used by a managed API connection.
1. Review existing destination authentication logs and application error details. Check token audience/resource, tenant, token lifetime, identity selection, and operation-specific permissions. Don't expose tokens while recording errors.
1. Inspect the destination's **Authentication** configuration where applicable, plus service-specific data-plane roles, access policies, database grants, or API permissions. Azure management-plane Reader access doesn't grant access to the service's data.
1. For managed connectors, inspect the API connection's status and its associated identity/credentials. Reauthorization is relevant only when the connection's authentication state indicates a problem; it isn't a repair for a network timeout.

> Apply only the identified service-specific permission or credential correction. Reauthorizing a shared connection or changing its principal can affect other workflows. Don't assign broad roles or disable endpoint authentication to suppress an authorization error.

Expected outcome: the intended principal has the required access for the failed operation. If the destination's response doesn't identify which authorization check failed, use the destination service's authorization troubleshooting guidance and [Investigate unresolved connectivity failures](#investigate-unresolved-connectivity-failures).

## Investigate unresolved connectivity failures

**Root cause:** Not yet established, or outside the controls inspected in this article.

Keep the distinction between an unknown cause and a confirmed healthy path. Missing logs, a correct zone record, an NSG allow, and successful management-plane queries don't prove end-to-end application connectivity.

1. Review the **Activity log** for the affected app, destination, NSG, route table, private endpoint, and DNS zone around the onset. A nearby change is a candidate explanation, not proof of a data-plane block.
1. If the destination isn't App Service or Function App, use its service-specific public access and firewall documentation. Network ACL defaults, trusted-service exceptions, private endpoint subresources, and authorization behavior differ by service.
1. If DNS and TCP delivery are established but an HTTPS request fails, inspect the existing TLS error. Compare the configured hostname with the certificate names, chain trust, protocol requirements, and any proxy interception. Don't disable certificate validation.
1. If a connection succeeds but an operation times out, inspect destination health, throttling, backend dependencies, and operation duration. Don't increase the action timeout until the existing records distinguish slow processing from an undelivered request.
1. If runtime-scoped details are unavailable, request assistance for that runtime and resolver implementation rather than substituting another machine's result.

For an Azure support request, include the logic app and destination resource IDs, hosting model, action type, API connection region where applicable, failure UTC window, sanitized inner error, expected hostname/port, intended public/private path, integration subnet, and relevant existing DNS/firewall/destination records. State explicitly which source addresses, DNS answers, route decisions, or authorization results remain unknown. Don't include credentials or full signed request URLs.

## Related articles

- [Secure access and data in Azure Logic Apps](/azure/logic-apps/logic-apps-securing-a-logic-app)
- [Secure traffic between Standard workflows and virtual networks](/azure/logic-apps/secure-single-tenant-workflow-virtual-network-private-endpoint)
- [Azure Private Endpoint DNS configuration](/azure/private-link/private-endpoint-dns)
- [Azure DNS Private Resolver overview](/azure/dns/dns-private-resolver-overview)
- [Set up Azure App Service access restrictions](/azure/app-service/app-service-ip-restrictions)
- [Azure Logic Apps limits and configuration](/azure/logic-apps/logic-apps-limits-and-config)
