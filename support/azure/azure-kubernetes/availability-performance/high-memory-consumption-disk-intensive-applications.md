---
title: Troubleshoot high memory consumption in disk-intensive applications for AKS
description: Learn how to troubleshoot high memory consumption in disk-intensive Kubernetes pods caused by Linux kernel caching. Follow the steps to reduce memory pressure.
ms.date: 12/28/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: claudiogodoy, v-weizhu, kaushika, kkolluru 
ms.service: azure-kubernetes-service
ms.custom: sap:Node/node pool availability and performance
ai-usage: ai-assisted
---
# Troubleshoot high memory consumption in disk-intensive applications for Azure Kubernetes Service

## Summary

This article helps you troubleshoot high memory consumption in disk-intensive applications on Kubernetes pods. Learn how to identify Linux kernel caching as the cause and apply a fix to reduce memory pressure.

Disk input and output operations are costly. Most operating systems implement caching strategies for reading and writing data to the filesystem. The [Linux kernel](https://www.kernel.org/doc) usually uses strategies like the [page cache](https://www.kernel.org/doc/gorman/html/understand/understand013.html) to improve overall performance. The primary goal of the page cache is to store data read from the filesystem in the cache, making it available in memory for future read operations.

This article also helps you determine whether memory growth is expected cache behavior, application memory pressure, or node-level pressure that causes OOM kills or pod evictions, and what action to take for each case.

## Prerequisites

A tool to connect to the Kubernetes cluster, like the `kubectl` tool. To install `kubectl` by using the [Azure CLI](/cli/azure/install-azure-cli), run the [az aks install-cli](/cli/azure/aks#az-aks-install-cli) command.

## Symptoms

When a disk-intensive application running on a pod performs frequent filesystem operations, high memory consumption might occur.

The following table outlines common symptoms of high memory consumption:

| Symptom | Description |
| --- | --- |
| The [working set](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#memory) metric is too high. | This issue occurs when there's a significant difference between the [working set](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#memory) metric reported by the [Kubernetes Metrics API](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#metrics-server) and the actual memory consumed by an application. |
| Out-of-memory (OOM) kill. | This issue indicates memory problems exist on your pod. |
| Increased memory usage after heavy disk activity. | After operations like backups, large file reads/writes, or data imports, memory consumption rises. |
| Memory usage grows indefinitely. | The pod's memory consumption increases over time without reducing, like a memory leak, even if the application itself isn't leaking memory.|
| Pod evicted | Pod status is Evicted due to memory (node pressure path). |
| Node MemoryPressure | Node condition shows `MemoryPressure=True`; scheduling can be affected. |

> [!NOTE]
> In AKS, `kubectl top` reports a memory working-set value; it doesn't separately identify application memory and file cache. The working set can include cached, file-backed memory, so high usage alone doesn't establish application memory growth. Compare it with the container's cgroup memory statistics described in the next section.

## Troubleshooting checklist

### Step 1: Identify the memory failure type

Run the following commands before inspecting pod memory statistics:

```console
kubectl describe pod <POD_NAME> -n <NAMESPACE>
kubectl get events -n <NAMESPACE> --sort-by=.lastTimestamp
kubectl describe node <NODE_NAME>
kubectl top node <NODE_NAME>
```
> [!NOTE]
> Namespace-scoped event queries might not show node-level events. For node-level signals, list events across all namespaces or inspect the node with `kubectl describe node <NODE_NAME>` and review its Events section.

Example observations from a test AKS cluster:

```text
Last State: Terminated | Reason: OOMKilled | Exit Code: 137 | Restart Count: 2
Event: OOMKilling - Memory cgroup out of memory; BackOff restarting failed container
Node: MemoryPressure=False (KubeletHasSufficientMemory); kubectl top node: 2200Mi (7%)
```
Interpret the results:

- **Last State: Terminated, Reason: OOMKilled:** The container was terminated by the OOM killer. If events show `Memory cgroup out of memory` and the configured container limit was reached, follow the Container OOMKilled path. Otherwise, also investigate node-level memory pressure.
- **Status: Evicted, with a message referencing memory:** Evictions can also result from disk or PID pressure. Confirm memory as the cause by using the eviction message, node conditions, and relevant events before following the Pod evicted / node MemoryPressure workaround.
- **Node MemoryPressure=True:** The node reports memory pressure. See Pod evicted / node MemoryPressure.
- **No OOMKilled, eviction, or `MemoryPressure=True`:** Cache growth might be expected. Confirm it by using the memory-statistics steps before concluding that no action is needed.
  
### Step 2: Inspect the pod working set

To inspect the working set of pods that the Kubernetes Metrics API reports, run the following [kubectl top pods](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/) command.

```console
$ kubectl top pods -A | grep -i "<DEPLOYMENT_NAME>"
NAME                            CPU(cores)   MEMORY(bytes)
my-deployment-fc94b7f98-m9z2l   1m           344Mi
```

For detailed steps about how to identify which pod is consuming excessive memory, see [Troubleshoot memory saturation in AKS clusters](identify-memory-saturation-aks.md)

### Step 3: Inspect the pod memory statistics

To inspect the memory statistics of the [cgroups](https://kubernetes.io/docs/concepts/architecture/cgroups/) on the pod that's consuming excessive memory, follow these steps:

> [!NOTE]
> [Cgroups](https://kubernetes.io/docs/concepts/architecture/cgroups/) help enforce resource management for pods and containers, including CPU and memory requests and limits for containerized workloads.

1. Connect to the pod.

    ```console
    $ kubectl exec <POD_NAME> -it -- bash
    ```

1. Go to the `cgroup` statistics directory and list the memory-related files.

    ```console
    $ ls /sys/fs/cgroup | grep -e memory.stat -e memory.current
    memory.current memory.stat
    ```

    - `memory.current`: Total memory currently used by the `cgroup` and its descendants.
    - `memory.stat`: This file breaks down the cgroup's memory footprint into different types of memory, type-specific details, and other information about the state and past events of the memory management system.

    All the values listed in those files are in bytes.

1. Get an overview of how memory consumption is distributed on the pod.

    ```console
    $ cat /sys/fs/cgroup/memory.current
    10645012480
    $ cat /sys/fs/cgroup/memory.stat
    anon 5197824
    inactive_anon 5152768
    active_anon 8192
    ...
    file 10256240640
    active_file 32768
    inactive_file 10256207872
    ...
    slab 354682456
    slab_reclaimable 354554400
    slab_unreclaimable 128056
    ...
    ```

    `cAdvisor` uses `memory.current` and `inactive_file` to compute the working set metric. You can replicate the calculation by using the following formula:

    `working_set = (memory.current - inactive_file) / 1048576 = (10645012480 - 10256207872) / 1048576 = 370 MB`

### Step 4: Determine kernel and application memory consumption

The following table describes some memory segments:

| Segment | Description |
|---|---|
| `anon` | The amount of memory used in anonymous mappings. Most languages use this segment to allocate memory. |
| `file` | The amount of memory used to cache filesystem data, including tmpfs and shared memory. |
| `slab`  | The amount of memory used to store data structures in the Linux kernel. |

Combined with [Step 3: Inspect the pod memory statistics](#step-3-inspect-the-pod-memory-statistics), `anon` represents 5,197,824 bytes, which isn't close to the total amount reported by the working set metric. The `slab` memory segment used by the Linux kernel represents 354,682,456 bytes, which is almost all the memory reported by the working set metric on the pod.

### Step 5: Drop the Linux kernel cache on a debugger pod

> [!NOTE]
> This step might cause availability and performance problems. Don't run it in a production environment.

1. Get the node running the pod.

    ```console
    $ kubectl get pod -A -o wide | grep "<POD_NAME>"
    NAME                            READY   STATUS    RESTARTS   AGE   IP            NODE                                NOMINATED NODE   READINESS GATES
    my-deployment-fc94b7f98-m9z2l   1/1     Running   0          37m   10.244.1.17   aks-agentpool-26052128-vmss000004   <none>           <none>
    ```

1. Create a debugger pod by using the [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/) command and start a `kubectl` session.

    ```console
    $ kubectl debug node/<NODE_NAME> -it --image=mcr.microsoft.com/cbl-mariner/busybox:2.0
    $ chroot /host
    ```

1. Drop the Linux kernel cache.

    ```console
    echo 1 > /proc/sys/vm/drop_caches
    ```

1. Check if the command in the previous step causes any effect by repeating [Step 1: Identify the memory failure type](#step-1-identify-the-memory-failure-type) and [Step 2: Inspect the pod working set](#step-2-inspect-the-pod-working-set).

    ```console
    $ kubectl top pods -A | grep -i "<DEPLOYMENT_NAME>"
    NAME                            CPU(cores)   MEMORY(bytes)
    my-deployment-fc94b7f98-m9z2l   1m           4Mi

    $ kubectl exec <POD_NAME> -it -- cat /sys/fs/cgroup/memory.stat
    anon 4632576
    file 1781760
    ...
    slab_reclaimable 219312
    slab_unreclaimable 173456
    slab 392768
    ```

If you see a significant decrease in both the working set and the `slab` memory segment, you're experiencing a problem with the Linux kernel using a large amount of memory on the pod.

## Workaround: Configure appropriate memory limits and requests

The only effective workaround for high memory consumption on Kubernetes pods is to set realistic resource [limits and requests](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits). 

The following example shows how to set memory requests and limits for a Kubernetes pod.

```yaml
resources:
    requests:
        memory: 30Mi
    limits:
        memory: 60Mi
```

By configuring appropriate memory limits and requests in Kubernetes or the specification, you can ensure that Kubernetes manages memory allocation more efficiently, reducing the impact of excessive kernel-level caching on pod memory usage.

> [!CAUTION]
> Misconfigured pod memory limits can lead to problems like OOMKilled errors.

### Choose an action for OOMKilled, evicted, or cached memory

- **Expected cache pattern, no pressure signals:** No corrective action is required; continue monitoring.
- **Container OOMKilled:** Review application memory demand and set limits based on observed peak usage. Use the existing YAML example.
- **Pod evicted / node MemoryPressure:** Align requests with real usage to reduce node overcommit. Consider a larger VM size or a dedicated node pool for disk-intensive workloads. See [Troubleshoot memory saturation in AKS clusters](identify-memory-saturation-aks.md).

## References

- [Learn more about Azure Kubernetes Service (AKS) best practices](/azure/aks/best-practices)
- [Monitor your Kubernetes cluster performance with Container insights](/azure/azure-monitor/containers/container-insights-analyze)
- [Troubleshoot memory saturation in AKS clusters](identify-memory-saturation-aks.md)

[!INCLUDE [Third-party information disclaimer](../../../includes/third-party-disclaimer.md)]

[!INCLUDE [Third-party contact information disclaimer](../../../includes/third-party-contact-disclaimer.md)]

 
