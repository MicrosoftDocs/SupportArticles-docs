---
title: Troubleshoot ServicePrincipalValidationClientError error code in AKS
description: Troubleshoot the ServicePrincipalValidationClientError error in AKS. Learn how to reset or replace an invalid service principal secret so you can deploy your cluster.
ms.date: 12/09/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ai-usage: ai-assisted
ms.reviewer: rissing, chiragpa, erbookbi, momajed, v-leedennis, v-weizhu, kaushika
ms.service: azure-kubernetes-service
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot the ServicePrincipalValidationClientError error code so that I can successfully create and deploy an Azure Kubernetes Service (AKS) cluster.
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
---
# Troubleshoot the "ServicePrincipalValidationClientError" error code in Azure Kubernetes Service

## Summary

This article helps you troubleshoot the `ServicePrincipalValidationClientError` error that occurs when you create and deploy an Azure Kubernetes Service (AKS) cluster. Learn how to reset the service principal secret or create a new service principal so that your cluster deployment succeeds.

## Prerequisites

Ensure you have [Azure CLI](/cli/azure/install-azure-cli) installed and configured (version 2.0.59 or later). If Azure CLI is already installed, find the version number by running `az --version`.

## Symptoms

When you try to deploy an AKS cluster, you receive the following error message.

> adal: Refresh request failed. Status Code = '401'.
>
> Response body: {
>
> "error": "invalid_client",
>
> "error_description": "AADSTS7000215: **Invalid client secret provided. Ensure the secret being sent in the request is the client secret value, not the client secret ID, for a secret added to app '123456789-1234-1234-1234-1234567890987'.\r\n**
>
> Trace ID: 12345\r\n
>
> Correlation ID: 6789\r\n
>
> Timestamp: 2022-02-03 03:07:11Z",
>
> "error_codes": [7000215],
>
> "timestamp": "2022-02-03 03:07:11Z",
>
> "trace_id": "12345",
>
> "correlation_id": "6789",
>
> "error_uri": "<https://login.microsoftonline.com/error?code=7000215>"
>
> } Endpoint <https://login.microsoftonline.com/123456787/oauth2/token?api-version=1.0>

## Cause

The secret you provide for the highlighted service principal isn't valid.

## Solution 1: Reset the service principal secret in AKS

To resolve this issue, reset the service principal secret by using one of the following methods:

- Reset the service principal's credential by running the [az ad sp credential reset](/cli/azure/ad/sp/credential#az-ad-sp-credential-reset) command.

  ```azurecli-interactive
  az ad sp credential reset --name "aaaaaaaa-0b0b-1c1c-2d2d-333333333333" --query password --output tsv
  ```

- Specify the expiration date by running the following command. 

  ```azurecli-interactive
  az ad sp credential reset --name <service-principal-name> --credential-description "New secret for AKS" --years 1
  ```

The preceding command resets the secret and displays it as output. Then, specify the new secret when you try to create the new cluster again.

For failed operations in an existing cluster, ensure that you update your AKS cluster with the new secret.

```azurecli-interactive
az aks update-credentials --resource-group <resource-group> --name <aks-cluster> --reset-service-principal --client-secret <new-client-secret>
```

## Solution 2: Create a new service principal for AKS

Create a new service principal and get the secret that's associated with it by running the [az ad sp create-for-rbac](/cli/azure/ad/sp#az-ad-sp-create-for-rbac) command.

```azurecli-interactive
az ad sp create-for-rbac --role Contributor
```

The output of the command resembles the following JSON string.

```json
{
  "appId": "00001111-aaaa-2222-bbbb-3333cccc4444",
  "name": "aaaaaaaa-0000-1111-2222-bbbbbbbbbbbb",
  "password": "bbbbbbbb-1c1c-2d2d-3e3e-444444444444",
  "tenant": "cccccccc-2d2d-3e3e-4f4f-555555555555"
}
```

Note the `appId` and `password` values that are generated. After you get these values, rerun the cluster creation command for the new service principal and secret.

To update your AKS cluster with the new service principal's credential, run the following command.

```azurecli-interactive
az aks update-credentials --resource-group <resource-group> --name <aks-cluster> --service-principal <new-client-id> --client-secret <new-client-secret>
```

## References

- [General troubleshooting of AKS cluster creation issues](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md)