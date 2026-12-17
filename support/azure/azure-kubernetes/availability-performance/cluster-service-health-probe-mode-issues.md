---
title: Troubleshoot AKS load balancer health probe mode
description: Troubleshoot AKS load balancer health probe mode issues, resolve common failures quickly, and use the steps to restore healthy traffic routing.
ms.date: 12/17/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: niqi, cssakscic, v-weizhu, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Node/node pool availability and performance, devx-track-azurecli, innovation-engine
ai-usage: ai-assisted
---

# Troubleshoot issues when enabling the Azure Kubernetes Service load balancer health probe mode

## Summary

This article provides guidance on troubleshooting issues related to the Azure Kubernetes Service (AKS) load balancer health probe mode.

The health probe mode feature enables you to configure how Azure Load Balancer checks the health of the nodes in your Azure Kubernetes Service (AKS) cluster. You can choose between two modes: Shared and ServiceNodePort. The Shared mode uses a single health probe for all external traffic policy cluster services that use the same load balancer. In contrast, the ServiceNodePort mode uses a separate health probe for each service. The Shared mode can reduce the number of health probes and improve the performance of the load balancer, but it requires some extra components to work properly. To enable this feature, see [How to enable the health probe mode feature by using Azure CLI](../availability-performance/cluster-service-health-probe-mode-issues#how-to-enable-the-health-probe-mode-feature-by-using-azure-cli).

## Symptoms 

When you create or update an AKS cluster by using Azure CLI and enable the health probe mode feature by using the `--cluster-service-load-balancer-health-probe-mode Shared` flag, the following problems can occur:

- The load balancer doesn't distribute traffic to the nodes as expected. 
- The load balancer reports unhealthy nodes even if they're healthy. 
- The health-probe-proxy sidecar container crashes or doesn't start. 
- The cloud-node-manager pod crashes or doesn't start.  

The following operations can also happen:

1. The resource provider frontend checks if the request is valid and updates the corresponding property in the `LoadBalancerProfile`.
1. The resource provider asynchronously calls the cloud provider configuration secret reconciler to update the cloud provider configuration secret based on the `LoadBalancerProfile`.
1. The overlay manager asynchronously reconciles the cloud-node-manager chart to enable the health-probe-proxy sidecar.

## Initial troubleshooting

To troubleshoot these problems, follow these steps:

1. Connect to your AKS cluster by using Azure CLI. Run the following command.

    ```azurecli
    export RESOURCE_GROUP="aks-rg"
    export AKS_CLUSTER_NAME="aks-cluster"
    az aks get-credentials --resource-group $RESOURCE_GROUP --name $AKS_CLUSTER_NAME --overwrite-existing
    ```

1. Use the `az aks show` command to check whether the health probe mode is configured in the `LoadBalancerProfile` property of your cluster.

    ```azurecli
    export RESOURCE_GROUP="aks-rg"
    export AKS_CLUSTER_NAME="aks-cluster"
    az aks show --resource-group $RESOURCE_GROUP --name $AKS_CLUSTER_NAME --query "networkProfile.loadBalancerProfile"
    ```

    Example output of the `az aks show` command showing the configured load balancer health probe mode.

    <!-- expected_similarity=0.3 -->

    ```output
    {
      "clusterServiceLoadBalancerHealthProbeMode": "Shared",
      "managedOutboundIPs": null,
      "outboundIPs": null,
      "outboundIPPrefixes": null,
      "allocatedOutboundPorts": null,
      "effectiveOutboundIPs": [
        {
          "id": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/MC_aks-rg_aks-cluster_eastus2/providers/Microsoft.Network/publicIPAddresses/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
        }
      ],
      "idleTimeoutInMinutes": 30,
      "loadBalancerSku": "standard",
      "managedOutboundIPv6": null
    }
    ```
    > [!NOTE]
    > If `clusterServiceLoadBalancerHealthProbeMode` is absent, no health probe mode is explicitly configured in the `LoadBalancerProfile`.


1. Check the cloud provider configuration. In modern AKS clusters, the cloud provider configuration is managed internally and the `ccp` namespace doesn't exist. Instead, check for cloud provider related resources and verify the `cloud-node-manager` pods are running properly. Run the following commands.

    ```bash
    # Check for cloud provider related ConfigMaps in kube-system
    kubectl get configmap -n kube-system | grep -i azure
    
    # Check if cloud-node-manager pods are running (indicates cloud provider integration is working)
    kubectl get pods -n kube-system | grep cloud-node-manager
    
    # Check the azure-ip-masq-agent-config if it exists
    kubectl get configmap azure-ip-masq-agent-config-reconciled -n kube-system -o yaml 2>/dev/null || echo "ConfigMap not found"
    ```

    Results after checking the cloud provider configuration.

    <!-- expected_similarity=0.3 -->

    ```output
    configmap/azure-ip-masq-agent-config-reconciled   1      11h
    
    cloud-node-manager-rfb2w                        2/2     Running   0          16m
    ```
    > [!NOTE]
    > After you enable Shared mode, reconciliation happens asynchronously. Allow time for it to complete before treating a missing `health-probe-proxy` sidecar or missing shared probe as a failure.
    >
    > In ServiceNodePort mode, the `health-probe-proxy` sidecar isn't deployed, and pods show `READY 1/1`.

1. Check the chart or overlay daemonset `cloud-node-manager` to see if the `health-probe-proxy` sidecar container is enabled. Use the `kubectl get ds` command to view the daemonset. Run the following commands.

    ```shell
    kubectl get ds -n kube-system cloud-node-manager -o yaml
    ```
    
    Results after checking the `cloud-node-manager` daemonset.

    <!-- expected_similarity=0.3 -->

    ```output
    apiVersion: apps/v1
    kind: DaemonSet
    metadata:
      name: cloud-node-manager
      namespace: kube-system
      ...
    spec:
      template:
        spec:
          containers:
          - name: cloud-node-manager
            image: mcr.microsoft.com/oss/kubernetes/azure-cloud-node-manager:xxxxxxxx
          - name: health-probe-proxy
            image: mcr.microsoft.com/oss/kubernetes/azure-health-probe-proxy:xxxxxxxx
          ...
    ```

1. Validate the Azure Load Balancer health probe for Shared mode.

   Get the node resource group and list the load balancers in that resource group:

   ```bash
   NODE_RG=$(az aks show --resource-group $RESOURCE_GROUP --name $AKS_CLUSTER_NAME --query nodeResourceGroup -o tsv)
   az network lb list --resource-group $NODE_RG --query "[].name" -o table
   ```

   For a public Standard Load Balancer, AKS typically names the cluster load balancer `kubernetes`. Set `LB_NAME` to the cluster load balancer name shown in the output if it differs:

   ```bash
   LB_NAME=kubernetes
   ```

   Confirm that the shared probe exists on the cluster load balancer:

   ```bash
   az network lb probe list --resource-group $NODE_RG --lb-name $LB_NAME -o table
   ```

   Expected: A probe named `cluster-service-shared-health-probe`, using protocol `Http` on port `10356`, with the request path `/healthz`.

   Confirm that the load-balancing rules use the shared probe:

   ```bash
   az network lb rule list --resource-group $NODE_RG --lb-name $LB_NAME --query "[].{name:name,frontendPort:frontendPort,probe:probe.id}" -o table
   ```
    Expected: the rules for Services with `externalTrafficPolicy: Cluster` reference `cluster-service-shared-health-probe`.

    > [!NOTE]
    > In ServiceNodePort mode, each Service with `externalTrafficPolicy: Cluster` has its own health probe that targets that Service's NodePort.


## Cause 1: The health probe mode isn't set to Shared or ServiceNodePort

The health probe mode feature works only with these two modes. If you use any other mode, the feature doesn't work. 

### Solution 1: Use the correct health probe mode

Use the Shared or ServiceNodePort mode when creating or updating your cluster. Use the `--cluster-service-load-balancer-health-probe-mode` flag to specify the mode. 

## Cause 2: The toggle for the health probe mode feature is off

The AKS team controls the toggle for the health probe mode feature. If the toggle is off, the feature doesn't work. 

### Solution 2: Turn on the toggle

Contact the AKS team to check if the toggle for the health probe mode feature is on or off. If it's off, ask them to turn it on for your subscription. 

## Cause 3: The load balancer SKU is Basic

The health probe mode feature works only with the Azure Standard Load Balancer SKU. If you use the Azure Basic Load Balancer SKU, the feature doesn't work.

### Solution 3: Use the Standard Load Balancer SKU

Use the Standard Load Balancer SKU when creating or updating your cluster. Use the `--load-balancer-sku` flag to specify the SKU. 

## Cause 4: The feature isn't registered

You need to register the health probe mode feature on your subscription. If the feature isn't registered, it doesn't work. 

### Solution 4: Register the feature

Before you create or update your cluster, register the feature for your subscription. Use the `az feature register` command to register the feature. Run the following commands. 

```azurecli
export FEATURE_NAME="EnableSLBSharedHealthProbePreview"
export PROVIDER_NAMESPACE="Microsoft.ContainerService"
az feature register --name $FEATURE_NAME --namespace $PROVIDER_NAMESPACE
```

Results after registering the feature for your subscription.

<!-- expected_similarity=0.3 -->

```output
{
  "id": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/providers/Microsoft.Features/providers/Microsoft.ContainerService/features/EnableAKSClusterServiceLoadBalancerHealthProbeMode",
  "name": "Microsoft.ContainerService/EnableAKSClusterServiceLoadBalancerHealthProbeMode",
  "properties": {
    "state": "Registering"
  },
  "type": "Microsoft.Features/providers/features"
}
```

## Cause 5: The Kubernetes version is earlier than v1.28.0

The health probe mode feature requires a minimum Kubernetes version of v1.28.0. If you use an older version, the feature doesn't work. 

### Solution 5: Upgrade the Kubernetes version

Use Kubernetes v1.28.0 or a later version when creating or updating your cluster. Use the `--kubernetes-version` flag to specify the version. 

## Known issues 

For Windows, the kube-proxy component doesn't start until you create the first non-high-performance computing (HPC) pod in a node. This issue affects the health probe mode feature and causes the load balancer to report unhealthy nodes. It's fixed in a future update.

## How to enable the health probe mode feature by using Azure CLI

To enable the health probe mode feature, run one of the following commands.

> [!NOTE]
> The `--cluster-service-load-balancer-health-probe-mode` parameter requires the `aks-preview` Azure CLI extension. For prerequisites and setup details, see [Shared Health probes](/azure/aks/shared-health-probes).

- Enable `ServiceNodePort` health probe mode (default) for a cluster.

```shell
export RESOURCE_GROUP="aks-rg"
export AKS_CLUSTER_NAME="aks-cluster"
az aks update --resource-group $RESOURCE_GROUP --name $AKS_CLUSTER_NAME --cluster-service-load-balancer-health-probe-mode ServiceNodePort 
```

Results after enabling `ServiceNodePort` health probe mode

```output
{
  "name": "aks-cluster",
  "location": "westeurope",
  "resourceGroup": "aks-rg",
  "kubernetesVersion": "1.37.x",
  "provisioningState": "Succeeded",
  "loadBalancerProfile": {
    "clusterServiceLoadBalancerHealthProbeMode": "Servicenodeport",
    ...
  },
  ...
}
```

- Enable `Shared` health probe mode for a cluster.

```shell
export RESOURCE_GROUP="MyAksResourceGroup"
export AKS_CLUSTER_NAME="MyAksCluster"
az aks update --resource-group $RESOURCE_GROUP --name $AKS_CLUSTER_NAME --cluster-service-load-balancer-health-probe-mode Shared
```

Results after enabling `Shared` health probe mode

```output
{
  "name": "MyAksCluster",
  "location": "westeurope",
  "resourceGroup": "MyAksResourceGroup",
  "kubernetesVersion": "1.37.x",
  "provisioningState": "Succeeded",
  "loadBalancerProfile": {
    "clusterServiceLoadBalancerHealthProbeMode": "Shared",
    ...
  },
  ...
}
```
