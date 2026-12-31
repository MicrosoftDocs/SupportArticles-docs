---
title: AKS upgrade fails when using an Azure custom policy
description: Resolve AKS upgrade failures caused by Azure custom policies blocking upgrades. Learn how to fix this issue by starting the upgrade in the Azure portal.
ms.date: 12/30/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: cssakscic, v-rekhanain, v-leedennis, momajed, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Extensions, Policies and Add-Ons
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot why a Kubernetes upgrade fails when I'm using an Azure custom policy so that I can use the Azure Policy Add-on for an upgraded Azure Kubernetes Service cluster successfully.
ai-usage: ai-assisted
---
# Azure Kubernetes Service upgrade fails when using an Azure custom policy

## Summary

This article explains how to resolve Azure Kubernetes Service (AKS) upgrade failures that occur when an Azure custom policy blocks the upgrade. Learn the cause of this issue and how to fix it by starting the upgrade in the Azure portal instead of Azure CLI.

## Symptoms

You see a message in the [Azure portal](https://portal.azure.com) that indicates that your AKS cluster is compliant with your Azure custom policy. However, when you try to upgrade AKS, the custom policy blocks the upgrade attempt.

## Cause

During an AKS upgrade, the policies that are defined for the upgrade might differ from the policies that are defined for a running cluster. This scenario can create policy-related issues that appear only during the upgrade process. The scenario might occur if you start the upgrade process by using Azure CLI.

## Solution

Try using the [Azure portal](https://portal.azure.com) instead of Azure CLI to start the upgrade.