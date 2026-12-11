---
title: Troubleshoot throttled error code (429) in AKS
description: Identify and fix the throttled error code (429) in AKS to restore cluster create and deploy operations. Follow these steps and troubleshoot faster today.
ms.date: 12/10/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: jovieir, chiragpa, v-weizhu, kaushika
ms.service: azure-kubernetes-service
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot the Throttled error code (status 429) so that I can successfully create and deploy an Azure Kubernetes Service (AKS) cluster.
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot the throttled error code (429) in Azure Kubernetes Service

## Summary

This article explains how to identify and resolve the throttled error (status 429) in Azure Kubernetes Service (AKS). Follow the steps in this article to fix AKS request throttling and successfully create and deploy your AKS cluster.

## Symptoms

When you try to create an AKS cluster, you receive the following "The PutManagedClusterHandler.PUT request limit has been exceeded" error message that shows a **SubCode** value of **Throttled** and a **Status** value of **429**.

> Category: ClientError;
>
> SubCode: Throttled;
>
> OrginalError: autorest/azure: Service returned an error. **Status=429**
>
> **Code="Throttled"**
>
> Message="> The PutManagedClusterHandler.PUT request limit has been exceeded for SubID='*\<subscription-id-guid>*', please retry again in X seconds. For more information, please visit aka.ms/aks/throttling";

Request throttling can occur on various Azure components, so the error message might be different depending on the type of resource where this issue occurs.

Resource provider throttling is independent of Azure Resource Manager (ARM) throttling. It's tailored to the operations of a specific resource provider. In this scenario, AKS resource provider throttling is specific to the AKS resource provider. It applies only to operations related to AKS resources.

## Cause

AKS throttles requests. For information about how AKS limits work and the specific limits per hour, see [Throttling limits on AKS resource provider APIs](/azure/aks/quotas-skus-regions#throttling-limits-on-aks-resource-provider-apis).

## Solution

To resolve this issue, examine and modify your access pattern of the throttled subscription. The following table lists the possible access patterns and corresponding solutions.

| Access pattern | Solution |
| -------------- | -------- |
| Automated scripts constantly run LIST operations against managedCluster resources. | Run the scripts less frequently. |
| Users attempt to deploy multiple AKS clusters in a short period of time. | Space out deployments or use different subscriptions.|
| Users attempt to modify the same AKS cluster multiple times consecutively. | Space out operations. Ensure successful completion before initiating another one.|
| Users attempt to add, modify, or delete one or more agentPools on the same AKS cluster. | Space out operations. Ensure successful completion before initiating another one. |

## References

[General troubleshooting of AKS cluster creation issues](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md)