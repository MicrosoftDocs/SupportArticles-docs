---
title:  Troubleshoot issues with IoT capabilities
description: Provides a resolution to solve issues with IoT capabilities in Dynamics 365 Field Service.
ms.reviewer: vhorvath, v-wendysmith
ms.date: 12/16/2026
ms.custom: sap:IoT - Connected Field Service
---
# Troubleshoot issues with IoT capabilities in Dynamics 365 Field Service

## Summary

This article helps you resolve issues with the Internet of Things (IoT) capabilities in Microsoft Dynamics 365 Field Service.

## Symptoms

You encounter unexpected behavior with IoT capabilities in Dynamics 365 Field Service. For example, a device that you can't register, or a failure to pull device data.

## Solution

Review the Azure IoT logic apps to help diagnose the issue.

1. Sign in to the [Azure portal](https://portal.azure.com). Go to **Resource Groups** and select the resource group where Azure IoT is deployed.
1. There are two logic apps between IoT and Field Service. Select one depending on if you think the issue originates in Field Service (contains "CRM" in the app name), or if it originates in Azure IoT.
1. Review the list of jobs that run when the system performs actions. For example, when you attempt to register a device, the logic app runs.
1. Select a failed run and view the logic app to understand where an error might have occurred.

Use the information in failed logic apps to diagnose the issue. If you need to [create a Dynamics 365 support ticket](https://dynamics.microsoft.com/contact-us/), that information is also helpful for the Microsoft support team.

> [!NOTE]
> Don't edit the logic apps that the solution deploys.
