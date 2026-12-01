---
title: Troubleshoot Istio service mesh add-on ingress gateway in AKS
description: Troubleshoot Istio service mesh add-on ingress gateway issues in Azure Kubernetes Service (AKS) and restore traffic flow—follow the checklist now.
ms.date: 11/30/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.reviewer: fuyuanbie, shasb, kochhars, ddama, v-leedennis, nshankar, dandshi
ms.service: azure-kubernetes-service
ms.custom: sap:Extensions, Policies and Add-Ons
#Customer intent: As an Azure Kubernetes user, I want to troubleshoot the ingress gateway of the Istio add-on so that I can use the Istio service mesh successfully.
ai-usage: ai-assisted
---
# Troubleshoot the Istio service mesh add-on ingress gateway in Azure Kubernetes Service

## Summary

Use this article to troubleshoot the [Istio service mesh add-on ingress gateway](/azure/aks/istio-deploy-ingress) in Azure Kubernetes Service (AKS) and restore traffic flow. The gateway is an [Envoy](https://www.envoyproxy.io)-based reverse proxy that routes incoming traffic to workloads in the mesh. It can use a public IP address (external gateway) or a private IP address (internal gateway).

The examples use Istio Gateway and VirtualService resources. For deployments that use Kubernetes Gateway API resources such as Gateway and HTTPRoute, use the [AKS Istio Gateway API guidance](/azure/aks/istio-gateway-api).

During a [canary upgrade](./istio-add-on-minor-revision-upgrade.md), gateway pods for both revisions can share the same LoadBalancer service. If only some requests fail, identify the gateway pod and revision that handled them. Compare that proxy's configuration and the application sidecar's configuration in Step 4. See [ingress gateways during upgrades](/azure/aks/istio-upgrade#minor-revision-upgrades-with-ingress-and-egress-gateways) and [revision-specific mesh configuration](/azure/aks/istio-meshconfig#mesh-configuration-and-upgrades).

## Troubleshooting checklist

Check gateway health first. Then compare the application's normal client request with a request through the same gateway from a diagnostic pod.

You need `kubectl` access to the cluster and a diagnostic image that contains `curl`. The examples use an MCR image with curl and Domain Name System (DNS) tools installed. Use a namespace and request source appropriate for the affected application's access policies. Helm is needed only for the release inventory.

### Step 1: Check gateway readiness and service endpoints

Run the following commands.

```bash
kubectl get pods -n aks-istio-ingress -o wide
kubectl get service aks-istio-ingressgateway-external -n aks-istio-ingress
kubectl get endpointslice -n aks-istio-ingress -l kubernetes.io/service-name=aks-istio-ingressgateway-external -o yaml
```

For an internal gateway, use `aks-istio-ingressgateway-internal`.

The following is an example of a healthy gateway.

```output
NAME                                                  READY  STATUS
aks-istio-ingressgateway-external-asm-1-30-example-1  1/1    Running
aks-istio-ingressgateway-external-asm-1-30-example-2  1/1    Running
```

If the gateway is crashing or unready, use [General Istio service mesh add-on troubleshooting](./istio-add-on-general-troubleshooting.md) to diagnose it.

The following is an example of the expected service output.

```output
NAME                               TYPE          CLUSTER-IP  EXTERNAL-IP   PORT(S)                                     AGE
aks-istio-ingressgateway-external  LoadBalancer  10.0.0.10   203.0.113.10  15021:32017/TCP,80:32029/TCP,443:31856/TCP  12d
```

The EndpointSlice should include ready gateway addresses like the following example.

```output
endpoints:
  - addresses:
    - 10.244.0.26
    conditions:
      ready: true
      serving: true
      terminating: false
```

If the service selector doesn't match the gateway pod labels, the pods can be ready while the service has no endpoints. The EndpointSlice output might contain something like the following example.

```output
endpoints: null
```

If there are no ready endpoints, compare the service's selector with the gateway pod labels and check pod readiness. Correct the mismatch or readiness problem, then rerun the EndpointSlice check. Don't start with external firewall rules while the gateway service has no ready endpoints.

For installation troubleshooting, collect the release inventory using the following command.

```bash
helm ls --all-namespaces
```

This command lists all release statuses in Helm 4. With Helm 3, use `helm ls --all --all-namespaces`. Helm 4 doesn't accept `--all`.

A working ingress release should have status `deployed` like the following example.

```output
NAME                                       NAMESPACE          REVISION  STATUS
asm-igx-aks-istio-ingressgateway-external  aks-istio-ingress  22        deployed
```

Check the release's namespace, revision, and status. If the expected gateway release is missing or isn't `deployed`, check add-on installation and the corresponding deployment and service.

### Step 2: Compare access through the gateway from inside and outside the cluster

#### Prepare the diagnostic pod

Before comparing requests, create a temporary diagnostic pod in a namespace appropriate for the application's access policies with the following commands.

```bash
kubectl run ingress-diagnostic -n <diagnostic-namespace> --image=mcr.microsoft.com/aks/fundamental/base-ubuntu:v0.0.11 --restart=Never --command -- sleep infinity
kubectl wait --for=condition=Ready pod/ingress-diagnostic -n <diagnostic-namespace> --timeout=180s
```

The following is and example of successful creation and readiness.

```output
pod/ingress-diagnostic created
pod/ingress-diagnostic condition met
```

If creation or readiness fails, check the pod's events for an admission rejection, image-pull failure, or scheduling problem before running curl.

The pod must reach the gateway ClusterIP directly. Be sure to check its [proxy settings](/azure/aks/http-proxy#limitations-and-considerations) and whether sidecar injection, identity, or NetworkPolicy affects its access.

#### Compare the requests

Compare these two requests to narrow down the affected path, using the same hostname (Host or Server Name Indication (SNI)), path, and request details. Use the gateway's application listener port for `<gateway-port>` and a `<path>` without a leading slash.

From the affected client, use the application's normal URL and required proxy and authentication settings using the following command.

```bash
curl -k -v -m 5 "<application-url>"
```

From the diagnostic pod, request the **same gateway's ClusterIP** from Step 1.

```bash
kubectl exec ingress-diagnostic -n <diagnostic-namespace> -- curl -k -v -m 5 --resolve "<hostname>:<gateway-port>:<gateway-cluster-ip>" "https://<hostname>:<gateway-port>/<path>"
```

A successful response might look like the following example.

```output
< HTTP/1.1 200 OK
<title>Example application</title>
```

Compare the status and body with your application's expected response. Success isn't limited to HTTP 200.

For HTTP, use `http://` and omit `-k`.

If ordinary curl reports error but `-k` succeeds, follow [Step 5](#step-5-troubleshoot-the-secure-ingress-gateway) to check the TLS part.

The folliowing table helps determine the next steps based on the comparison results.

| Result | Continue with |
| --- | --- |
| ClusterIP request returns the expected application response; normal client request fails. | Prioritize the external entry path: [Step 3](#step-3-investigate-the-external-entry-path-external-network). |
| Both requests fail to return the expected application response. | Start with the shared in-cluster path and mesh checks: [Step 4](#step-4-investigate-the-in-cluster-path-and-mesh-configuration-internal-network-and-mesh). An external fault can also exist. |

### Step 3: Investigate the external entry path (external network)

If the Step 2 comparison points to the external entry path, check the client's destination, network security group (NSG) or source restrictions, load balancer health probes, and return route. Use [Troubleshoot connection issues with an application hosted in an AKS cluster](../connectivity/connection-issues-application-hosted-aks-cluster.md) for the networking checks.

If the user defined routing (UDR) or a firewall controls the return path, check that response traffic returns through the expected device.

### Step 4: Investigate the in-cluster path and mesh configuration (internal network and mesh)

If the Step 2 comparison points to the in-cluster network or mesh configuration, follow these checks:

- Check the application's Gateway and VirtualService resources.

```bash
kubectl get gateway.networking.istio.io <gateway-name> -n <application-namespace> -o yaml
kubectl get virtualservice.networking.istio.io <virtualservice-name> -n <application-namespace> -o yaml
```

- Check these fields using these steps:

1. The gateway selector targets the intended gateway: `istio: aks-istio-ingressgateway-external` or `istio: aks-istio-ingressgateway-internal`.
1. The VirtualService's `spec.gateways` references that Istio Gateway.
1. The listener's protocol and port match the request. The route's destination service and port match the application.
1. Both resources' `hosts` allow the request hostname. Correct the hostname or configuration rather than broadening `hosts` to `"*"`. See the [AKS ingress configuration example](/azure/aks/istio-deploy-ingress) and [explicit host configuration](https://istio.io/latest/docs/ops/best-practices/security/#avoid-overly-broad-hosts-configurations).

If the VirtualService isn't bound to the intended Gateway, or its `hosts` don't match the request hostname, the gateway might return something like the following.

```output
< HTTP/1.1 404 Not Found
```

Read the affected gateway pod's logs for the failed request's response flags and details using the following command.

```bash
kubectl logs -n aks-istio-ingress <gateway-pod>
```

For a request with no matching route, the access log might include something like the following.

```output
[2026-11-24T02:04:42.612Z] "GET / HTTP/1.1" 404 NR route_not_found
```

For `NR route_not_found`, check the gateway or VirtualService binding and `hosts`, correct the mismatch, and repeat the same request to get the expected response.

If the route points to a port that the application service doesn't expose, the response and access log might include something like the following.

```output
< HTTP/1.1 503 Service Unavailable
[2026-11-24T02:05:43.020Z] "GET / HTTP/1.1" 503 NC cluster_not_found
```

Compare the route's destination host and port with the application service first. Use the actual [Envoy response flags](https://istio.io/latest/docs/ops/common-problems/network-issues/#requests-are-rejected-by-envoy) to distinguish a missing upstream cluster from an upstream connection failure. For connection failures, check the application endpoints and network reachability. If upstream mutual TLS (mTLS) is involved, also check DestinationRule and PeerAuthentication. For denied requests, check AuthorizationPolicy.

Use [General Istio service mesh add-on troubleshooting](./istio-add-on-general-troubleshooting.md) for access logging, traffic and security checks, and `istioctl` proxy status and configuration analysis. Enable access logging if needed.

For HTTPS handshake or certificate failures, go to [Step 5](#step-5-troubleshoot-the-secure-ingress-gateway). Client-to-gateway TLS and gateway-to-application mTLS are separate checks.

For the diagnostic pod, gateway, and application network paths, use [Troubleshoot connections between pods and services in the same cluster](../connectivity/troubleshoot-connection-pods-services-same-cluster.md), including its NetworkPolicy checks.

### Step 5: Troubleshoot the secure ingress gateway

For HTTPS, use [Secure ingress gateway for the Istio service mesh add-on](/azure/aks/istio-secure-gateway) for configuration and Transport Layer Security (TLS)-mode requirements.

1. Check the gateway's address and HTTPS service port using the following command.

   ```bash
   kubectl -n aks-istio-ingress get service aks-istio-ingressgateway-external
   ```

   For an internal gateway, use `aks-istio-ingressgateway-internal`. Confirm that the HTTPS port listed under `PORT(S)` matches the Istio Gateway listener's `servers[].port.number` and the port used in the ClusterIP request.

1. Check the affected gateway pod's logs using the command in Step 4. Select the pod for the affected revision.

1. List the secrets in the gateway namespace using the following command.

   ```bash
   kubectl -n aks-istio-ingress get secrets
   ```

1. Compare the Gateway's `tls.credentialName` with the required secret name in `aks-istio-ingress`.

   If `tls.credentialName` refers to a secret that doesn't exist, the TLS handshake might fail with an error similar to the following example.

   ```output
   curl: (35) Recv failure: Connection was reset
   ```

   Check the credential name and namespace, restore the correct reference or required secret, and repeat the request.

1. Use the configured hostname in the HTTPS URL. An HTTP `Host` header alone doesn't set TLS SNI.

   If the client doesn't trust the certificate's issuing certificate authority (CA), curl might report something like the following error.

   ```output
   curl: (60) schannel: SEC_E_UNTRUSTED_ROOT (0x80090325) - The certificate chain was issued by an authority that is not trusted.
   ```

   Repeat the request without `-k` to check the certificate's hostname, chain, expiry, and client CA trust. A certificate trusted by the client's CA store needs no extra CA file. For a private CA, add `--cacert "<local-ca-file>"` with the correct CA certificate rather than skipping verification.

If you use Azure Key Vault Secrets Provider, check the managed identity's Key Vault access and the pod that mounts the SecretProviderClass and synchronizes the secret.

For failures after certificate renewal or on only some gateway pods, compare the certificate presented to the client with the expected certificate and that proxy's active secret configuration. Use the `istioctl` diagnostics in the general Istio troubleshooting article. With Key Vault CSI, also check [autorotation and Kubernetes Secret synchronization](/azure/aks/csi-secrets-store-configuration-options#autorotation-and-secret-sync-overview).

### Step 6: Check capacity and supported service customizations

#### Resource utilization

For load-related or resource pressure issues, review the Istiod and gateway [horizontal pod autoscaling configuration](/azure/aks/istio-scale).

#### Ingress gateway service settings

Review the supported [ingress gateway service customizations](/azure/aks/istio-deploy-ingress#ingress-gateway-customizations), including annotations and `.spec.externalTrafficPolicy`.

> [!NOTE]
> Changing `.spec.externalTrafficPolicy` to `Local` can cause imbalanced traffic spreading. Review [Preserving the client source IP](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/#preserving-the-client-source-ip) before changing this setting.

## Clean up the diagnostic pod

Delete the diagnostic pod after completing the checks using the following command.

```bash
kubectl delete pod ingress-diagnostic -n <diagnostic-namespace> --ignore-not-found
```

## References

- [Istio add-on ingress enablement and configuration](/azure/aks/istio-deploy-ingress)
- [Ingress control](https://istio.io/latest/docs/tasks/traffic-management/ingress/ingress-control/)
- [Traffic management concepts for gateways](https://istio.io/latest/docs/concepts/traffic-management/#gateways)
- [Istio gateway configuration](https://istio.io/latest/docs/reference/config/networking/gateway/)
- [Istio virtual service configuration](https://istio.io/latest/docs/reference/config/networking/virtual-service/)
- [Traffic management: Ingress gateway tasks (TLS termination, secure gateways, and so on)](https://istio.io/latest/docs/tasks/traffic-management/ingress/)
- [Istio security best-practices for gateways](https://istio.io/latest/docs/ops/best-practices/security/#gateways)
- [Traffic management and gateway pitfalls](https://istio.io/latest/docs/ops/common-problems/network-issues/#route-rules-have-no-effect-on-ingress-gateway-requests)
- [Istio and Kubernetes ingress](https://istio.io/latest/docs/tasks/traffic-management/ingress/kubernetes-ingress/)
- [Kubernetes Gateway API and Istio Ingress](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/)

[!INCLUDE [Third-party information disclaimer](../../../includes/third-party-disclaimer.md)]

[!INCLUDE [Third-party contact disclaimer](../../../includes/third-party-contact-disclaimer.md)]
