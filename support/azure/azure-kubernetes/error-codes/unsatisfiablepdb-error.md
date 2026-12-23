---
title: Troubleshoot UnsatisfiablePDB error with AKS cluster upgrades
description: Fix the UnsatisfiablePDB error in AKS cluster upgrades by resolving Pod Disruption Budget issues that block node drain. Get your cluster upgraded successfully.
ms.date: 12/11/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: chiragpa, v-weizhu, addobres, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
#Customer intent: As an Azure Kubernetes Services (AKS) user, I want to troubleshoot an Azure Kubernetes Service cluster upgrade that failed because of a UnsatisfiablePDB error so that I can upgrade the cluster successfully.
ai-usage: ai-assisted
---
# Troubleshoot the "UnsatisfiablePDB" error with Azure Kubernetes Service cluster upgrades

## Summary

This article helps you resolve the "UnsatisfiablePDB" error that occurs when you upgrade an Azure Kubernetes Service (AKS) cluster. Learn how to find the blocking Pod Disruption Budget (PDB) and fix it so the cluster upgrade completes successfully.

## Prerequisites

Ensure you have Azure CLI version 2.53.0 or later installed and configured. Run `az --version` to find your installed version. If you need to install or upgrade the Azure CLI, see [How to install the Azure CLI](/cli/azure/install-azure-cli).

## Symptoms

An AKS cluster upgrade operation fails with the following error message.

> Code: UnsatisfiablePDB  
> Message: 1 error occurred:  
> \* PDB \<pdb-namespace>/\<pdb-name> has maxunavailble == 0 can't proceed with put operation

## Cause

Before starting an upgrade operation, AKS checks the cluster for any existing [Pod Disruption Budgets (PDBs)](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-budgets) that have the `maxUnavailable` parameter set to 0. Such PDBs are likely to block node drain operations. If node drain operations are blocked, the cluster upgrade operation can't complete successfully. This might potentially cause the cluster to be in a failed state.

After receiving the "UnsatisfiablePDB" error, you can confirm the PDB's status by running the following command.

```console
$ kubectl get pdb <pdb-name> -n <pdb-namespace>
```

The output of this command should be similar to the following one:

```output
NAME         MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
<pdb-name>   N/A             0                 0                     49s
```

If the value of `MAX UNAVAILABLE` is 0, the node drain fails during the upgrade process.

To resolve this issue, use one of the following solutions.

## Solution 1: Adjust the PDB's "maxUnavailable" parameter

> [!NOTE]
> Use this solution if you can edit the PDB resource directly.

Follow these steps:

1. Set the PDB's `maxUnavailable` parameter to `1` or a greater value. For more information, see [Specifying a PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#specifying-a-poddisruptionbudget).
1. Retry the AKS cluster upgrade operation.

## Solution 2: Back up, delete, and redeploy the PDB

> [!NOTE]
> Use this solution if directly editing the PDB resource isn't viable.

Follow these steps:

1. Back up the PDB using the following command:

   ```console
   $ kubectl get pdb <pdb-name> -n <pdb-namespace> -o yaml > pdb_backup.yaml
   ```

1. Delete the PDB using the following command:

   ```console
   $ kubectl delete pdb <pdb-name> -n <pdb-namespace>
   ```

1. Retry the AKS cluster upgrade operation.
1. If the AKS cluster upgrade operation succeeds, redeploy the PDB using the following command:

   ```console
   $ kubectl apply -f pdb_backup.yaml
   ```