---
title: Troubleshoot Azure Logic Apps Standard connectivity to storage private endpoints
description: Troubleshoot Standard logic app connectivity errors with storage private endpoints. Learn how to diagnose DNS, network, and settings issues and restore your app.
ms.service: azure-logic-apps
ms.reviewer: azla, xuehongg, shakrish, shrahman
ms.custom:
 - sap:Availability
 - sfi-ropc-nochange
ms.date: 12/08/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ai-usage: ai-assisted
# Customer intent: As a developer, I want to deploy Standard logic apps to Azure storage accounts that use private endpoints.
---
# Troubleshoot Azure Logic Apps Standard connectivity to storage private endpoints

This article helps you troubleshoot connectivity issues between a single-tenant Azure Logic Apps Standard logic app and an Azure Storage account secured behind private endpoints. Learn how to diagnose errors, verify settings, and restore your logic app so that workflows load and run again.

## Cause

Azure Logic Apps Standard runs on the single-tenant Azure Functions runtime and requires an Azure Storage account to store application artifacts, host runtime content, and manage workflow execution state. To restrict access so only resources inside a virtual network (VNet) can connect, organizations disable public network access on the storage account and route traffic through private endpoints.

When private connectivity breaks, the logic app runtime can't access the storage account services or mount its content share. As a result, the app becomes unavailable, workflows fail to load, and the **Overview** page in the [Azure portal](https://portal.azure.com) displays **Error** for the **Runtime version** alongside a connectivity error banner.

> [!NOTE]
> Your logic app resource and workflows aren't running when these errors occur, so you can't use the Kudu console debugging capability in Azure for troubleshooting.

## Symptoms

The following errors commonly happen with a private storage account behind a firewall and indicate that the logic app can't access the storage account services.

| Problem | Error |
| :--- | :--- |
| **Access to the `host.json` file is denied** | `"System.Private.CoreLib: Access to the path 'C:\home\site\wwwroot\host.json' is denied."` |
| **Unable to connect to file share** | `"System.Private.CoreLib: The network path was not found: 'C:\home\data\Functions\secrets\Sentinels'."` |
| **Unable to authenticate to file share** | `"System.Private.CoreLib: The user name or password is incorrect: 'C:\home\data\Functions\secrets\Sentinels'."` |
| **Error building configuration in an external startup class** | `"System.Private.CoreLib: Could not find a part of the path 'C:\home\site\wwwroot'."` |
| **Can't load workflows in the logic app resource** | `"Encountered an error (ServiceUnavailable) from host runtime."` |

## Resolution

Follow these steps to troubleshoot and resolve connectivity issues between your logic app and the private storage account.

### Step 1: Verify storage resources, VNet integration, and app settings

Start by confirming that the underlying storage resources exist and that your logic app is configured to route storage traffic through your VNet. Follow these steps:

1. Verify storage account and file share existence. 
    a. In the [Azure portal](https://portal.azure.com), confirm that the target storage account and the specific Azure file share still exist and haven't been deleted.
1. Confirm regional vNet integration. 
    a. On the logic app resource menu, in **Settings**, select **Networking**.
    b. In **Outbound traffic**, verify that **VNet integration** is configured with the appropriate virtual network and delegated subnet (`Microsoft.Web/serverFarms`).
1. Verify required environment variables.
    a. On the logic app resource menu, in **Settings**, select **Environment variables**.
    b. On the **App settings** tab, verify the following settings:
      - `WEBSITE_CONTENTOVERVNET` = `1` (Required to route file share storage traffic over the integrated VNet rather than public infrastructure.)
      - `WEBSITE_VNET_ROUTE_ALL` = `1` (Ensures all outbound traffic, including calls to Blob, Queue, and Table endpoints, routes through the VNet.)
      -`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` and `WEBSITE_CONTENTSHARE` (Confirm these settings specify the exact target storage account and file share name without any spelling errors.)
      - `AzureWebJobsStorage` (Confirm this connection string points to the correct storage account.)

### Step 2: Verify private endpoints and storage account settings

Azure Logic App Standard relies on all four Azure Storage services for performance and functionality:

- **File** - Hosts the Azure Logic Apps runtime content, workflows, and `host.json`.
- **Blob** - Stores workflow run histories, logs, and extension bundles.
- **Queue & Table** - Manage triggers, internal state, and workflow execution schedules.

Follow these steps to verify that your private endpoints and storage account settings are correctly configured:

1. Check all four private endpoints.
    a. Open your storage account and go to **Security + networking** > **Networking** > **Private endpoint connections**.
    b. Verify that four separate private endpoints exist—one for each subresource (`blob`, `file`, `queue`, and `table`) and that their connection state is **Approved**. Missing even one endpoint prevents the host runtime from starting.
1. Verify storage account compatibility settings.
    a. In your storage account, go to **Settings** > **Configuration**.
    b. Ensure **Allow storage account key access** is set to **Enabled**. Azure Standard Logic Apps authenticate to their backend storage shares using account keys by default. Disabling key access triggers authentication errors.
    c. Ensure **Data Lake Storage Gen2 HNS** is set to **Disabled**. Hierarchical namespace (HNS) is incompatible with the Azure Files share structure required by Azure Logic Apps Standard.

### Step 3: Verify DNS resolution and port connectivity from a test VM

Because Kudu is unavailable while the runtime is down, deploy a test Azure virtual machine (VM) inside a different subnet within the same VNet integrated with your logic app. Make sure the test VM has the same network security group (NSG) and user-defined route (UDR) applied as the logic app subnet. You can use Azure Storage Explorer from this VM to test service access, or run command-line diagnostics.

Follow these steps:

1. Check Domain Name System (DNS) resolution (`nslookup`). Even when private endpoints exist, connectivity fails if storage hostnames resolve to public IP addresses instead of private endpoint IPs.
    a. Validate Azure Private DNS zones. If you selected **Integration with private DNS zone** when creating the private endpoints, verify each endpoint is linked to its respective zone (`privatelink.blob.core.windows.net`, `privatelink.file.core.windows.net`, `privatelink.queue.core.windows.net`, and `privatelink.table.core.windows.net`) and that each zone has a **Virtual network link** to your logic app's VNet.
    b. Verify with `nslookup`. From the command prompt on your test VM, check whether all four storage services resolve to private IP addresses in your VNet. Run the following commands:
  
```cmd
  nslookup {storage-account-host-name}.blob.core.windows.net [optional-DNS-server]
  nslookup {storage-account-host-name}.file.core.windows.net [optional-DNS-server]
  nslookup {storage-account-host-name}.queue.core.windows.net [optional-DNS-server]
  nslookup {storage-account-host-name}.table.core.windows.net [optional-DNS-server]
```

> [!NOTE]
> If you use custom DNS servers with manually created `A` records, confirm every record points to the correct private endpoint network interface card (NIC) IP.

1. Check network routing and ports (`psping` and `tcpping`). 
    a. If DNS queries resolve to private IPs, verify that firewalls, NSGs, and route tables allow traffic from the VNet integration subnet to the private endpoint subnet on **TCP port 443** (HTTPS) and **TCP port 445** (SMB). From the command prompt on your test VM, run `psping` or `tcpping` against all four storage services. Run the following commands.

```cmd
  psping {storage-account-host-name}.blob.core.windows.net:443
  psping {storage-account-host-name}.queue.core.windows.net:443
  psping {storage-account-host-name}.table.core.windows.net:443
  psping {storage-account-host-name}.file.core.windows.net:445
```

1. Check UDRs and Transport Layer Security (TLS) inspection. 
    a. If a route table directs outbound traffic through an Azure Firewall or Network Virtual Appliance (NVA), ensure ports 443 and 445 are permitted and that **TLS inspection** is disabled for storage traffic.

1. Sync custom DNS settings to the logic app.
    a. If both `nslookup` and `psping` succeed from the VM, the logic app itself might not be using the same DNS server as the VM. On the test VM, identify the DNS server IP address used for resolution (for example, by running `ipconfig /all`).
    c. In your logic app's **Environment variables** (**App settings**), add or update **`WEBSITE_DNS_SERVER`** with that exact DNS server IP address (or set it to **`168.63.129.16`** to test against Azure's recursive resolver if using Azure Private DNS zones with a custom DNS forwarder).
    d. Save the setting and restart the logic app.

## Step 4: Isolate storage vs. network issues with a temporary public access test

If all networking and DNS checks pass from the VM but the logic app still fails to start, follow these steps:

1. In the storage account, go to **Security + networking** > **Networking**.
1. Temporarily set **Public network access** to **Enabled from all networks**, and then select **Save**.
1. Restart the logic app and check the **Overview** page.
    a. If the logic app recovers, your storage account credentials, keys, and file shares are valid. The root cause is strictly within your VNet integration, DNS, or NSG or firewall rules.
    b. If the logic app still fails, the issue is a storage account configuration problem, such as an expired shared access signature (SAS) token, rotated access keys not updated in your connection strings, or file share security settings.
1. Revert the change. 
    a. Immediately restore **Public network access** to **Disabled** after testing.

## Step 5: Run built-in Azure diagnostic detectors

For automated root-cause analysis and guided remediation steps, follow these steps:

1. On the logic app resource menu, select **Diagnose and solve problems**.
1. Search for and run both of the following detectors:
   - **Logic App Down or Reporting Errors**
   - **Network Troubleshooter**
1. Review the diagnostic findings for subnet delegation conflicts, blocked ports, or DNS mismatches, and apply the suggested fixes.

## References

- [Deploy Standard logic apps to Azure storage that use private endpoints](/azure/logic-apps/deploy-single-tenant-logic-apps-private-storage-account)
- [Secure traffic between Standard logic apps and Azure virtual networks using private endpoints](/azure/logic-apps/secure-single-tenant-workflow-virtual-network-private-endpoint)
