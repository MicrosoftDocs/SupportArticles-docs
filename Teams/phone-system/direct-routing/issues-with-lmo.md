---
title: Issues with Local Media Optimization
description: Fixes issues in which Local Media Optimization (LMO) for Direct Routing in Microsoft Teams doesn't work as expected.
author: Cloud-Writer
ms.author: meerak
manager: dcscontentpm
audience: ITPro
ms.topic: troubleshooting
ms.custom: 
  - sap:Teams Calling (PSTN)\Direct Routing
  - CI-126688
  - CSSTroubleshoot
  - scenario:Direct-Routing-2
ms.reviewer: mikebis, v-gsitser
appliesto: 
  - Microsoft Teams
search.appverid:
  - MET150
ai-usage: ai-assisted 
ms.date: 11/30/2026
---
# Issues with Local Media Optimization for Direct Routing

[!INCLUDE [Teams Direct Routing note](../../../includes/teams-direct-routing-note.md)]

## Summary

This article helps you troubleshoot Local Media Optimization (LMO) issues for Microsoft Teams Direct Routing. These issues include missing `X-Ms-UserLocation` and `X-Ms-MediaPath` headers, an incorrectly reported user location, and incoming call failures that occur if Location-Based Routing (LBR) is also enabled. These issues can be caused by gateway settings, missing trusted IP addresses, or incorrect Session Border Controller (SBC) headers and site assignments. This article explains how to check and correct each configuration.

## Symptoms

Local Media Optimization for Direct Routing doesn't work as expected. For example, Microsoft Teams doesn't send the `X-Ms-UserLocation` and `X-Ms-MediaPath` headers, the `X-Ms-UserLocation` header contains the wrong location, or calls fail.

## Cause

### X-Ms-UserLocation and X-Ms-MediaPath headers aren't sent

The `X-Ms-UserLocation` and `X-Ms-MediaPath` headers are required for LMO. One of the most common reasons that these headers are not sent is that the gateway is not configured correctly for LMO.  

To check the gateway configuration, run the following [Get-CsOnlinePSTNGateway](/powershell/module/skype/get-csonlinepstngateway) cmdlet:

```powershell
Get-CSOnlinePSTNGateway | Select Identity, Fqdn, Enabled, MediaBypass, GatewaySiteId, ProxySbc, BypassMode
```

For LMO to be enabled, verify that `Enabled` and `MediaBypass` are **True**, `GatewaySiteId` identifies the appropriate site, and `BypassMode` is configured. Set `ProxySbc` according to the topology. It can be empty if no proxy is used. Here's an example of the output from this cmdlet:

```output
Identity        : VNsbc.contoso.com 
Fqdn            : VNsbc.contoso.com 
Enabled         : True 
MediaBypass     : True 
GatewaySiteId   : Vietnam 
ProxySbc        : proxysbc.contoso.com 
BypassMode      : Always 

Identity        : proxysbc.contoso.com 
Fqdn            : proxysbc.contoso.com 
Enabled         : True 
MediaBypass     : True 
GatewaySiteId   : Singapore 
ProxySbc        :  
BypassMode      : Always 
```

**Note:** The values that are displayed here might be different from what you see.

### Wrong location sent in X-Ms-UserLocation header

**Note:** The IP addresses in these examples are reserved for documentation. Replace them and the subnet masks with your organization's actual public IP addresses or subnets.

If the network location information in the `X-Ms-UserLocation` header is specified as **external**, but you expect to see a value of **internal**, this means that the public IP address of the Teams client doesn't match any entry in the list of trusted IP addresses (subnets).  

To fix this issue, identify the client's public IP address used by Teams. If it is a corporate egress address intended to be trusted, add the corporate public IP address or subnet to the trusted list.

1. Open [Microsoft Teams log files](/microsoftteams/log-files).
1. Extract the `PROD-WebLogs-[Date]T[Time].zip` archive. Open `calling_debug.txt` in the `User ([UserID])` folder and locate the client's public IP address. Here's an example of this file:

   :::image type="content" source="media/issues-with-lmo/txt-file.png" alt-text="Screenshot that shows the public IP address in the txt file.":::

1. Run the [Get-CsTenantTrustedIPAddress](/powershell/module/skype/get-cstenanttrustedipaddress) cmdlet to get the list of trusted IP addresses:

   ```powershell
   Get-CsTenantTrustedIPAddress
   ```

   The output that you see should resemble the following:

   ```output
   Identity      : 198.51.100.0 
   RemoteMachine : WU22A00TAD02.lync2A001.local
   MaskBits      : 24
   Description   : Example corporate egress subnet
   IPAddress     : 198.51.100.0 
   Element       : <TrustedIPAddress IPAddress="198.51.100.0" MaskBits="24" 
   Description="Example corporate egress subnet" 
   xmlns="urn:schema:Microsoft.Rtc.Management.Settings.TenantNetworkConfiguration.2017" />
   ```

   Notice that the client's IP address identified in step 2 is not present in any of the subnets listed.

1. Run the [New-CsTenantTrustedIPAddress](/powershell/module/skype/new-cstenanttrustedipaddress) cmdlet to add the corporate public IP address or subnet to the trusted list:

   ```powershell
   New-CsTenantTrustedIPAddress -IPAddress 203.0.113.0 -MaskBits 29 -Description "Seattle site trusted IP subnet"
   ```

   The output of the cmdlet should resemble the following example:

   :::image type="content" source="media/issues-with-lmo/add-missing-ip-address.png" alt-text="Screenshot that shows adding missing IP address.":::

   You can see that the subnet containing the client's public IP address has now been added to the list of trusted IP addresses.

1. Restart the Teams client so that the updated trusted IP configuration is recognized immediately. Otherwise, the list can take up to 30 minutes to be updated.

   After the restart, Teams will find a match for the client's IP address in the list of trusted IP addresses, as shown in the following example:

   :::image type="content" source="media/issues-with-lmo/match-address.png" alt-text="Screenshot of the matched IP address.":::

### Incoming calls fail or go to voicemail if both LMO and LBR are enabled

One of the most likely reasons that this issue occurs is that either the headers or the routing information is not configured correctly on the SBC from which the call is received.

Check that the Session Initiation Protocol (SIP) message headers sent from the SBC contain the following information, and update them if they are incorrect:

- The Contact header contains the fully qualified domain name (FQDN) of the regional SBC.
- The Record-Route header contains the FQDN of the proxy SBC.

If a proxy SBC is not defined for the regional SBC, then only the Record-Route header is checked. If the Record-Route header is missing, then the Contact header is checked.

If the headers are configured correctly, an SBC routing misconfiguration might cause calls to arrive through the wrong SBC for the user's site and be forwarded to voicemail.

Make sure that the SBC has Location-Based Routing enabled. The `GatewaySiteLbrEnabled` parameter must be set to **True**.

Also, the SBC must be assigned to the same site as the client that is receiving the call.

**Note:** The proxy SBC doesn't have to be enabled for LBR.

To determine whether the SBC assignment is correct, identify the user site that's registered in the Teams client logs, and compare it with the assignment information for the SBC:

1. Open [Microsoft Teams log files](/microsoftteams/log-files).
1. Extract the `PROD-WebLogs-[Date]T[Time].zip` archive. Open `calling_debug.txt` in the `User ([UserID])` folder and locate the user's network site information. Here's an example of this file:

    :::image type="content" source="media/issues-with-lmo/networksiteid.png" alt-text="Screenshot of the txt file with the site information.":::

1. Run the [Get-CsOnlinePSTNGateway](/powershell/module/skype/get-csonlinepstngateway) cmdlet to check the configuration of the SBC. The output that you see should resemble the following example:

    :::image type="content" source="media/issues-with-lmo/sbc-configuration.png" alt-text="Screenshot that shows checking SBC configuration.":::

1. The client log from step 2 shows `networksiteId` as `Vietnam`, but the SBC configuration from step 3 shows `GatewaySiteId` as `India`. These site assignments don't match. To update the SBC's configuration, run the [Set-CsOnlinePSTNGateway](/powershell/module/skype/set-csonlinepstngateway) cmdlet, as follows:

   ```powershell
   Set-CSOnlinePSTNGateway -Identity "VNsbc.contoso.com" -GatewaySiteID "Vietnam"
   ```

   Next, run the `Get-CsOnlinePSTNGateway` cmdlet to verify the SBC's updated configuration. The output should now show the correct value for the `GatewaySiteId` property.

    :::image type="content" source="media/issues-with-lmo/update-gatewaysiteid.png" alt-text="Screenshot of updating GatewaySiteID.":::
