---
title: Troubleshoot VMExtensionError_OutboundConnFail error code in AKS
description: Fix the VMExtensionError_OutboundConnFail error in AKS. Learn to diagnose and resolve outbound connectivity failures when creating or starting an AKS cluster.
ms.date: 12/22/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: rissing, chiragpa, v-leedennis, jovieir, kaushika
ms.service: azure-kubernetes-service
ms.custom: sap:Create, Upgrade, Scale and Delete operations (cluster or nodepool)
ai-usage: ai-assisted
---
# Troubleshoot the "VMExtensionError_OutboundConnFail" error code in Azure Kubernetes Service

## Summary

This article describes how to identify and resolve the `VMExtensionError_OutboundConnFail` error code (also known as the `ERR_OUTBOUND_CONN_FAIL` message, error number 50) that might occur if you try to start or create and deploy an Azure Kubernetes Service (AKS) cluster.

## Prerequisites

Ensure the following prerequisites are installed before troubleshooting:

- The [Netcat](https://linuxcommandlibrary.com/man/netcat) (nc) command-line tool.
- The [dig](https://linux.die.net/man/1/dig) command-line tool.
- The Client URL ([curl](https://curl.se/download.html)) tool.

## Symptoms

When you try to start or create an AKS cluster, you receive the following error message:

> Unable to establish outbound connection from agents, please see <https://aka.ms/aks-required-ports-and-addresses> for more information.
>
> Code: "VMExtensionProvisioningError"
>
> Message: CSE failed with 'VMExtensionError_OutboundConnFail'. AKS Node provisioning failed due to inability to establish outbound connectivity to obtain packages with exit status 50. Please refer to https://aka.ms/aks/outbound-rules-control-egress  and https://aka.ms/aks/vmextensionerror_outboundconnfail for troubleshooting.
>
> "In some logs, this may also appear as exit status=50 / ExitCode: 50"

## Cause

The custom script extension that downloads the necessary components to provision the nodes couldn't establish the necessary outbound connectivity to obtain packages. For public clusters, the nodes try to communicate with the Microsoft Container Registry (MCR) endpoint (`mcr.microsoft.com`) on port 443.

There are many reasons why the traffic might be blocked. In any of these situations, the best way to test connectivity is to use the Secure Shell protocol (SSH) to connect to the node. To make the connection, follow the instructions in [Connect to Azure Kubernetes Service (AKS) cluster nodes for maintenance or troubleshooting](/azure/aks/node-access). Then, test the connectivity on the cluster by following these steps:

1. After you connect to the node, run the `nc` and `dig` commands.

   ```bash
   nc -vz mcr.microsoft.com 443 
   dig mcr.microsoft.com 443
   ```

   > [!NOTE]  
   > If you can't access the node through SSH, you can test the outbound connectivity by running the [az vmss run-command invoke](/cli/azure/vmss/run-command#az-vmss-run-command-invoke) command against the Virtual Machine Scale Set instance.
   >
   > ```azurecli
   > # Get the VMSS instance IDs.
   > az vmss list-instances --resource-group <mc-resource-group-name> \
   >     --name <vmss-name> \
   >     --output table
   > 
   > # Use an instance ID to test outbound connectivity.
   > az vmss run-command invoke --resource-group <mc-resource-group-name> \
   >     --name <vmss-name> \
   >     --command-id RunShellScript \
   >     --instance-id <vmss-instance-id> \
   >     --output json \
   >     --scripts "nc -vz mcr.microsoft.com 443"
   > ```

1. If you try to create an AKS cluster by using an HTTP proxy, run the `nc`, `curl`, and `dig` commands after you connect to the node.

   ```bash
   # Test connectivity to the HTTP proxy server from the AKS node.
   nc -vz <http-s-proxy-address> <port>
   
   # Test traffic from the HTTP proxy server to HTTPS.
   curl --proxy http://<http-proxy-address>:<port>/ --head https://mcr.microsoft.com
   
   # Test traffic from the HTTPS proxy server to HTTPS.
   curl --proxy https://<https-proxy-address>:<port>/ --head https://mcr.microsoft.com
   
   # Test DNS functionality.
   dig mcr.microsoft.com 443
   ```

   > [!NOTE]  
   > If you can't access the node through SSH, you can test the outbound connectivity by running the `az vmss run-command invoke` command against the Virtual Machine Scale Set instance.
   >
   > ```azurecli
   > # Get the VMSS instance IDs.
   > az vmss list-instances --resource-group <mc-resource-group-name> \
   >     --name <vmss-name> \
   >     --output table
   > 
   > # Use an instance ID to test connectivity from the HTTP proxy server to HTTPS.
   > az vmss run-command invoke --resource-group <mc-resource-group-name> \
   >     --name <vmss-name> \
   >     --command-id RunShellScript \
   >     --instance-id <vmss-instance-id> \
   >     --output json \
   >     --scripts "curl --proxy http://<http-proxy-address>:<port>/ --head https://mcr.microsoft.com"
   > 
   > # Use an instance ID to test connectivity from the HTTPS proxy server to HTTPS.
   > az vmss run-command invoke --resource-group <mc-resource-group-name> \
   >     --name <vmss-name> \
   >     --command-id RunShellScript \
   >     --instance-id <vmss-instance-id> \
   >     --output json \
   >     --scripts "curl --proxy https://<https-proxy-address>:<port>/ --head https://mcr.microsoft.com"
   > 
   > # Use an instance ID to test DNS functionality.
   > az vmss run-command invoke --resource-group <mc-resource-group-name> \
   >     --name <vmss-name> \
   >     --command-id RunShellScript \
   >     --instance-id <vmss-instance-id> \
   >     --output json \
   >     --scripts "dig mcr.microsoft.com 443"
   > ```

## Solution

The following table lists specific reasons why traffic might be blocked and the corresponding solution for each reason.

| Issue | Solution |
| ----- | -------- |
| Traffic is blocked by firewall rules, a proxy server, or network security group (NSG). | This issue occurs when the AKS required ports or fully qualified domain names (FQDNs) are blocked by a firewall, proxy server, or NSG. Ensure these ports and FQDNs are allowed. To determine what's blocked, check the connectivity provided in the preceding [Cause](#cause) section. For more information about AKS required ports and FQDNs, see [Outbound network and FQDN rules for Azure Kubernetes Service (AKS) clusters](/azure/aks/outbound-rules-control-egress).|
| The AAAA (IPv6) record is blocked on the firewall. | On your firewall, verify that nothing exists that would block the endpoint from resolving in Azure DNS. |
| Private cluster can't resolve internal Azure resources. | In private clusters, you must add the Azure DNS IP address (`168.63.129.16`) as an upstream Domain Name System (DNS) server if you use custom DNS. Verify that the address is set on your DNS servers. For more information, see [Create a private AKS cluster](/azure/aks/private-clusters) and [What is IP address 168.63.129.16?](/azure/virtual-network/what-is-ip-address-168-63-129-16) |

## References

- [General troubleshooting of AKS cluster creation issues](../create-upgrade-delete/troubleshoot-aks-cluster-creation-issues.md)

[!INCLUDE [Third-party disclaimer](../../../includes/third-party-contact-disclaimer.md)]