---
title: AKS container CPU and memory limits not enforced
description: Fix AKS container CPU and memory limits not being enforced with Azure Policy Add-on. Learn how to configure resource limits and resolve deployment errors.
ms.date: 12/31/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: momajed, cssakscic, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Extensions, Policies and Add-Ons
ai-usage: ai-assisted
---
# Azure Kubernetes Service container CPU and memory limits not enforced

## Summary

This article provides a solution to an issue where CPU and memory limits aren't enforced for AKS containers when you use the Azure Policy Add-on for Azure Kubernetes Service (AKS). Follow the steps in this article to configure resource limits and resolve deployment errors in your AKS cluster.

## Symptoms

When you deploy an application to an AKS cluster, you receive an error like the following sample.

> "validation.gatekeeper.sh" denied the request: [container-must-have-limits] container \<name> has no resource/memory limit

## Cause

You didn't configure CPU and memory limits in the container specification.

## Resolution

To resolve this issue, ensure that your cluster enforces container CPU and memory limits. Follow these steps:

1. Run the following command to check the compliance of your cluster.

    ```console
    kubectl describe k8sazurecontainerlimits 
    ```
    
    This command provides information about the current CPU and memory limits that are configured for your containers. 

1. Configure the CPU and memory limits for all your existing deployments in the container specification. Here's an example.

    ```yaml
    spec: 
      containers: 
      - name: cache-service 
        image: xasag94215/flask-cache 
        ports: 
        - containerPort: 5000 
          name: rest 
        resources: 
          requests: 
            cpu: 25m 
            memory: 64Mi 
          limits: 
            cpu: 410m 
            memory: 512Mi 
     ```

      > [!NOTE]
      > Adjust the CPU and memory values based on your specific requirements. 

1. After updating the container specification, trigger a rescan or on-demand scan to evaluate the compliance status. You can use the Azure CLI to perform an on-demand evaluation scan. For more information about starting an on-demand scan, see [On-demand evaluation scan - Azure CLI](/azure/governance/policy/how-to/get-compliance-data#on-demand-evaluation-scan---azure-cli). 