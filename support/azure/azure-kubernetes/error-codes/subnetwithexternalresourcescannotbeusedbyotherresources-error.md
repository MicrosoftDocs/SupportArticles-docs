---
title: Troubleshoot SubnetWithExternalResourcesCannotBeUsedByOtherResources error code in AKS
description: Learn how to fix the SubnetWithExternalResourcesCannotBeUsedByOtherResources error in AKS when you create, update, or scale a cluster. Follow these steps to resolve it.
ms.date: 12/09/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: chiragpa, eddie, axelg, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot the "SubnetWithExternalResourcesCannotBeUsedByOtherResources" error code in Azure Kubernetes Service

## Summary

This article helps you troubleshoot the "SubnetWithExternalResourcesCannotBeUsedByOtherResources" error code that occurs when you create, update, or scale an Azure Kubernetes Service (AKS) cluster. It explains the cause and describes how to free the subnet or use a new one so that your operation succeeds.

## Symptoms

When you attempt to create an AKS cluster or perform an **update** or **scale** operation on an existing AKS cluster, you might encounter the following error message.

> Code: SubnetWithExternalResourcesCannotBeUsedByOtherResources  
> Error Message: Subnet \<URI of subnet1> referenced by \<URI of the AKS resource referencing the subnet1> cannot be used because it contains external resources. The external resources in this subnet are \<URI of the external reference used by subnet1>. You need to delete these external resources before deploying into this subnet.

## Cause

This error is related to the configuration of subnets. It means that you're trying to use a subnet that already has external resources associated with it for another resource. However, a subnet that has external resources associated with it can't be used by other resources. For more information, see [Effect of subnet delegation on your subnet](/azure/virtual-network/subnet-delegation-overview#effect-of-subnet-delegation-on-your-subnet).

## Solution
  
If you need to use the subnet for another resource, use one of the following methods:

- Create a new subnet and associate it with the new resource.
- Delete the external references, including service association links, subnet delegations, and so on.