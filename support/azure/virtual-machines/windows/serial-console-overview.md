---
title: Azure Serial Console
description: Use the Azure Serial Console to connect to Linux and Windows VMs when SSH or RDP isn't available. Learn about regions and prerequisites, and get started.
services: virtual-machines
documentationcenter: ''
manager: dcscontentpm
tags: azure-resource-manager
ms.service: azure-virtual-machines
ms.tgt_pltfrm: vm
ms.workload: infrastructure-services
ms.date: 12/18/2026
author: kaushika-msft
ms.author: kaushika
ms.topic: troubleshooting
ms.reviewer: mimckitt, mbifeld
ms.custom: sap:Cannot connect to my VM
ai-usage: ai-assisted
---

# Azure Serial Console

**Applies to:** :heavy_check_mark: Linux VMs :heavy_check_mark: Windows VMs

[!INCLUDE [Feedback](../../../includes/feedback.md)]

## Summary

This article provides an overview of the Azure Serial Console, including its functionality, supported regions, and prerequisites for access.

Serial Console in the Azure portal provides access to a text-based console for virtual machines (VMs) and virtual machine scale set instances running either Linux or Windows. Serial Console connects to the ttyS0 or COM1 serial port of the VM or virtual machine scale set instance, providing access independent of the network state. You can access the serial console by using the Azure portal or [Azure CLI](/cli/azure/serial-console). Only users with an access role of Contributor or higher to the VM or virtual machine scale set can use the serial console.

Serial Console works in the same manner for VMs and virtual machine scale set instances. In this article, all mentions to VMs implicitly include virtual machine scale set instances unless otherwise stated.

## Regions

Serial Console is available for virtual machines and virtual machine scale sets in the following regions:

- Australia Central
- Australia Central 2
- Australia East
- Australia Southeast
- Austria East
- Belgium Central
- Brazil South
- Brazil Southeast
- Canada Central
- Canada East
- Central India
- Central US
- Central US EUAP
- Chile Central
- China East 2
- China East 3
- China North 2
- China North 3
- Denmark East
- East Asia
- East US
- East US 2 EUAP
- East US 2
- East US 3
- France Central
- France South
- Germany North
- Germany West Central
- India South Central
- Indonesia Central
- Israel Central
- Israel Northwest
- Italy North
- Japan East
- Japan West
- Korea Central
- Korea South
- Malaysia West
- Mexico Central
- New Zealand North
- North Central US
- North Europe
- Norway East
- Norway West
- Poland Central
- Qatar Central
- Saudi Arabia East
- South Africa North
- South Africa West
- South Central US
- Southeast Asia
- Southeast Asia 3
- South India
- Spain Central
- Sweden Central
- Sweden South
- Switzerland North
- Switzerland West
- Taiwan North
- UAE Central
- UAE North
- UK South
- UK West
- West Central US
- West Europe
- West India
- West US
- West US 2
- West US 3
- US Gov Arizona
- US Gov Texas
- US Gov Virginia

## Prerequisites to access the Azure Serial Console

To access the Serial Console on your VM or virtual machine scale set instance, you need the following:

- Enable boot diagnostics for the VM.
- A user account that uses password authentication within the VM. You can create a password-based user by using the [reset password](/azure/virtual-machines/extensions/vmaccess#reset-password) function of the VM access extension. Select **Reset password** from the **Help** section.
- The Azure account accessing Serial Console must have the [Virtual Machine Contributor role](/azure/role-based-access-control/built-in-roles#virtual-machine-contributor) on the VM.
- Classic deployments aren't supported. Your VM or virtual machine scale set instance must use the Azure Resource Manager deployment model.

In Azure Government and Azure China, you also need the Virtual Machine Contributor role or equivalent permissions on the boot diagnostics storage account. For a custom storage account, **Allow storage account key access** must be enabled.

## Get started with Serial Console

You can access Serial Console for VMs and virtual machine scale set through the Azure portal or [Azure CLI](/cli/azure/serial-console).

### Access Serial Console for Virtual Machines via Azure portal

To use Serial Console for VMs, select **Serial console** within the **Help** section in the Azure portal.

1. Open the [Azure portal](https://portal.azure.com).

1. Go to **All resources** and select a Virtual Machine. The overview page for the VM opens.

1. Scroll down to the **Help** section and select **Serial console**. A new pane with the serial console opens and starts the connection.

   :::image type="content" source="media/serial-console-overview/connect-vm.gif" alt-text="Animated GIF shows process of starting the connection to the serial console for VM." lightbox="media/serial-console-overview/connect-vm.gif":::

### Access Serial Console for Virtual Machine Scale Sets via Azure portal

Serial Console is available for virtual machine scale sets, and you can access it on each instance within the scale set. You need to go to the individual instance of a virtual machine scale set to see the **Serial console** button. If your virtual machine scale set doesn't have boot diagnostics enabled, update your virtual machine scale set model to enable boot diagnostics, and then upgrade all instances to the new model to access the serial console.

1. Open the [Azure portal](https://portal.azure.com).

1. Go to **All resources** and select a Virtual Machine Scale Set. The overview page for the virtual machine scale set opens.

1. Go to **Instances**.

1. Select a virtual machine scale set instance.

1. From the **Help** section, select **Serial console**. A new pane with the serial console opens and starts the connection.

   :::image type="content" source="media/serial-console-overview/connect-vm-scale-sets.gif" alt-text="Animated GIF shows process of starting the connection to the serial console for VM Scale Sets." lightbox="media/serial-console-overview/connect-vm-scale-sets.gif":::

### Access Serial Console via Azure CLI

To use Azure CLI to connect to the Serial Console of a virtual machine or virtual machine scale set instance that runs Linux or Windows, see [az serial-console](/cli/azure/serial-console#az-serial-console-connect).

If you don't have Azure CLI installed, install it by using the instructions in [How to install the Azure CLI](/cli/azure/install-azure-cli).

> [!NOTE]
> The serial-console extension automatically installs the first time you run an `az serial-console` command. If you already installed the serial-console extension, ensure that you have the latest version by running the `az extension add --name serial-console --upgrade` command.

### TLS 1.2 in Serial Console

Serial Console uses TLS 1.2 end-to-end to secure all communication within the service. In Azure Government and Azure China, configure TLS 1.2 separately for custom boot diagnostics storage accounts. For instructions, see [Configure the minimum TLS version for a storage account](/azure/storage/common/transport-layer-security-configure-minimum-version).

## Advanced uses for Serial Console

Besides console access to your VM, you can use the Azure Serial Console for the following tasks:

- Send a [system request command to your VM](../linux/serial-console-nmi-sysrq.md).
- Send a [non-maskable interrupt to your VM](../linux/serial-console-nmi-sysrq.md).
- Gracefully [reboot or forcefully power-cycle your VM](serial-console-power-options.md).

## Next steps

See the sidebar for more Serial Console documentation.

- [Serial Console for Linux VMs](../linux/serial-console-linux.md).
- [Serial Console for Windows VMs](serial-console-windows.md).

 
