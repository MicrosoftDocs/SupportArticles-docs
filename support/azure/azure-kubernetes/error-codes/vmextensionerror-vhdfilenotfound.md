---
title: Troubleshoot VMExtensionError_VHDFileNotFound error when deploying AKS clusters
description: Troubleshoot VMExtensionError_VHDFileNotFound in AKS clusters. Learn the causes and step-by-step solutions to fix this error and deploy successfully.
ms.date: 12/23/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: axelg, chiragpa, v-leedennis, kaushika
ms.service: azure-kubernetes-service
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot the VMExtensionError_VHDFileNotFound message (or message OutboundConnFailVMExtensionError, or message K8SAPIServerConnFailVMExtensionError, or message K8SAPIServerDNSLookupFailVMExtensionError) so that I can successfully create and deploy an Azure Kubernetes Service (AKS) cluster.
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot the "VMExtensionError_VHDFileNotFound" error when deploying an AKS cluster

## Summary

This article explains how to troubleshoot the `VMExtensionError_VHDFileNotFound` error in Azure Kubernetes Service (AKS) when you try to create and deploy a cluster. It helps you restore connectivity and complete deployment successfully.

## Symptoms

When you try to create an AKS cluster, you receive the following error message.

> VMExtensionProvisioningError: VM has reported a failure when processing extension 'vmssCSE'.
>
> Message: CSE failed with 'VMExtensionError_VHDFileNotFound'. There was a connectivity issue between your cluster and required azure endpoints, please see `https://learn.microsoft.com/troubleshoot/azure/azure-kubernetes/error-codes/vhdfilenotfound` for more information.
>
> "In some logs, this may also appear as exit status=65 / ExitCode: 65"

## Cause

Under rare circumstances, the 65 exit code for the Azure Virtual Machine Scale Set custom script extension (`vmssCSE`) might happen instead of the following error codes.

| Error code name                             | Error code number |
|---------------------------------------------|-------------------|
| `OutboundConnFailVMExtensionError`          | 50                |
| `K8SAPIServerConnFailVMExtensionError`      | 51                |
| `K8SAPIServerDNSLookupFailVMExtensionError` | 52                |

This error occurs if a connectivity issue exists between your AKS cluster and the required Azure endpoints, such as `mcr.microsoft.com` or `acs-mirror.azureedge.net`.

## Solution

Review [outbound network and FQDN rules for Azure Kubernetes Service (AKS) clusters](/azure/aks/outbound-rules-control-egress) and ensure that you allow all API services fully qualified domain names (FQDN).

For detailed troubleshooting steps, refer to the following articles:

- [Troubleshoot the VMExtensionError_OutboundConnFail message](../error-codes/vmextensionerror-outboundconnfail.md)
- [Troubleshoot the VMExtensionError_K8SAPIServerConnFail message](../error-codes/vmextensionerror-k8sapiserverconnfail.md)
- [Troubleshoot the VMExtensionError_K8SAPIServerDNSLookupFail message](../error-codes/vmextensionerror-k8sapiserverdnslookupfail.md)

## References

- [General troubleshooting of AKS cluster creation issues](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md)
- [Outbound network and FQDN rules for Azure Kubernetes Service (AKS) clusters](/azure/aks/outbound-rules-control-egress)