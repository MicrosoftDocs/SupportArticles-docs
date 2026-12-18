---
title: Enable and disable the Azure Serial Console
description: Learn how to enable and disable the Azure Serial Console at the VM or subscription level by using the Azure CLI, PowerShell, or RBAC roles.
services: virtual-machines
documentationcenter: ''
ms.topic: troubleshooting
manager: dcscontentpm
ms.author: kaushika
author: kaushika-msft
ms.reviewer: mimckitt, mbifeld
tags: azure-resource-manager
ms.service: azure-virtual-machines
ms.tgt_pltfrm: vm
ms.workload: infrastructure-services
ms.date: 12/18/2026
ms.custom: sap:Cannot connect to my VM
ai-usage: ai-assisted
---

# Enable and disable the Azure Serial Console

**Applies to:** :heavy_check_mark: Linux VMs :heavy_check_mark: Windows VMs

## Summary

This article explains how to enable and disable the Azure Serial Console service at both the VM level and the subscription level.

Just like any other resource, you can enable and disable the Azure Serial Console. Azure Serial Console is enabled by default for all subscriptions in global Azure. Currently, disabling Azure Serial Console disables the service for your entire subscription. Disabling or re-enabling Azure Serial Console for a subscription requires contributor-level access or higher on the subscription.

You can also disable Azure Serial Console for an individual VM or virtual machine scale set instance by disabling boot diagnostics. You need contributor-level access or higher on both the VM or virtual machine scale set and your boot diagnostics storage account.

## VM-level disable

You can disable Azure Serial Console for a specific VM or virtual machine scale set by disabling the boot diagnostics setting. Turn off boot diagnostics from the Azure portal to disable Azure Serial Console for the VM or the virtual machine scale set. If you're using Azure Serial Console on a virtual machine scale set, ensure you upgrade your virtual machine scale set instances to the latest model.

## Subscription-level enable/disable

> [!NOTE]
> Ensure you're in the right cloud (Azure Public Cloud, Azure US Government Cloud, and so on) before running this command. You can check with `az cloud list` and set your cloud with `az cloud set -n <Name of cloud>`.

### Azure CLI

Use the following commands in Azure CLI to disable or enable Serial Console for an entire subscription. Select the **Try it** button to launch an instance of the Azure Cloud Shell where you can run the commands:

- To disable Serial Console for a subscription, use the following commands:

```azurecli-interactive
$subscriptionId=$(az account show --output=json | jq -r .id)

az resource invoke-action --action disableConsole --ids "/subscriptions/$subscriptionId/providers/Microsoft.SerialConsole/consoleServices/default" --api-version="2023-01-01"
```

- To enable Serial Console for a subscription, use the following commands:

```azurecli-interactive
$subscriptionId=$(az account show --output=json | jq -r .id)

az resource invoke-action --action enableConsole --ids "/subscriptions/$subscriptionId/providers/Microsoft.SerialConsole/consoleServices/default" --api-version="2023-01-01"
```

- To get the current enabled or disabled status of Serial Console for a subscription, use the following commands:

```azurecli-interactive
$subscriptionId=$(az account show --output=json | jq -r .id)

az resource show --ids "/subscriptions/$subscriptionId/providers/Microsoft.SerialConsole/consoleServices/default" --output=json --api-version="2023-01-01" | jq .properties
```

### PowerShell

You can also use PowerShell to enable or disable Serial Console.

- To disable Serial Console for a subscription, use the following commands:

```azurepowershell-interactive
$subscription=(Get-AzContext).Subscription.Id

Invoke-AzResourceAction -Action disableConsole -ResourceId /subscriptions/$subscription/providers/Microsoft.SerialConsole/consoleServices/default -ApiVersion 2023-01-01
```

- To enable Serial Console for a subscription, use the following commands:

```azurepowershell-interactive
$subscription=(Get-AzContext).Subscription.Id

Invoke-AzResourceAction -Action enableConsole -ResourceId /subscriptions/$subscription/providers/Microsoft.SerialConsole/consoleServices/default -ApiVersion 2023-01-01
```

## Enabling least privilege access to Serial console using RBAC

To enable least privilege access to Serial Console, you need to create an Azure role with the required permissions that has rights to the virtual machine's (the virtual machine you need to access Serial Console on) resource group or the subscription the VM is in. You can assign this Azure role to users that need to access Serial Console.

The following actions are required in all clouds. In Azure Government and Azure China, see [Additional permissions for boot diagnostics storage accounts](#additional-permissions-for-boot-diagnostics-storage-accounts).

```Actions
"Microsoft.Compute/virtualMachines/start/action",
"Microsoft.Compute/virtualMachines/read",
"Microsoft.Compute/virtualMachines/write",
"Microsoft.Resources/subscriptions/resourceGroups/read",
"Microsoft.SerialConsole/serialPorts/connect/action"
```

The table below explains what each Azure action does:

| Azure Action | Description  |
|---|---|
| "Microsoft.Compute/virtualMachines/start/action" | Starts the virtual machine |
| "Microsoft.Compute/virtualMachines/read" | Get the properties of a virtual machine |
| "Microsoft.Compute/virtualMachines/write" | Creates a new virtual machine or updates an existing virtual machine |
| "Microsoft.Resources/subscriptions/resourceGroups/read | Gets or lists resource groups |
| "Microsoft.SerialConsole/serialPorts/connect/action" | Connect to a serial port |

The following JSON defines a custom role for Serial Console access in the Azure public cloud.

If you'd like to only assign access to VMs in a resource group, then delete the first value ` "/subscriptions/<subscriptionID>/"` in the `assignableScopes` property below.

If you'd like to assign access to VMs in a subscription, then delete the second value ` "/subscriptions/<subscriptionID>/resourceGroups/<resourceGroup>"` in the `assignableScopes` property below.

```json
{
    "properties": {
        "roleName": "Azure Serial Console Access Role",
        "description": "Serial Console access with least privilege.",
        "assignableScopes": [
            "/subscriptions/<subscriptionID>/",
            "/subscriptions/<subscriptionID>/resourceGroups/<resourceGroup>"
        ],
        "permissions": [
            {
                "actions": [
                    "Microsoft.Compute/virtualMachines/start/action",
                    "Microsoft.Compute/virtualMachines/read",
                    "Microsoft.Compute/virtualMachines/write",
                    "Microsoft.Resources/subscriptions/resourceGroups/read",
                    "Microsoft.SerialConsole/serialPorts/connect/action"
                ],
                "notActions": [],
                "dataActions": [],
                "notDataActions": []
            }
        ]
    }
}
```

For instructions on how to use the Azure portal to create a custom role for least privilege access to Serial console, read the following documentation [Create or update Azure custom roles using the Azure portal](/azure/role-based-access-control/custom-roles-portal).

For [Step 1: Determine the permissions you need](/azure/role-based-access-control/custom-roles-portal#step-1-determine-the-permissions-you-need), the permissions you need for the role are the Azure actions shown above.

For [Step 5: Assignable scopes](/azure/role-based-access-control/custom-roles-portal#step-5-assignable-scopes), set the scope to be the VM's resource group if you only want the user with the role to have access to a particular VM's Serial Console. You can also set the scope to be the subscription if you want the user to have Serial Console access to any VM in the subscription.

For instructions on how to use the Azure portal to assign roles, read the following documentation [Assign Azure roles using the Azure portal](/azure/role-based-access-control/role-assignments-portal?tabs=current).

### Additional permissions for boot diagnostics storage accounts

In Azure Government and Azure China, users also need the following actions on the boot diagnostics storage account.

| Azure action | Description |
|---|---|
| `Microsoft.Storage/storageAccounts/listKeys/action` | Returns the access keys for the storage account. |
| `Microsoft.Storage/storageAccounts/read` | Gets the storage account properties. |

## Next steps

* Learn more about the [Azure Serial Console for Linux VMs](../linux/serial-console-linux.md).
* Learn more about the [Azure Serial Console for Windows VMs](./serial-console-windows.md).
* Learn about [power management options within the Azure Serial Console](./serial-console-power-options.md).

 
