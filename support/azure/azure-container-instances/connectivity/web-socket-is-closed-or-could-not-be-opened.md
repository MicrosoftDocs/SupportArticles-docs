---
title: Troubleshoot Web socket is closed or couldnt be opened error in Azure Container Instances
description: Fix the "Web socket is closed or couldn't be opened" error in Azure Container Instances by allowing port 19390 to connect to containers in a virtual network.
ms.date: 12/18/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: albarqaw, v-weizhu, v-leedennis, kennethgp, kaushika, jiayil, pihe, tysonfreeman
ms.service: azure-container-instances
ms.custom: sap:Connectivity
ai-usage: ai-assisted
#Customer intent: As an Azure administrator, I want to learn how to resolve the "Web socket is closed or couldn't be opened" error so that I can successfully deploy an image onto a container instance.
---
# Troubleshoot "Web socket is closed or couldn't be opened" error in Azure Container Instances

## Summary

This article explains how to mitigate the "Web socket is closed or couldn't be opened" error in Azure Container Instances (ACI). When you connect to containers in a virtual network from the Azure portal, the browser uses a WebSocket connection over TCP port 19390. If this connection is blocked, the portal displays a WebSocket error.

## Symptoms

When you try to connect to your container from the [Azure portal](https://portal.azure.com), you receive the following error message.

> The following web socket error occurred: error: Web socket is closed or couldn't be opened. Please validate your network connection and retry the attempt.

## Cause

Your firewall or corporate proxy blocks the browser's outbound WebSocket connection to TCP port 19390. This connection is required to connect to ACI from the Azure portal when container groups are deployed in virtual networks.

## Solution

To resolve this error, allow outbound WebSocket connections from your browser or corporate proxy to the ACI service endpoint on TCP port 19390. The destination fully qualified domain name (FQDN) and IP address of the ACI WebSocket endpoint might change.

In some scenarios where the corporate proxy blocks port 19390, allow this port for the corporate proxy, and then verify the traffic by using the **Network** tab in the browser developer tools.

For more information about reserved ports, see [Does the ACI service reserve ports for service functionality?](/azure/container-instances/container-instances-faq#does-the-aci-service-reserve-ports-for-service-functionality-).

### Plan access for networks that require a destination allow list

If your organization requires an FQDN or IP address allow list before enabling access, confirm the supported destination scope with Azure Support before requesting a firewall change.

Because the destination FQDN and IP address might change, don't use an address captured from one connection attempt as a fixed allow list entry for future connections.

### Optional: Check basic outbound TCP connectivity

You can test outbound TCP access to port 19390 without starting ACI by using an authorized remote test host. The test host must have a service listening on port 19390. If it doesn't, set up a listener on that test host first.

From the computer and network you plan to use for the Azure portal, run:

```powershell
Test-NetConnection -ComputerName "<test-host>" -Port 19390
```

Replace `<test-host>` with the remote test host's hostname or IP address. Its firewall must allow the connection from your client.

A successful test confirms TCP access to that test host only. Firewall rules can differ by destination, so this doesn't confirm access to the ACI endpoint. It also doesn't test WebSocket connections or the browser's proxy settings. Using `127.0.0.1` tests only the local computer, not outbound network access.

### Verify the ACI connection

Use an existing running container instance for this procedure. You don't need to create a new container group.

When testing the actual ACI WebSocket endpoint, use the listener provided by the ACI service. You don't need to create a listener in your container.

1. On the computer where the error occurs, open the browser developer tools and select the **Network** tab. Retry the Azure portal connection and locate the failed WebSocket request. Record the destination hostname or IP address and port from the current request, not the full URL, which might contain sensitive information. For a `wss://` URL with no explicit port, use port 443.
1. To test direct TCP connectivity from the same computer on Windows, run the following PowerShell command. Replace `<websocket-endpoint-host>` and `<websocket-endpoint-port>` with the host and port from the request:

   ```powershell
   Test-NetConnection -ComputerName "<websocket-endpoint-host>" -Port "<websocket-endpoint-port>"
   ```

1. If `TcpTestSucceeded` is `True`, a TCP connection to that endpoint succeeded. This result doesn't verify the WebSocket handshake or the container connection. If the test fails, investigate DNS resolution, routing, firewall rules, and whether the endpoint is still available.
1. Retry the connection in the Azure portal after changes to your firewall or proxy settings to verify the browser's actual WebSocket connection. `Test-NetConnection` tests a direct TCP connection, not the browser's corporate proxy path, so use the browser network trace and proxy logs to investigate proxy-related failures.

> [!NOTE]
> An endpoint from an earlier session might no longer be available. A failed TCP test alone doesn't tell you whether the network blocked the connection or the endpoint stopped listening.

## References

- [Capture a browser trace for troubleshooting](/azure/azure-portal/capture-browser-trace): Collect browser network traces and console output when investigating the portal connection error. Review the article's guidance on sensitive information before sharing traces.
- [Get container instance logs and events](/azure/container-instances/container-instances-get-logs): Review container logs and diagnostic events to investigate startup or runtime issues.
- [Execute commands in running container instances](/azure/container-instances/container-instances-exec): Review Azure CLI command execution and its restrictions when collecting more diagnostic evidence.
- [Troubleshoot common issues in Azure Container Instances](/azure/container-instances/container-instances-troubleshooting): Find more guidance for container deployment and runtime issues.
