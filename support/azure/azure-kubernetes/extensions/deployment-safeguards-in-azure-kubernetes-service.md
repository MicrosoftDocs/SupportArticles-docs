---
title: Troubleshoot Deployment Safeguards problems in AKS
description: Learn how to troubleshoot Deployment Safeguards in Azure Kubernetes Service (AKS). Fix blocked workloads, configuration errors, and enforcement issues. Get started now.
ms.date: 12/30/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: momajed, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Extensions, Policies and Add-Ons
ai-usage: ai-assisted
---
# Troubleshoot Deployment Safeguards problems in Azure Kubernetes Service

## Summary

Deployment Safeguards in Azure Kubernetes Service (AKS) help enforce Kubernetes best practices by using Azure Policy and Gatekeeper. While they offer valuable protection, a misconfiguration or misunderstanding of their behavior can cause blocked or mutated workloads. This guide helps you troubleshoot common issues when you use Deployment Safeguards in **Warn** or **Enforce** mode.

## Frequently asked questions

### Why aren't Deployment Safeguards taking effect?

#### Symptoms

- You deploy noncompliant resources, but you see no warnings or signs of enforcement.
- The Azure Policy dashboard shows a **Not started** value or an empty compliance status.

#### Solutions

- Verify that the Azure Policy add-on is enabled on the cluster. Run the following command.

``` bash
    az aks show \--resource-group \<rg-name\> \--name \<cluster-name\>
    \--query addonProfiles.azurepolicy
```

- Check whether the namespace is excluded.    

``` bash
    az aks safeguards show \--resource-group \<rg-name\> \--name
    \<cluster-name\>
```

### How can I disable Deployment Safeguards?

To disable deployment safeguards entirely, run the following command.

```bash
    az aks safeguards delete \--resource-group \<rg-name\> \--name
    \<cluster-name\>
```

### Why can I turn on Deployment Safeguards without Azure Policy permissions?

Deployment Safeguards uses Azure Policy as an implementation detail. To turn on Deployment Safeguards on an AKS cluster, you don't need the correct permissions to assign or delete Azure Policies. You only need permissions to the AKS Contributor role.

### Why does my deployment resource get admitted even though it doesn't follow best practices?

Deployment safeguards enforce best practice standards through Azure Policy controls. It has policies that validate against Kubernetes resources. To evaluate and enforce cluster components, Azure Policy extends [Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/). Gatekeeper enforcement also currently operates in a [fail-open model](https://open-policy-agent.github.io/gatekeeper/website/docs/failing-closed/#considerations). There are no guarantees that Gatekeeper will respond to our networking call. Therefore, we ensure that the validation doesn't run in such cases so that the denial doesn't block your deployments.

## Common Deployment Safeguards error scenarios

When configuring or using Deployment Safeguards, you might encounter error messages in the following situations.

### Configuration-related errors

- **Resource group locked**: The managed cluster's resource group has a resource lock that prevents modifications required for Deployment Safeguards.

- **Suspended subscription**: The Azure subscription containing the AKS cluster is in a suspended state.

- **Cluster in deleting state**: You can't configure Deployment Safeguards on a cluster that is currently being deleted.

- **Unsupported Kubernetes version**: The managed cluster is running a Kubernetes version earlier than 1.25, which Deployment Safeguards doesn't support.

### Input validation errors

- **Invalid namespace exclusion format**: Excluded namespaces must follow Kubernetes naming conventions. Values like `ns1,ns2` aren't valid - use proper Kubernetes regex patterns.

- **Invalid enforcement level**: The enforcement level must be either `Warn` or `Enforce`. Other values cause a validation error.

- **Malformed configuration parameters**: Other invalid input parameters trigger specific validation warnings based on the configuration being applied.

**Recommended action**: Review the specific warning message and correct the configuration issue before retrying the operation.

## Tips for managing safeguard policies

- All safeguard policies are bundled. You can't toggle them individually.

- Use the [AKS GitHub repo](https://github.com/Azure/AKS/issues) to request new safeguard features.

