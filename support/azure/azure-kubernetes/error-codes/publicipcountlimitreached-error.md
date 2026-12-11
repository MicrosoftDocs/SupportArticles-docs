---
title: Troubleshoot PublicIPCountLimitReached error code in AKS
description: Learn how to troubleshoot the PublicIPCountLimitReached error in Azure Kubernetes Service (AKS), and follow the steps to request a public IP quota increase today.
ms.date: 12/08/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: chiragpa, v-leedennis, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
#Customer intent: As an Azure Kubernetes Service (AKS) user, I want to troubleshoot an Azure Kubernetes Service cluster upgrade that failed because of a PublicIPCountLimitReached error so that I can upgrade the cluster successfully.
ai-usage: ai-assisted
---
# Troubleshoot the "PublicIPCountLimitReached" error code in Azure Kubernetes Service

## Summary

This article helps you troubleshoot the "PublicIPCountLimitReached" error in Azure Kubernetes Service (AKS) and resolve it by requesting a public IP quota increase. The error occurs when you create, update, or upgrade an AKS cluster, or when any other action triggers the creation of a public IP address, such as deploying a Kubernetes Service-type public load balancer.

## Symptoms

An AKS cluster creation, update, upgrade, or other operation that triggers the creation of a Public IP address, such as deploying a Kubernetes Service that has a Public Load Balancer, fails and returns a "PublicIPCountLimitReached" error message.

## Cause

This error occurs if you reach the maximum number of public IP addresses that are allowed for your subscription. The limit varies based on your subscription type. For more information about public IP address limits, refer to [this detailed guide](/azure/azure-resource-manager/management/azure-subscription-service-limits#publicip-address).

## Solution

To increase the public IP limit or quota for your subscription, follow these steps:

1. Go to the [Azure portal](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2), and select the subscriptions for which you're performing the operation.
1. In the **Settings** section, select **Usage + quotas**. Set the **Provider** to **Networking**, and optionally filter by the region of your AKS cluster.
1. Locate the **Public IP Addresses** record. On the same line, select the **Create a new support request** button. 

   :::image type="content" source="media/publicipcountlimitreached-error/submit-quotas-request.png" alt-text="Screenshot of creating a support request for a Public IP address quota increase." lightbox="media/publicipcountlimitreached-error/submit-quotas-request.png":::

1. On the **New support request** page, specify the new limit that you require, and then follow the instructions to create the support request.

   :::image type="content" source="media/publicipcountlimitreached-error/new-limit-public-ip.png" alt-text="Screenshot of specifying the new limit for public IP addresses." lightbox="media/publicipcountlimitreached-error/new-limit-public-ip.png":::

After the quota change takes effect, retry the operation that initially triggered the "PublicIPCountLimitReached" error.