---
title: Prepare AKS clusters for KEDA 2.15 and 2.14 breaking changes
description: Learn about KEDA 2.15 and 2.14 breaking changes in AKS and how to prepare your clusters. Follow this guide to avoid disruptions and stay up to date.
ms.service: azure-kubernetes-service
ms.date: 12/29/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: albarqaw, v-weizhu, kaushika
#Customer intent: As an Azure Kubernetes user, I want to understand changes in Event-driven Autoscaling Add-ons version 2.15 and version 2.14. 
ms.custom: sap:Extensions, Policies and Add-Ons
ai-usage: ai-assisted
---

# Prepare Azure Kubernetes Service clusters for KEDA 2.15 and 2.14 breaking changes 

## Summary

This article explores the key breaking changes that Event-driven Autoscaling (KEDA) add-ons 2.15 and 2.14 introduce. It also provides information about how to prepare your Azure Kubernetes Service (AKS) clusters for these updates.

## KEDA 2.15 and 2.14 breaking changes

Your AKS cluster Kubernetes version determines which KEDA version installs on your AKS cluster. For AKS clusters that run Kubernetes version 1.30, the system installs KEDA add-on version 2.14. The upcoming release of Kubernetes 1.32 on Azure ships together with KEDA add-on version 2.15.

### Breaking changes in KEDA 2.15

For AKS clusters that you upgrade to Kubernetes version 1.32, KEDA add-on version 2.15 introduces the following breaking changes:

- [Removal of pod-managed identities support](https://github.com/kedacore/keda/issues/5035). If you're using pod-managed identities, migrate to [workload identity for authentication](/azure/aks/keda-workload-identity).

### Breaking changes in KEDA 2.14

For AKS clusters that run Kubernetes version 1.30, KEDA add-on version 2.14 introduces the following breaking changes:

- [Removal of Azure Data Explorer `metadata.clientSecret` as it wasn't safe for managing secrets](https://github.com/kedacore/keda/issues/4514). To ensure safe handling of secrets, use `clientSecretFromEnv` instead.

- [Removal of the deprecated `metricName` from trigger metadata section](https://github.com/kedacore/keda/issues/4240).

    The two affected Azure scalers are **Azure Blob Scaler** and **Azure Log Analytics Scaler**. If you're using `metricName`, move `metricName` to outside the trigger metadata section to `trigger.name` in the trigger section to optionally name your trigger. The following examples show how to update configuration.

     Example before KEDA 2.14

     ```yaml
     triggers:
     - type: any-type
       metadata:
         metricName: "my-custom-name"
     ```

     Example by using KEDA 2.15 or 2.14

     ```yaml
     triggers:
     - type: any-type
       name: "my-custom-name"
       metadata:
     ```

## Frequently asked questions

### How can I determine whether KEDA breaking changes affect my cluster?

To determine whether your cluster is affected by the recent KEDA upgrades, follow these steps:

1. Identify the Kubernetes version of your AKS cluster. 

    Clusters that run Kubernetes versions 1.30 or later are affected by the KEDA upgrades (2.15 or 2.14). If you're on version 1.29 or earlier, these updates don't affect you. However, if you plan to upgrade your AKS cluster to Kubernetes version 1.30 or 1.31, review the changes and prepare accordingly before you upgrade.
     
    To check the cluster version, run the following Azure CLI command:

     ```
     az aks show --resource-group <your-resource-group> --name <your-cluster-name> --query kubernetesVersion
     ```
   Example of the output:
      
    ```output
    "1.30"
    ```

1. Review the configurations of KEDA scalers that are currently deployed in your cluster. Check whether Microsoft Entra pod-managed identities are used for authentication. The following command displays output only if you're using pod identity together with KEDA:
    
    ```bash
    kubectl get TriggerAuthentication --all-namespaces -o jsonpath='{range .items[?(@.spec.podIdentity.provider=="azure")]}{.metadata.namespace}{"/"}{.metadata.name}{"\n"}{end}'
    ```
    Example of the output:
    ```output
    NAME                      PODIDENTITY                 SECRET                 ENV            VAULTADDRESS  
    keda-trigger-auth-azure     yourPodIdentity    azure-secret                                  <URL>
    ```

### What steps can I take to mitigate KEDA breaking changes?

1. Migrate from Microsoft Entra pod-managed identities to workload identity for authentication. For more information, see [Use Microsoft Entra Workload ID with AKS](/azure/aks/workload-identity-overview?tabs=dotnet) and [Migrate from pod managed-identity to workload identity](/azure/aks/workload-identity-migrate-from-pod-identity).
1. Update scaler configurations to align with the new configuration requirements:

    - For **Azure Data Explorer Scaler**, replace `metadata.clientSecret` with `clientSecretFromEnv`. For more information about the `clientSecretFromEnv` definition, see  [Trigger Specifications](https://keda.sh/docs/2.15/scalers/azure-data-explorer/).
    - For **Azure Blob Scaler** and **Azure Log Analytics Scaler**, move `trigger.metadata.metricName` to `trigger.name`.

1. Test changes in a nonproduction environment. Deploy the updated configurations in a staging or development environment to ensure that they work correctly and don't affect your applications.
1. Monitor logs and alerts. After you make changes, monitor the cluster logs for any warnings or errors that are related to the new KEDA configuration and behavior.

### How can I get support if I have follow-up questions?

If you have questions or need help, [create a support request for KEDA add-on](https://ms.portal.azure.com/#create/Microsoft.Support/Parameters/%7B%0D%0A%09%22subId%22%3A+%22%22%2C%0D%0A%09%22pesId%22%3A+%2216450%22%2C%0D%0A%09%22supportTopicId%22%3A+%2232844723%22%2C%0D%0A%09%22contextInfo%22%3A+%22Keda214215%22%2C%0D%0A%09%22caller%22%3A+%22Keda214215comms%22%2C%0D%0A%09%22severity%22%3A+%223%22%0D%0A%7D).

[!INCLUDE [Third-party disclaimer](../../../includes/third-party-disclaimer.md)]
