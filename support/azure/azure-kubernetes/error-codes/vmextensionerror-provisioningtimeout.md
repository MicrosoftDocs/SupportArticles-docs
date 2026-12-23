---
title: Troubleshoot VMExtensionProvisioningTimeout error code in AKS
description: Fix the VMExtensionProvisioningTimeout error in AKS cluster deployments. Learn to identify the cause and resolve the issue quickly.
ms.date: 12/22/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: rissing, chiragpa, erbookbi, mariochaves, v-leedennis, v-weizhu, kaushika
ms.service: azure-kubernetes-service
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot the VMExtensionProvisioningTimeout error code so that I can successfully create and deploy an Azure Kubernetes Service (AKS) cluster.
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot the "VMExtensionProvisioningTimeout" error code in Azure Kubernetes Service

## Summary

This article discusses how to troubleshoot the `VMExtensionProvisioningTimeout` error code that occurs when you try to create and deploy an Azure Kubernetes Service (AKS) cluster.

## Prerequisites

Ensure that [Azure CLI](/cli/azure/install-azure-cli) is installed and configured (version 2.28.0 or a later version). If Azure CLI is already installed, run `az --version` to check the version number.

## Symptoms

When you try to create an AKS cluster by using Azure CLI, you receive the `VMExtensionProvisioningTimeout` error with text like the following example.

> Code: "VMExtensionProvisioningTimeout"
>
> Message: "Provisioning of VM extension `[extension name]` has timed out. Extension provisioning has taken too long to complete. The extension did not report a message. More information on troubleshooting is available at `https://aka.ms/vmextensionlinuxtroubleshoot`". 
>
> You also can [view the error details in the Azure portal](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md#find-aks-cluster-creation-errors-in-the-azure-portal).

## Cause

Several different issues can cause the `VMExtensionProvisioningError` class of errors. However, the troubleshooting steps are the same for all the issues. Possible causes are as follows:

- The custom script extension that provisions the virtual machines (VMs) can't connect to the endpoint that's used for downloading the Kubernetes binaries.
- The custom script extension that provisions the VMs can't connect to the endpoint that's used for downloading the CNI binaries.
- The custom script extension that provisions the VMs can't establish the required outbound connectivity to obtain packages.
- The cluster can't resolve the necessary Domain Name System (DNS) address to correctly provision the node.
- The custom script extension that provisions the VMs timed out while running a package management update (such as [apt-get](https://manpages.ubuntu.com/manpages/xenial/man8/apt-get.8.html) if the node pool uses Linux).

## Solution

Follow these steps:

1. If you set up egress filtering on the cluster (such as [custom user-defined routes](/azure/virtual-network/virtual-networks-udr-overview#custom-routes)), see [Limit network traffic with Azure Firewall in Azure Kubernetes Service (AKS)](/azure/aks/limit-egress-traffic) and [Outbound network and FQDN rules for AKS clusters](/azure/aks/outbound-rules-control-egress) to view the necessary prerequisites, and ensure that your setup meets the prerequisites.
1. On your DNS servers and firewall, ensure that nothing blocks the resolution of your cluster's fully qualified domain name (FQDN).
1. Because your custom DNS server might be configured incorrectly, review the following articles if FQDN resolution continues to be blocked:
    - [Create a private AKS cluster](/azure/aks/private-clusters)
    - [Private Azure Kubernetes service with custom DNS server](https://github.com/Azure/terraform/tree/00d15e09c54f25fb6387330c36aa4366122c5aaa/quickstart/301-aks-private-cluster)
    - [What is IP address 168.63.129.16?](/azure/virtual-network/what-is-ip-address-168-63-129-16)

## References

- [General troubleshooting of AKS cluster creation issues](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md)