---
title: Troubleshoot OrasPullUnauthorizedVMExtensionError (error code 212) message when deploying AKS clusters
description: Fix OrasPullUnauthorizedVMExtensionError (212) in AKS. Resolve kubelet identity and ACR permission issues to successfully deploy your AKS cluster.
ms.date: 12/22/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: xinhl, v-weizhu, kaushika
ms.service: azure-kubernetes-service
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot the OrasPullUnauthorizedVMExtensionError error code (OrasPullUnauthorizedVMExtensionError (212)) so that I can successfully create and deploy an Azure Kubernetes Service (AKS) cluster.
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot the "OrasPullUnauthorizedVMExtensionError" (error code 212) message when deploying an Azure Kubernetes Service cluster

## Summary

This article discusses how to identify and resolve the `OrasPullUnauthorizedVMExtensionError` (error code 212) message that occurs when you try to create and deploy an Azure Kubernetes Service (AKS) cluster.

## Symptoms

When you try to create an AKS cluster with the outbound type `none` or `block`, you receive the following error message.

> VMExtensionProvisioningError: VM has reported a failure when processing extension 'vmssCSE'.
>
> Error message: "Enable failed: failed to execute command: command terminated with exit status=212
>
> Bootstrap Container Registry authorization failed. Please ensure kubelet identity has pull access to the registry.

## Cause

For [network isolated cluster](/azure/aks/concepts-network-isolated), egress traffic is limited. The feature introduces a private Azure Container Registry (ACR) cache that acts as a proxy to download necessary binaries or images from Microsoft Artifact Registry (MAR) for AKS bootstrap. Disable anonymous access to the ACR. The AKS node uses the kubelet identity to access the ACR. If you don't set the `acrpull` permission correctly or don't bind the kubelet identity to the VM instance, an unauthorized error occurs.

## Solution

To resolve this error, follow these steps:

1. Access the virtual machine (VM) instance using Secure Shell (SSH) to get the log file `/var/log/azure/cluster-provision.log`. Review the log to determine if the issue is related to a 401 error, Azure Instance Metadata Service (IMDS) connection timeout, or an identity not found with HTTP code 400.
1. Retrieve the ACR resource ID that AKS uses as the bootstrap ACR by running the following command:

    ```console
    export REGISTRY_ID=$(az aks show -g ${RESOURCE_GROUP} -n ${CLUSTER_NAME} --query 'bootstrapProfile.containerRegistryId' -o tsv)
    ```

1. If the issue is related to a 401 unauthorized error, ensure that the AKS identity has the necessary ACR role to authorize with the registry. Check the ACR registry's role assignments to see if there's an existing role assignment for the AKS identity.

   To ensure that the AKS identity has permissions to the ACR registry, first obtain the AKS identity's principal ID by running the following command.

   ```console
   export KUBELET_IDENTITY_PRINCIPAL_ID=$(az aks show -g ${RESOURCE_GROUP} -n ${CLUSTER_NAME} --query 'identityProfile.kubeletidentity.clientId' -o tsv)
   ```
    
   Next, assign the correct ACR role to the AKS identity. If your registry's role assignment permissions mode is "ABAC-enabled" and configured to "RBAC Registry + ABAC Repository Permissions," you must assign the `Container Registry Repository Reader` role. Otherwise, if your registry's role assignment permissions mode isn't ABAC-enabled and is only configured to "RBAC Registry Permissions," you must assign the `AcrPull` role. For more information about ABAC-enabled ACR registries and the different roles required, see [https://aka.ms/acr/auth/abac](https://aka.ms/acr/auth/abac).
   
   For ABAC-enabled registries, run the following command. For non-ABAC-enabled registries, replace `Container Registry Repository Reader` in the following command with `AcrPull`.
   
   ```console
   az role assignment create --role "Container Registry Repository Reader" --scope ${REGISTRY_ID} --assignee-object-id ${KUBELET_IDENTITY_PRINCIPAL_ID} --assignee-principal-type ServicePrincipal
   ```
    
1. If the log error indicates that the identity isn't found, manually bind the kubelet identity to the Virtual Machine Scale Set (VMSS) for a quick fix.
1. If the issue is related to IMDS connection timeout, submit a support ticket.
1. Reconcile the cluster if you complete the preceding operations.

## References

- [General troubleshooting of AKS cluster creation issues](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md)
- [Network isolated Azure Kubernetes Service (AKS) clusters](/azure/aks/concepts-network-isolated)
- [Container registry authentication managed identity](/azure/container-registry/container-registry-authentication-managed-identity)