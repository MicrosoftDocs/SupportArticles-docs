---
title: Avoid running as root in containers in AKS
description: Learn how to avoid running as root in containers on Azure Kubernetes Service by configuring securityContext settings to improve pod security. Start now.
ms.date: 12/29/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: chiragpa, andbar, haitch, v-leedennis, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Extensions, Policies and Add-Ons
ai-usage: ai-assisted
---
# Avoid running as root in containers in Azure Kubernetes Service

## Summary

This article explains how to avoid running as root in containers in Azure Kubernetes Service (AKS) and improve security by configuring the appropriate security context settings.

To improve security, don't run as a root user inside containers that are hosted on AKS. To run the container as a nonroot user, specify the following `securityContext` settings in the YAML file when you deploy a pod or other Azure Kubernetes resources.

### securityContext settings

Use the following `securityContext` settings to ensure that containers run as nonroot users:

- Resources:
    - **Pod**, **Deployment**, **DaemonSet**, **StatefulSet**, **ReplicaSet**, **ReplicationController**, **Job**, or **CronJob**
- Arguments:
    - **runAsNonRoot (Optional)** - If it's true, the container operates without root privileges. The default is **False**.
    - **runAsUser (Optional)** - If user number is anything other than **0** (root), the container runs by using that user ID (not the root user).

By default, the `securityContext` field is `empty ({})`. To implement these fields in the YAML file, see [Configure a security context for a pod or container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/). After you add these configurations, redeploy the pods to enforce the updates. If you omit the `securityContext` field, the pod runs as root.