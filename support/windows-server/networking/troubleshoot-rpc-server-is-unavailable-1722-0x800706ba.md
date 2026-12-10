---
title: 'Troubleshoot "RPC server is unavailable" (code 0x6BA, 0x800706BA, or Win32 1722)'
description: Describes different scenarios in which the "RPC server is unavailable" error occurs, and provides steps to identify potential causes and to fix the issue in these scenarios.
ms.date: 12/10/2026
manager: dcscontentpm
audience: itpro
ms.topic: troubleshooting
ms.reviewer: kaushika, v-appelgatet, anupamk
ms.custom:
- sap:network connectivity and file sharing\TCP-IP Connectivity (TCP Protocol, NLA, WinHTTP)
- pcy:WinComm Networking
appliesto:
  - <a href=https://learn.microsoft.com/windows/release-health/windows-server-release-info target=_blank>Supported versions of Windows Server</a>
  - <a href=https://learn.microsoft.com/windows/release-health/supported-versions-windows-client target=_blank>Supported versions of Windows Client</a>
---

# Troubleshoot "RPC server is unavailable" (code 0x6BA, 0x800706BA, or Win32 1722)

## Summary

The "RPC server is unavailable" (status code `0x6BA`, `0x800706BA`, or Win32 `1722`) message indicates that one service can't contact another service by using the remote procedure call (RPC) protocol. This communication failure can disrupt Windows Server operations such as Active Directory sign-in, domain join, replication, certificate enrollment, and remote administration.

RPC uses a multistep process to establish inter-service communication. The key to resolving this issue is determining the point in this process that failed, and what caused that failure. This article describes troubleshooting scenarios that are based on the context of the RPC error: basic troubleshooting that covers most cases, specialized troubleshooting for workload-specific errors, and specialized mitigation for a specific domain controller (DC) issue.

> [!NOTE]  
> This article includes content that was originally published in KB 555839.

## Understanding the "RPC Server is unavailable" message

> [!IMPORTANT]  
> Win32 error code `1722` (`0x6BA` or `0x800706BA`) is a network and interprocess RPC failure ("The RPC server is unavailable"). Don't confuse it with Windows Installer (MSI) error code `1722` (`There is a problem with this Windows Installer package. A program run as part of the setup didn't finish as expected`). This installer message indicates that an installer custom action exited and generated a nonzero return code.

Windows relies on Remote Procedure Call (RPC) communication for a number of operations. In particular, DCs use RPC to communicate. An RPC issue can affect the following functions, among others:

- Active Directory sign-in
- Active Directory domain join
- Promoting a DC and adding it to an existing forest
- Active Directory replication
- Distributed File System (DFS) namespace access and administration
- Active Directory Certificate Services (AD CS) operations

To help you troubleshoot the issue, the RPC message provides the following information:

- The name or IP address of the source (RPC client) computer. This computer sent the request.
- The name or IP address of the target (RPC server) computer. This computer failed to respond.
- One or more error or status codes, such as 1722, `0x6BA`, or `0x800706BA`.

For more information about how RPC communication works, see [RPC protocol basics](../../windows-client/networking/rpc-errors-troubleshooting.md#rpc-protocol-basics) in Remote Procedure Call (RPC) error troubleshooting guidance.

## Introduction to the common troubleshooting scenarios

The "RPC Server is unavailable" message can have many causes. [How the connection works](../../windows-client/networking/rpc-errors-troubleshooting.md#how-the-connection-works) describes the basic RPC process in four steps:

1. The RPC client (source computer) establishes a connection to the RPC server (target computer, which runs a service that the source computer wants to connect to).
1. The source computer contacts the RPC endpoint mapper (EPM) on TCP port 135 of the target computer, and then requests a dynamic port for the service.
1. The EPM identifies the dynamic port (also called a high port) for the client to use to the requested service, and then sends that information to the source computer.
1. The source computer disconnects from the target computer, then uses the dynamic port to connect to the requested service.

A problem in any of these steps can cause the "RPC Server is unavailable" message. Most operations involve more than one RPC connection. For example, suppose an Active Directory user signs in to a client computer and then accesses a workload on a server computer. This relatively simple interaction involves RPC connections between the client computer and the server computer, and between both computers and a DC.

This article provides three paths, or scenarios, for troubleshooting RPC issues:

- **Scenario 1: Basic RPC troubleshooting**. This scenario is the broadest. Use these procedures to troubleshoot most cases in which this issue occurs. These cases include the following operations:
  - Active Directory authentication (for users, computers, services, and so forth)
  - Active Directory domain join
  - Promoting a DC and adding it to an existing forest

- **Scenario 2: Advanced RPC troubleshooting for workload-specific issues**. This scenario includes operations such as Active Directory replication or certificate enrollment. Such operations typically involve complex intercommunication (such as interactions between multiple local and remote services), specialized permissions, and other complicating factors. Use specific messages, events, and symptoms to identify the best troubleshooting approach.

- **Scenario 3: Recent domain controller (DC) removal.** This scenario is limited to cases where the issue starts appearing after a change to the Active Directory Domain Services (AD DS) topology. In particular, a DC failed, was demoted, or was forcibly removed from the domain.

The following troubleshooting guidelines apply to all scenarios:

- Proving that TCP port 135 is open doesn't prove that RPC works, because the subsequent dynamic port connection or DCOM activation can still fail.
- Excluding a host from a firewall block rule isn't equivalent to creating an explicit allow rule for that host.
- A successful TCP socket test (`Test-NetConnection`) doesn't prove that the authenticated RPC or DCOM activation operations succeed.
- Testing an arbitrary high port, such as 49152, doesn't prove that the specific dynamic port that's negotiated for a specific call is open.
- Network Address Translation (NAT) between Active Directory domain controllers isn't supported.

## Identify your scenario

| Symptom or context of the error | Example message (if applicable) or code | Scenario |
| - | - | - |
| The RPC error lists the target computer as a DC that was recently demoted or forcibly removed. | N/A | [Scenario 3: Recent DC removal](#scenario-3-recent-dc-removal) |
| Can't sign in (users, computers, services, and so forth) | `The system can't log you on due to the following error: The RPC server is unavailable.` | [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting) |
| Can't join a workgroup computer to a domain | `Changing the Primary Domain DNS name of this computer to ' ' failed. The name will remain '<DomainName>'. The error was: The RPC service is unavailable.` | [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting) |
| You see replication error 1722 during normal operations or while using an administrative tool such as RepAdmin | `Last attempt @ <date> <time> failed, result 1722 (0x6BA):`<br/>`The RPC server is unavailable.` | [Scenario 2.1 Active Directory replication](#scenario-21-active-directory-replication) |
| You see errors during certificate enrollment or during AD CS operations | `An error occurred whilst enrolling for a certificate. The certificate request could not be submitted to the certification authority.`<br/>`Url: <certificate server FQDN>\MyPKI`<br/>`Error: The RPC server is unavailable. 0x800706ba (WIN32: 1722 RPC_S_SERVER_UNAVAILABLE)` | [Scenario 2.2: Certificate enrollment or ADCS operations](#scenario-22-certificate-enrollment-or-adcs-operations) |
| You can't access, modify, or create a DFS namespace on a DFS namespace server, domain member server, or Windows client | `The namespace cannot be queried. The RPC server is unavailable.` | [Scenario 2.3: DFS namespace access and administration](#scenario-23-dfs-namespace-access-and-administration) |
| While you administer a failover cluster or remote storage, you see error 1722 or code `0x800706BA`, or `Get-HealthFault` returns code `1722` | 1722, `0x800706BA` | [Scenario 2.4: Failover clustering and remote storage management](#scenario-24-failover-clustering-and-remote-storage-management) |
| You see error code `0x800706BA` during remote Windows Management Instrumentation (WMI) operations. | `0x800706BA` | [Scenario 2.5: Remote Windows Management Instrumentation (WMI) connectivity](#scenario-25-remote-windows-management-instrumentation-wmi-connectivity) |
| You see error code `0x800706BA` during Windows Update or in-place upgrade operations. | `0x800706BA` | [Scenario 2.6: Windows Update and in-place operating system upgrades](#scenario-26-windows-update-and-in-place-operating-system-upgrades) |
| Multiple RPC services fail simultaneously. If you restart the target computer, the issue appears to be resolved, but reappears later. | `0x800706BA`, plus `1722` or `1753`<br/>TCPIP Event IDs `4227` and `4231` | Scenario 1: Basic RPC troubleshooting, [Step 6.3: Check for ephemeral TCP port exhaustion](#step-63-check-for-ephemeral-tcp-port-exhaustion) |
| Any other circumstances | 1722 or `0x800706BA` | [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting) |

## Scenario 1: Basic RPC troubleshooting

The steps in this section address the basic issues that can affect any RPC operation.

### Troubleshooting overview

If the RPC issue occurred while you tried to join a workgroup computer to a domain, start at **Step 1**. Otherwise, start at **Step 2**.

| Step | Comments | Results and next steps |
| - | - | - |
| **Step 1**: Check the NetSetup.log file on the source computer for DC connection data. | To join a domain, the source computer must connect to a domain controller (DC) and connect to AD DS. This step leads to additional troubleshooting steps. | <ul><li>If the source computer didn't connect to a DC, go to **Step 5**.</li><li>If the source computer connected to a DC, but didn't bind to the directory service, go to **Step 5.3**.</li><li>If the source computer successfully connected to a DC and to the directory service, continue to **Step 2**.</li></ul> |
| **Step 2**: Check the RPC and domain controller services. | Stopped or misconfigured services can cause the "not available" issue. | <ul><li>If the services are running and don't need changes, go to **Step 3**.</li><li>If one or more services required starting or reconfiguring, continue to ***Checkpoint A***.</li></ul> |
| ***Checkpoint A*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 3**. |
| **Step 3**: Check the protocol registry entries. | If the registry entries don't exist or aren't correctly configured, the RPC protocol isn't available. | <ul><li>If the registry entries don't need changes, go to **Step 4**.</li><li>If you repaired the registry entries, continue to ***Checkpoint B***.</li></ul> |
| ***Checkpoint B*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 4**. |
| **Step 4**: Check clock synchronization | Kerberos authentication (for users or computers) requires that the clocks on domain member computers be synchronized with the clock of the authenticating DC to within 5 minutes. | <ul><li>If the clocks don't need changes, go to **Step 5**.</li><li>If you resynchronized the clocks, continue to ***Checkpoint C***.</li></ul> |
| ***Checkpoint C*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 5**. |
| **Step 5**: Check the basic RPC functionality. | | |
| - **Step 5.1**: On the source computer, run PortQry against the target computer. | PortQry provides the following information:<ul><li>Whether PortQry resolved the FQDN of the target computer to its IP address.</li><li>Whether the source computer contacted the RPC service on the target computer.</li><li>Whether the target computer returned a list of allocated dynamic ports.</li></ul> | <ul><li>If the output appears to be correct, go to **Step 6**.</li><li>If PortQry can't resolve the target computer's FQDN continue to **Step 5.2**.</li><li>If the port status is `NOT LISTENING` or `FILTERED`, and there's no port list, go to **Step 5.3**.</li></ul> |
| - **Step 5.2**: Check the DNS host configuration. | The DNS service must be able to identify the target computer before the RPC interactions can start. | <ul><li>If the DNS records appear to be correct without changes, go to [DNS Troubleshooting Guidance](troubleshoot-dns-guidance.md) to look for deeper DNS issues.</li><li>If you changed the DNS configuration, but PortQry still indicates that there's an issue, review the PortQry output and take one of the following actions:<ul><li>If PortQry still can't resolve the target FQDN, go to [DNS Troubleshooting Guidance](troubleshoot-dns-guidance.md).</li><li>If PortQry resolves the target FQDN, but TCP port 135 is `NOT LISTENING` or `FILTERED`, continue to **Step 5.3**.</li></ul><li>If you changed the DNS configuration, and the PortQry output is correct, continue to ***Checkpoint D***.</li></ul> |
|   ***Checkpoint D*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 5.3**. |
| - **Step 5.3**: Check the firewall configuration for the ports that the endpoint mapper uses | Any firewalls or similar devices between the source computer and the target computer must allow traffic on port 135, the RPC dynamic port range, and the ports that are used by the services that RPC relies on. | <ul><li>If the ports appear to be correctly configured and are reachable without changes, go to **Step 6**.</li><li>If the ports appear to be correctly configured, but are unreachable, continue to **Step 5.4**.</li><li>If you unblocked one or more ports, but the ports are still unreachable, go to **Step 5.4**.</li><li>If you unblocked one or more ports, and the ports are reachable, continue to ***Checkpoint E***.</li></ul> |
| ***Checkpoint E*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 5.4**. |
| - **Step 5.4**: Check the allocated dynamic port range. | Legacy configurations or registry settings might restrict the range of ports available for RPC connections. | <ul><li>If you didn't change any port range or port restriction settings, go to **Step 6**.</li><li>If you changed port range or port restriction settings, continue to ***Checkpoint F***</li></ul>. |
|   ***Checkpoint F*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 6**. |
| **Step 6**: Check the dynamic port allocation and connections. | | |
| - **Step 6.1**: Check that the target computer allocated a dynamic port. | If PortQry didn't return a list of ports, the trace data might provide more detail about the issue. | <ul><li>If the target computer successfully allocated a dynamic port for the requested service, go to **Step 6.4**.</li><li>If the target computer didn't respond to the request for port information, go to **Step 7**.</li><li>If the target computer did respond, but couldn't allocate a port, go to **Step 6.3**.</li><li>If the target computer denied access to a DCOM process, continue to **Step 6.2**.</li></ul> |
| - **Step 6.2**: Check DCOM authentication levels and restriction policies | DCOM settings at the computer level or Group Policy level might prevent RPC connections for DCOM processes. | <ul><li>If you didn't find an underlying DCOM issue, continue to **Step 6.3**.</li><li>If you found and resolved an underlying DCOM issue, continue to ***Checkpoint G***.</li></ul> |
|   ***Checkpoint G*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 6.3**. |
| - **Step 6.3**: Check for ephemeral TCP port exhaustion. | If a process leaks TCP sockets, the process might consume all of the available dynamic ports. This condition can cause RPC to function correctly after the computer restarts, but fail sometime later. | <ul><li>If you don't see any evidence of port exhaustion, go to **Step 6.4**.</li><li>If you stopped or fixed a leaking process, continue to ***Checkpoint H***.</li><li>If you suspect port exhaustion, but you can't fix it, consider contacting Microsoft Support for assistance.</li></ul> |
|   ***Checkpoint H*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, continue to **Step 6.4**. |
| - **Step 6.4**: Check that the source computer connected to the target dynamic port. | After the source computer connects to the dynamic port, it can start interacting with the requested service. | <ul><li>If the source computer can't connect, go to **Step 7**.</li><li>If the source computer connected to the specified port, continue to ***Checkpoint I***.</li></ul> |
| ***Checkpoint I*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, consider contacting Microsoft Support for assistance. |
| **Step 7**: Check for TCP SYN retransmits. | | |
| - **Step 7.1**: Does the trace data contain TCP SYN retransmits? | TCP SYN retransmits indicate interference in network communications. | <ul><li>If there are no TCP SYN retransmits, consider contacting Microsoft Support for assistance.</li><li>If the source computer sends a SYN packet, but the target computer doesn't receive it, continue to **Step 7.2**. Concentrate on the network path from the source computer to the target computer.</li><li>If the target computer receives the SYN packet but doesn't respond, go to **Step 5.3**.</li><li>If the target computer responds by sending a SYN-ACK packet, but the source computer doesn't receive it, continue to **Step 7.2**. Concentrate on the network path from the target computer to the source computer.</li><li>If the source computer receives the SYN-ACK packet, and sends its own ACK packet (the handshake exchange succeeds), do one of the following:<ul><li>If your workload doesn't use DCOM, look for anomalies in the RPC binding and call traffic that follows the handshake. Consider contacting Microsoft Support for assistance.</li><li>If your workload is using DCOM, go to **Step 6.2**.</li></ul></li></ul> |
| - **Step 7.2**: Look for a network device that's dropping packets. | You might need assistance from a network administrator to identify and fix such a device. | <ul><li>If you couldn't identify or fix such a device, consider contacting Microsoft Support for assistance.</li><li>If you identified and fixed such a device, go to ***Checkpoint J***.</li></ul> |
| ***Checkpoint J*** | Retry the operation that generated "RPC server is unavailable." | If the error persists, consider contacting Microsoft Support for assistance. |

### Step 1: Check the DC connection status

If the RPC issue occurred while you tried to join a workgroup computer to a domain, start by using this section. Otherwise, start at [Step 2: Check the services that support RPC and DC operations](#step-2-check-the-services-that-support-rpc-and-dc-operations). The computer that you're joining to the domain acts as the RPC source computer. To join a domain, the source computer must locate a DC, connect to it, and then use LDAP to bind to Active Directory.

The source computer records its interactions with the DC in C:\Windows\Debug\NetSetup.log. You can review this log file to determine whether these interactions caused the issue. For example, if the issue occurred during a domain join operation, follow the processes that relate to the domain join.

In the following excerpt from NetSetup.log, the first line indicates that the source computer connected successfully to the DC, but the second line indicates that the attempt to connect to the LDAP directory service failed and generated code `0x6BA`. This type of failure might indicate a port issue.

```output
NetpJoinDomainOnDs: status of connecting to dc '\\DCNAME': 0x0
NetpGetComputerObjectDn: Unable to bind to DS on '\\DCNAME': 0x6ba
NetpCreateComputerObjectInDs: NetpGetComputerObjectDn failed: 0x6ba
NetpProvisionComputerAccount: LDAP creation failed: 0x6ba
ldap_unbind status: 0x0
NetpJoinCreatePackagePart: status:0x6ba.
NetpJoinDomainOnDs: Function exits with status of: 0x6ba
NetpJoinDomainOnDs: status of disconnecting from '\\DCNAME': 0x0
NetpResetIDNEncoding: DnsDisableIdnEncoding(RESETALL) on 'DOMAINNAME' returned 0x0
NetpJoinDomainOnDs: NetpResetIDNEncoding on 'DOMAINNAME': 0x0
NetpDoDomainJoin: status: 0x6ba
```

Typically, when an "RPC server is unavailable" message occurs during this process, it's because TCP port 135, SMB port 445, or the negotiated dynamic RPC port (between 49152 and 65535) is blocked between the source computer and the DC, or RPC on the target computer allocated a dynamic port that's outside the firewall's allowed range. Less commonly, if the source computer doesn't identify or connect to the DC, there could be an underlying issue in DNS or the network infrastructure.

| Result | Next step |
| - | - |
| The source computer didn't connect to a DC. | Go to [Step 5: Check the RPC port mappings and connections](#step-5-check-the-rpc-port-mappings-and-connections). |
| The source computer connected to a DC, but didn't bind to the directory service. | Go to [Step 5.3: Check the firewall configuration for the ports that the endpoint mapper uses](#step-53-check-the-firewall-configuration-for-the-ports-that-the-endpoint-mapper-uses). |
| The source computer successfully connected to a DC and to the directory service. | Continue to **Step 2: Check the services that support RPC and DC operations**. |

### Step 2: Check the services that support RPC and DC operations

You can use the Services MMC snap-in to manage the services locally or remotely. You can also use PowerShell to manage the services locally or remotely (if the remote computer is configured to accept remote PowerShell cmdlets).

On affected workload computers, verify that the following services and their required dependencies are running:

- Remote Procedure Call service (RpcSs)
- RPC Endpoint Mapper service (RpcEptMapper)
- The affected workload service

If the workload requires the TCP/IP NetBIOS Helper (lmhosts) and Remote Registry (RemoteRegistry) services, make sure that those services are running.

If the affected computer is a domain member, make sure that the Netlogon service is running.

On affected domain controllers, verify that the following services and their required dependencies are running:

- Netlogon service
- Active Directory Domain Services service
- Kerberos Key Distribution Center (KDC) service

Review the startup settings of these services. Verify that the services use the expected startup settings. If you change the **Startup Type**, you might have to restart the affected service.

| Result | Next step |
| - | - |
| The services are running and don't need changes. | Continue to **Step 3: Check the protocol registry entries**. |
| One or more services required starting or reconfiguring. | *Checkpoint A*<br/>Try the operation that generated the error again. If the error persists, continue to **Step 3: Check the protocol registry entries**. |

### Step 3: Check the protocol registry entries

[!INCLUDE [Important registry alert](../../../includes/registry-important-alert.md)]

On the affected computer, in Registry Editor, select the `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Rpc\ClientProtocols` subkey. This subkey should contain the following entries:

- `ncacn_http`
  - Type: `REG_SZ`
  - Value: `rpcrt4.dll`
- `ncacn_ip_tcp`
  - Type: `REG_SZ`
  - Value: `rpcrt4.dll`

If the entries are missing or corrupt, open a Command Prompt window on the affected computer, and then run the following command:

```cmd
sfc /scannow
```

Follow the instructions that the `sfc` command provides. After this process finishes, check the `ClientProtocols` entries again. If the entries or their values are missing or incorrect, you can manually create or reset the values of these entries.

| Result | Next step |
| - | - |
| The registry entries don't need changes. | Continue to **Step 4: Check clock synchronization**. |
| You repaired the registry entries. | *Checkpoint B*<br/>Try the operation that generated the error again. If the error persists, continue to **Step 4: Check clock synchronization**. |

### Step 4: Check clock synchronization

The difference in time between the DC and the source computer or the target computer must be less than five minutes (five minutes is the default synchronization limit). Typically, if the clocks aren't synchronized, Windows can resynchronize them automatically. However, under some conditions the discrepancy might become too large to automatically fix (such as a domain member computer that doesn't use a local DC as its time server). The `MaxPosPhaseCorrection` and `MaxNegPhaseCorrection` settings define the maximum positive and negative time offsets (in seconds) that the Windows Time service corrects automatically; time samples that exceed these limits are discarded. By contrast, `MaxAllowedPhaseOffset` determines whether Windows Time adjusts an accepted offset gradually or sets the clock immediately.

To review the clock status and settings, open an elevated Command Prompt window on each of the affected computers. Run the following commands:

```cmd
w32tm /query /status /verbose
w32tm /query /configuration
```

For each computer, verify the configured time source and the effective `MaxPosPhaseCorrection` and `MaxNegPhaseCorrection` settings. If the clocks aren't synchronized, take one of the following actions:

- If the clock difference is within the configured `MaxPosPhaseCorrection` and `MaxNegPhaseCorrection` limits, open an elevated command prompt window on the affected computer, and then run the following command:

  ```cmd
  w32tm /resync /rediscover
  ```

- If the required correction exceeds those configured limits, use your appropriate operational procedure to manually correct the clock locally against a trusted time source. Then, at the elevated command prompt on the affected computer, run `w32tm /resync /rediscover`.

For more information about the clock settings, see [Windows Time service tools and settings](/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

For more information about troubleshooting authentication issues, see [Kerberos authentication troubleshooting guidance](../windows-security/kerberos-authentication-troubleshooting-guidance.md).

| Result | Next step |
| - | - |
| The clocks don't need changes. | Continue to **Step 5: Check the RPC port mappings and connections**. |
| You resynchronized the clocks. | *Checkpoint C*<br/>Try the operation that generated the error again. If the error persists, continue to **Step 5: Check the RPC port mappings and connections**. |

### Step 5: Check the RPC port mappings and connections

The following steps involve the PortQry tool. If you're not familiar with this tool, see [How to use PortQry to troubleshoot Active Directory connectivity issues](use-portqry-verify-active-directory-tcp-ip-connectivity.md).

#### Step 5.1: Test name resolution and port settings

At the command prompt on the source computer, run the following command:

```cmd
Portqry.exe -n <TargetFQDN> -e 135
```

> [!NOTE]  
>
> - In this command, \<*TargetFQDN*> represents the FQDN of the target computer.
> - If you want to run PortQry against an IP address instead of an FQDN, use `Portqry.exe -n <ip_address> -e 135 -nr`. Using `-nr` prevents a reverse lookup test that might introduce an issue at the DNS level instead of the RPC level.

When PortQry runs successfully, the command output contains the following information:

- The results of name resolution for the target computer. PortQry should be able to resolve the fully qualified domain name (FQDN) to the correct IP address.
- The status of TCP port 135, which should be `LISTENING`.
- The results of the endpoint mapper query. This list shows the ephemeral ports that the endpoint mapper registered on the target computer and the services that use those ports.
  > [!NOTE]  
  > PortQry lists the ports, but it doesn't test whether those ports are reachable.

Depending on the PortQry result, go to the section indicated in the following table:

| Result | Next step |
| - | - |
| The output appears to be correct. | Go to [Step 6: Check the dynamic port allocation and connections](#step-6-check-the-dynamic-port-allocation-and-connections). |
| PortQry can't resolve the FQDN of the target computer to its IP address. | Continue to **Step 5.2: Check the DNS host configuration**. |
| The port status is `NOT LISTENING` or `FILTERED`, and there's no port list | Go to [Step 5.3: Check the firewall configuration for the ports that the endpoint mapper uses](#step-53-check-the-firewall-configuration-for-the-ports-that-the-endpoint-mapper-uses) |

#### Step 5.2: Check the DNS host configuration

Use the DNS console to view the configuration of the DNS zone that hosts the affected computers. Check the following record types, depending on the context of the RPC issue:

| Context | Records to check | Relevant data |
| - | - | - |
| The source computer can't identify or contact a DC | For each DC, A records (IPv4) and AAAA records (IPv6) | FQDN and IP address of each DC |
| The source computer can't sign in to AD DS (the LDAP Bind operation fails) | SRV records for the LDAP service on each DC | Includes name, protocol, domain, and port information for the LDAP service on each DC |
| AD replication fails because DCs can't identify each other | CNAME records for the DCs in the forest-level _msdcs node | Includes the directory service agent (DSA) GUID for the AD DS instance on each DC |

For more information about these record types, see the following articles:

- [DNS and AD DS](/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [How DNS Support for Active Directory Works](/previous-versions/windows/it-pro/windows-server-2003/cc759550(v=ws.10))

If you change the DNS configuration, run `Portqry.exe -n <TargetFQDN> -e 135` again. Depending on the PortQry result, go to the section indicated in the following table:

| Result | Next step |
| - | - |
| The DNS records appear to be correct without changes. | To look for deeper DNS issues, go to [DNS Troubleshooting Guidance](troubleshoot-dns-guidance.md). |
| You changed the DNS configuration, but PortQry still indicates that there's an issue. | Review the PortQry output and take one of the following actions:<ul><li>If PortQry still can't resolve the target FQDN, go to [DNS Troubleshooting Guidance](troubleshoot-dns-guidance.md).</li><li>If PortQry resolves the target FQDN, but TCP port 135 is `NOT LISTENING` or `FILTERED`, continue to **Step 5.3: Check the firewall configuration for the ports that the endpoint mapper uses**.</li></ul> |
| You changed the DNS configuration, and the PortQry output is correct. | *Checkpoint D*<br/>Try the operation that caused the RPC error again. If the RPC error persists, continue to **Step 5.3: Check the firewall configuration for the ports that the endpoint mapper uses**. |

#### Step 5.3: Check the firewall configuration for the ports that the endpoint mapper uses

The most common cause of port-related issues is that a device that's between the client and the server isn't correctly allowing RPC communication. RPC communication uses ephemeral ports (also known as high ports or dynamic ports) that the RPC endpoint mapper assigns. Firewalls must allow communication that uses these ports in addition to port 135 (the default RPC port).

For domain controllers, make sure that the following ports are open:

| Service | Source (RPC client) port | Target (RPC server) port |
| - | - | - |
| **W32Time** | 123 (UDP) | 123 (UDP) |
| **RPC endpoint mapper** | 49152 - 65535 (TCP) | 135 (TCP) |
| **Kerberos password change** | 49152 - 65535 (TCP, UDP) | 464 (TCP, UDP) |
| **RPC for LSA, SAM, NetLogon** | 49152 - 65535 (TCP) | 49152 - 65535 (TCP) |
| **LDAP** | 49152 - 65535 (TCP, UDP) | 389 (TCP, UDP) |
| **LDAP SSL** | 49152 - 65535 (TCP) | 636 (TCP) |
| **LDAP GC** | 49152 - 65535 (TCP) | 3268 (TCP) |
| **LDAP GC SSL** | 49152 - 65535 (TCP) | 3269 (TCP) |
| **DNS** | 53, 49152 - 65535 (TCP, UDP) | 53 (TCP, UDP) |
| **FRS RPC** | 49152 - 65535 (TCP) | 49152 - 65535 (TCP) (deprecated) |
| **Kerberos** | 49152 - 65535 (TCP, UDP) | 88 (TCP, UDP) |
| **SMB** | 49152 - 65535 (TCP) | 445 (TCP) |
| **DFSR RPC** | 49152 - 65535 (TCP) | 49152 - 65535 (TCP) |

Not all the ports that are listed in the tables here are required in all scenarios. For example, if the firewall separates member computers and DCs, you don't have to open the FRS or DFSR ports. Also, if you know that no workloads use LDAP with SSL/TLS, you don't have to open ports 636 and 3269. For more information about RPC ports and firewalls, see [How to configure a firewall for Active Directory domains and trusts: Windows Server 2008 and later versions](../active-directory/config-firewall-for-ad-domains-and-trusts.md#windows-server-2008-and-later-versions)

The following commands use PortQry and `Test-NetConnection` to verify the statuses of required ports and port ranges. On the source computer, open an elevated Windows PowerShell command prompt window, and then run these commands in sequence (or as a script).

```powershell
portqry -n <problem_server> -e 135
portqry -n <problem_server> -e 445
portqry -n <problem_server> -e 389
portqry -n <problem_server> -p UDP -e 389

# Example PortQry output when TCP 135 is blocked by a firewall:
# TCP port 135 <epmap service>: FILTERED

# From the source (RPC client), test TCP connectivity to both port 135 and the exact dynamic port:
Test-NetConnection -ComputerName <problem_server> -Port 135
Test-NetConnection -ComputerName <problem_server> -Port <DynamicPort>
```

The following commands use `tasklist` and `netstat` to identify the relevant service process and listener. Open additional ports only when the affected workload requires them. On the target computer, open an elevated Windows PowerShell window, and then run the following commands in sequence:

```powershell
tasklist /svc /fi "services eq <TargetService>"
netstat -anob | findstr <PID>
```

> [!NOTE]
> In these commands, \<*TargetService*> represents the service on the target computer (for example, `winmgmt`). \<PID> represents the process ID that the `tasklist` command retrieves.

If you had to unblock ports, run PortQry and the `Test-NetConnection` command on the source computer to confirm that the ports are reachable..

| Result | Next step |
| - | - |
| The ports appear to be correctly configured and are reachable without changes. | Go to [Step 6: Check the dynamic port allocation and connections](#step-6-check-the-dynamic-port-allocation-and-connections). |
| The ports appear to be correctly configured, but are unreachable. | Continue to **Step 5.4: Check the allocated dynamic port range**. |
| You unblocked one or more ports, but the ports are still unreachable. | Continue to **Step 5.4: Check the allocated dynamic port range**. |
| You unblocked one or more ports, and the ports are reachable. | *Checkpoint E*<br/>Try the operation that caused the RPC error again. If the RPC error persists, continue to **Step 5.4: Check the allocated dynamic port range**. |

#### Step 5.4: Check the allocated dynamic port range

Workload requirements, legacy configurations, or registry settings might define a dynamic port range that doesn't match the default port range. In such cases, the defined port range might not match the firewall configuration. For example,

- Some previous versions of Windows defined the range of 1025 to 5000 for RPC client dynamic ports.
- The `HKLM\SOFTWARE\Microsoft\Rpc\Internet` subkey might contain entries that define a custom port range, In such cases, the EPM might allocate dynamic ports that are outside the standard range, such as port 5003.

To check the dynamic port range on the affected source and target computers, run the following commands at a command prompt on each computer::

```cmd
netsh int ipv4 show dynamicport tcp
netsh int ipv4 show dynamicport udp
netsh int ipv6 show dynamicport tcp
```

To check for RPC server port restrictions on the target computer, run the following command at the command prompt on the target computer (by default, the Internet subkey doesn't exist unless custom port restrictions are configured):

```cmd
reg query HKLM\SOFTWARE\Microsoft\Rpc\Internet
```

Record the dynamic port range, any RPC port restrictions, and the service endpoint that EPM returned. These are different settings. For more information about these RPC settings, including the registry keys under `HKLM\SOFTWARE\Microsoft\Rpc\Internet`, see [How to configure RPC dynamic port allocation to work with firewalls](configure-rpc-dynamic-port-allocation-with-firewalls.md).

Before you change any of these settings, compare the actual endpoint to the workload's port requirements and the actual firewall configuration. A valid custom or static configuration shouldn't cause an issue, as long as the settings are consistent.

| Result | Next step |
| - | - |
| You didn't change any port range or port restriction settings. | Continue to **Step 6**. |
| You changed port range or port restriction settings. | *Checkpoint F*<br/>Try the operation that caused the RPC error again. If the RPC error persists, continue to **Step 6**. |

### Step 6: Check the dynamic port allocation and connections

This section uses network trace data to look at RPC operations in greater detail, as well as Distributed COM (DCOM) operations that function on top of the RPC layer.

Collect simultaneous network traces of the operation on the source and target computers. For information about how to collect this data, see [Collect simultaneous network traces](#collect-simultaneous-network-traces). Preserve copies of the original trace files for reference, and if needed, to share with Microsoft Support.

Use a trace viewing tool such as Wireshark to review traces. To convert .etl traces into .pcapng files that WireShark can analyze, you can use etl2pcapng.exe. For information about how to use this tool (and for downloadable files), see [etl2pcapng](https://github.com/microsoft/etl2pcapng#usage).

Your analysis tool should have labeling or filter settings that you can use to help isolate EPM or DCOM exchanges.

#### Step 6.1: Check that the target computer allocated a dynamic port

When RPC is functioning correctly, the target computer responds to the source computer's request by allocating a port. Both computers record these interactions in the trace data.

You should see `EPM:Request` and `EPM:Response` events occurring together. The `EPM:Response` event includes the dynamic port number that EPM allocated.

The details of these events vary depending on the type of service that's involved. Native RPC interfaces (such as Active Directory replication (DRSR UUID `e3514235-4b06-11d1-ab04-00c04fc2dcd2`) and Netlogon) and DCOM workloads (such as WMI, MMC snap-ins, Certificate Enrollment, Configuration Manager, or Failover Cluster WMI providers) use different syntax to request dynamic ports from the RPC service.

- A native RPC interface sends an EPM `ept_map` request on TCP port 135. The RPC service returns the dynamic TCP port in the RPC tower
- A DCOM workload sends `DCOM:RemoteCreateInstance Request` on TCP 135 instead of EPM packets. The port that's allocated is returned as part of `DCOM:RemoteCreateInstance Response`. To find the allocated dynamic port, expand `DCOM:RemoteCreateInstance Response` and inspect `NetworkAddress:[<Port>]` (for example, `[59961]`).

For additional troubleshooting, you can use [RPC Extended Error Information (EEInfo)](/windows/win32/rpc/obtaining-extended-rpc-error-information) or [Event Tracing for Windows (ETW) traces](/windows/win32/etw/event-tracing-portal). Check the following client runtime routines for the status code `0x6BA` (`1722`):

| Runtime component and routine | ETW / EEInfo detection location | Diagnostic meaning |
| :--- | :--- | :--- |
| `RPCRT4.dll` (`OSF_CCALL::BindToServer`) | `EEInfoDLTCPOrHTTP_Open` / `EEInfoDLWSOpen` / `EEInfoDLNextAddress` | The RPC client runtime failed to establish a TCP socket or HTTP connection to TCP port 135 or the negotiated dynamic port (for example, `WSAETIMEDOUT` or `WSAECONNRESET`). |
| `rpcss.dll` (`CRemoteMachine::Activate`) | `LogRemoteSideUnreachable` / `EEInfoDLOSF_CCONNECTION__SendBindPacket` / `EEInfoDLInitializeThirdLeg` | DCOM remote activation on TCP 135 failed during RPC bind or three-leg authentication (such as Kerberos failure, `invalid_checksum`, or DCOM packet integrity rejection). |
| `rpcss.dll` (`CServerListEntry::CallServer`) | `CProcess::ServerTCPPortOpen` | DCOM resolved the target computer, but the subsequent call to the process endpoint or local RPC endpoint failed. |

EEInfo locations help identify the failing path. However, they don't uniquely establish the cause of the issue. Correlate the full chain with events and traces.

> [!NOTE]  
> If the EPM doesn't return a dynamic port or returns code `1753` ("No more endpoints available from the endpoint mapper"), review the trace data to verify that the target computer is correctly identified, and that the requested service is initialized and registered.

| Result | Next step |
| - | - |
| The target computer successfully allocated a dynamic port for the requested service. | Go to [Step 6.4: Check that the source computer connected to the target dynamic port](#step-64-check-that-the-source-computer-connected-to-the-target-dynamic-port). |
| The target computer didn't respond to the request for port information. | Go to [Step 7: Check for TCP SYN retransmits](#step-7-check-for-tcp-syn-retransmits). |
| The target computer did respond, but it couldn't allocate a port. The target computer and service are correctly identified and available. | Go to [Step 6.3: Check for ephemeral TCP port exhaustion](#step-63-check-for-ephemeral-tcp-port-exhaustion). |
| The target computer denied access to a DCOM process (this criteria only applies to DCOM exchanges). | Continue to **Step 6.2**. |

#### Step 6.2: Check DCOM authentication levels and restriction policies

**Authentication levels**

If a DCOM workload can't connect to the EPM on the target computer, look for the following events in the trace data and the event logs:

- **On the target computer, Event ID 10036**: Target computer event ID 10036 (Microsoft-Windows-DistributedCOM provider) indicates that an activation request used an authentication level below `RPC_C_AUTHN_LEVEL_PKT_INTEGRITY`.
- **On the source computer, event ID 10037 and event ID 10038**: Use source computer event IDs 10037 and 10038 to identify the relevant application.
- **Event ID 10027 (when the RPC issue affects certificate enrollments)**: Event ID 10027 (Microsoft-Windows-DistributedCOM provider) might record a remote activation denial. To examine the effective user rights, policy, and DCOM permissions, follow the instructions in [Error 0x800706ba "The RPC Server is unavailable" when you enroll a certificate](../certificates-and-public-key-infrastructure-pki/error-0x800706ba-certificate-enrollment.md).

> [!NOTE]  
> You might also see instances of event ID 10016. [DCOM event ID 10016 is logged in Windows](../../windows-client/application-management/event-10016-logged-when-accessing-dcom.md) lists examples of event ID 10016 that you can ignore. Don't change DCOM permissions merely to suppress them. If you find instances of event ID 10016 that differ from these examples, correlate them with the failing application.

Correlate the failed operation with the application, caller, and System events at the same timestamp. By itself, a TCP FIN or RST doesn't establish that authentication or permissions failed.

To update supported systems and correct the application's activation authentication level, follow the instructions in [KB5004442 - Manage changes for Windows DCOM Server Security Feature Bypass (CVE-2021-26414)](https://support.microsoft.com/servicing/os/windows/2021/06/kb5004442-manage-changes-for-windows-dcom-server-security-feature-bypass-cve-2021-26414).

> [!IMPORTANT]  
> Don't disable DCOM hardening or use its historical compatibility registry switch as a workaround.

**Restriction policies**

Verify the values of `MachineAccessRestriction` and `MachineLaunchRestriction` in the following registry subkeys:

- `HKLM\SOFTWARE\Microsoft\Ole` - Local computer policy
- `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DCOM` - Group policy

Group policy settings might take precedence over the local settings. If the values aren't consistent, review the effective policy and winning group policy object (GPO) before you consider making changes.

> [!IMPORTANT]  
> Don't delete restriction values as a general RPC troubleshooting step.

For more information about these restrictions, see the following articles:

- [MachineAccessRestriction](/windows/win32/com/machineaccessrestriction)
- [MachineLaunchRestriction](/windows/win32/com/machinelaunchrestriction)
- [DCOM: Machine Access Restrictions in Security Descriptor Definition Language (SDDL) syntax](/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/dcom-machine-access-restrictions-in-security-descriptor-definition-language-sddl-syntax)
- [DCOM: Machine Launch Restrictions in Security Descriptor Definition Language (SDDL) syntax](/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/dcom-machine-launch-restrictions-in-security-descriptor-definition-language-sddl-syntax)

| Result | Next step |
| - | - |
| You didn't find an underlying DCOM issue. | Continue to **Step 6.3**. |
| An underlying issue (such as DCOM operations or authentication) might exist, but it wasn't resolved. | Consider contacting Microsoft Support for assistance. |
| You found and fixed an underlying issue. | *Checkpoint G*<br/>Try the operation that generated the error again. If the error persists, continue to **Step 6.3**. |

#### Step 6.3: Check for ephemeral TCP port exhaustion

If a process leaks TCP sockets, it might consume all of the dynamic ports in the available range (49152 to 65535). This issue might affect the source computer or the target computer.

To identify the leaking process ID (PID) and executable, in a Windows PowerShell Command Prompt window on the affected computer, run the following cmdlets:

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Tcpip'; Id=4227,4231} -MaxEvents 20
Get-NetTCPConnection | Group-Object -Property State, OwningProcess | Sort-Object Count -Descending | Select-Object -First 15 Count, Name, @{Name='ProcessName';Expression={(Get-Process -Id ($_.Name.Split(',')[1].Trim()) -ErrorAction SilentlyContinue).ProcessName}}
```

If feasible, stop the leaking process, and then collect any relevant diagnostic data. If needed, restart the affected computer. For more information and additional procedures, see [Troubleshoot port exhaustion issues](../../windows-client/networking/tcp-ip-port-exhaustion-troubleshooting.md).

| Result | Next step |
| - | - |
| You don't see any evidence of port exhaustion. | Continue to **Step 6.4**. |
| You stopped or fixed the leaking process. | *Checkpoint H*<br/>Try the operation that caused the RPC error again. If the RPC error persists, continue to **Step 6.4**. |
| You suspect port exhaustion, but you can't fix it. | Consider contacting Microsoft Support for assistance. |

#### Step 6.4: Check that the source computer connected to the target dynamic port

In the trace data from the source computer, look for the dynamic port number that the EPM on the target computer allocated.

If the source computer connected to the dynamic port, but the RPC issue persists, consider contacting your network administrator or creating a support request.

| Result | Next step |
| - | - |
| The source computer can't connect. | Continue to **Step 7: Check for TCP SYN retransmits**. |
| The source computer connected to the specified port. | *Checkpoint I*<br/>Try the operation that caused the RPC error again. If the RPC error persists, consider contacting Microsoft Support for assistance. |

### Step 7: Check for TCP SYN retransmits

This step focuses on the [three-way TCP handshake](three-way-handshake-via-tcpip.md) process. This process must finish successfully before RPC communication can start. If the three-way TCP handshake fails, you see repeated `TCP:[SynReTransmit]` entries in the network trace data. This behavior might indicate a network issue between the computers.

#### Step 7.1: Does the trace data contain TCP SYN retransmits?

If the source computer can't connect, check the trace data on both the source and target computers for TCP SYN retransmits for the dynamic port. The following list suggests paths for investigation, depending on what you find in the trace data. During a normal handshake exchange, the source computer sends a TCP SYN packet to the target computer. The target computer receives the SYN packet and responds by sending a SYN-ACK packet. The source computer receives the SYN-ACK packet, and sends an ACK packet in response. This response completes the handshake. SYN retransmits indicate that something is interrupting this process.

Compare the source and target trace data to identify which transmissions are interrupted.

| Result | Next step |
| - | - |
| There are no TCP SYN retransmits. | Consider contacting Microsoft Support for assistance. |
| The source computer sends a SYN packet, but the target computer doesn't receive it. | Continue to **Step 7.2: Look for a network device that's dropping packets**. Concentrate on the network path from the source computer to the target computer. |
| The target computer receives the SYN packet but doesn't respond. | Go to [Step 5.3: Check the firewall configuration for the ports that the endpoint mapper uses](#step-53-check-the-firewall-configuration-for-the-ports-that-the-endpoint-mapper-uses). |
| The target computer responds by sending a SYN-ACK packet, but the source computer doesn't receive it. | Continue to **Step 7.2: Look for a network device that's dropping packets**. Concentrate on the network path from the target computer to the source computer. |
| The source computer receives the SYN-ACK packet, and sends its own ACK packet (the handshake exchange succeeds). | <ul><li>If your workload doesn't use DCOM, look for anomalies in the RPC binding and call traffic that follows the handshake. Consider contacting Microsoft Support for assistance.</li><li>If your workload is using DCOM, go to [Step 6.2: Check DCOM authentication levels and restriction policies](#step-62-check-dcom-authentication-levels-and-restriction-policies).</li></ul> |

#### Step 7.2: Look for a network device that's dropping packets

TCP SYN retransmits indicate that one of the following factors is blocking communication:

- The firewall in the environment blocks the dynamic port range.
- A middle device is dropping the packets.
- The target computer is dropping the packets. This issue could be caused by configurations such as [Windows Filtering Platform (WFP) packet drop](/windows/security/threat-protection/auditing/audit-filtering-platform-packet-drop), Network Interface Card (NIC) packet drop, or [filter driver](/windows-hardware/drivers/network/sending-data-from-a-filter-driver) modifications.

For example, if the source computer trace shows `TCP:[SynReTransmit]` to `DstPort=DCE endpoint resolution(135)` but doesn't show a corresponding `SYN-ACK` from the DC or the target computer, a firewall or intermediate network device is dropping TCP port 135.

The SYN retransmits don't identify the problem device, just the fact that there's an issue. You might need assistance from a network administrator to identify and fix this issue.

| Result | Next step |
| - | - |
| You can't identify the cause of the TCP SYN retransmits. | Consider contacting Microsoft Support for assistance. |
| You fixed the cause of the TCP SYN retransmits | *Checkpoint J*<br/>Try the operation that caused the RPC error again. If the RPC error persists,  consider contacting Microsoft Support for assistance. |

## Scenario 2: Advanced troubleshooting for workload-specific issues

A number of Windows services and tools use RPC in specific ways that can help you isolate the cause of an "RPC server is unavailable" issue. This section helps you troubleshoot issues that the following services or tools might experience:

- Active Directory replication
- Certificate enrollment or Active Directory Certificate Services (AD CS) operations
- DFS namespace access and administration
- MMC snap-ins for administrative operations such as Failover Cluster Manager or Disk Management
- Remote WMI administration
- Windows Update (servicing) operations and in-place operating system upgrades

Some of the following sections recommend that you follow the general troubleshooting steps in [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting) first before you try the more specialized procedures. In the sections that indicate that you should try the specialized steps first, and those steps don't resolve the issue, you can still use [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting) later.

### Scenario 2.1 Active Directory replication

> [!IMPORTANT]  
> AD DS uses a multi-master replication model. This model can add significant complexity to the RPC-level interactions between DCs.
>
> - In its simplest form, two DCs that are configured as replication partners can interchange roles. Either DC can send or receive replicated data as needed (the factors that can limit this flexibility are beyond the scope of this article).
> - Changes to data in the directory replicate "on demand." For example, one DC (DC1) requests information from another DC (DC2), and then DC2 sends the requested information back to DC1.
> - In terms of the replication topology, the DC that requests and receives the replicated changes is known as the *destination DC* (occasionally it's also known as the *requesting DC*). The DC that sends data to the destination server is the *source DC*.
> - The terminology that's typically used for the replication process is independent of the terminology used in this article for the RPC process. For example, when the destination DC contacts the source DC to send a request, it acts as the RPC client (RPC source computer). The source DC acts as the RPC server (RPC target computer).
> - In addition to replication requests and responses, replication partners also use RPC to exchange status information and notifications.

To troubleshoot an RPC issue during AD replication, you have to determine which replication partner is the requesting (destination) DC (the RPC client), and which replication partner is the source DC (the RPC server).

The following messages and log entries indicate that the Active Directory replication process encountered the RPC issue, and help you identify the requesting (destination) DC and the source DC.

| Context | Message |
| - | - |
| Promoting a DC | `The operation failed because: Active Directory Domain Services could not create the NTDS Settings object for this Active Directory Domain Controller CN=NTDS Settings,CN=<Name of DC being promoted),CN=Servers,CN=<site name>,CN=Sites,CN=Configuration,DC=<forest root domain> on the remote AD DC <helper DC>.<domain name>.<top level domain>. Ensure the provided network credentials have sufficient permissions. "The RPC server is unavailable."` |
| DCDiag administrative tool | `[Replications Check,<DC Name>] A recent replication attempt failed:`<br/>`From <source DC> to <target DC>`<br/>`Naming Context: <DN path of directory partition>`<br/>`The replication generated an error (1722):`<br/>`The RPC server is unavailable.` |
| Repadmin administrative tool | `Last attempt @ <date> <time> failed, result 1722 (0x6ba):`<br/>`The RPC server is unavailable.` |
| The **Replicate now** command in Active Directory Sites and Services | `The following error occurred during the attempt to synchronize naming context <DNS name of directory partition> from domain controller <source DC host name> to domain controller <target DC hostname>:The RPC server is unavailable. This operation will not continue. This condition may be caused by a DNS lookup problem.` |

Active Directory events that commonly cite the 1722 status include but are not limited to:

|Event source|Event ID|Event string|
|---|---|---|
|Microsoft-Windows-ActiveDirectory_DomainService|1125|`The Active Directory Domain Services Installation Wizard (Dcpromo) was unable to establish connection with the following domain controller.`|
|NTDS KCC|1311|`The Knowledge Consistency Checker (KCC) has detected problems with the following directory partition.`|
|NTDS KCC|1865|`The Knowledge Consistency Checker (KCC) was unable to form a complete spanning tree network topology. As a result, the following list of sites cannot be reached from the local site.`|
|NTDS KCC|1925|`The attempt to establish a replication link for the following writable directory partition failed.`|
|NTDS Replication|1960|`Internal event: The following domain controller received an exception from a remote procedure call (RPC) connection. The operation may have failed.`|

If you observe messages or events that resemble those that this section describes, work through the general troubleshooting steps in [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting) first. If those steps don't resolve the issue, see [Troubleshoot replication error 1722](../active-directory/replication-error-1722-rpc-server-unavailable.md) for more detailed information about troubleshooting this issue in the context of Active Directory.

### Scenario 2.2: Certificate enrollment or ADCS operations

During the certificate enrollment process, you see error messages that resemble the following messages:

- Message example 1:

  ```output
  An error occurred whilst enrolling for a certificate. The certificate request could not be submitted to the certification authority.
  Url: <certificate server FQDN>\MyPKI
  Error: The RPC server is unavailable. 0x800706ba (WIN32: 1722 RPC_S_SERVER_UNAVAILABLE)
  ```

- Message example 2:

  ```output
  Active Directory Enrollment Policy
  Contoso_Computers_v4   Status: Failed
  The RPC server is unavailable
    The certificate request could not be submitted to the certification authority.
    The RPC server is unavailable. 0x800706ba (WIN32: 1722 RPC_S_SERVER_UNAVAILABLE)
  ```

- Message example 3:

  ```output
  An error occurred while enrolling for a certificate. The certificate request could not be submitted to the certification authority.
  Url: <certificate server FQDN>
  Error: The RPC server is unavailable. 0x800706ba (WIN32: 1722 RPC_S_SERVER_UNAVAILABLE)
  ```

In addition to the potential causes of RPC issues that this article described previously, the certificate enrollment process involves factors such as permissions and group policy settings. If you observe messages or events that resemble those that this section describes, see [Error 0x800706ba during certificate enrollment](../certificates-and-public-key-infrastructure-pki/error-0x800706ba-certificate-enrollment.md).

### Scenario 2.3: DFS namespace access and administration

When you access, modify, or create a DFS namespace on a DFS namespace server, domain member server, or Windows client that has File Services tools (included in Remote Server Administration Tools (RSAT)) installed, you see the following error message:

```output
The namespace cannot be queried. The RPC server is unavailable.
```

If you observe messages or events that resemble those that this section describes, see [Error when you attempt to create a DFS Namespace: The namespace cannot be queried. The RPC server is unavailable](../networking/namespace-not-queried-rpc-server-unavailable.md) for information about how to troubleshoot this issue in the context of DFS namespaces.

### Scenario 2.4: Failover clustering and remote storage management

While you administer failover clusters or remote storage, you might see a 1722 or `0x800706BA` message. In such cases, add the following checks to the steps in [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting):

- Verify cluster node and resource health locally by using `Get-ClusterNode` and `Get-ClusterGroup`. A `0x800706BA` error in Failover Cluster Manager or Disk Management doesn't necessarily mean the cluster lost quorum, but you should check the cluster state.
- If the issue occurs while you're using the Disk Management or Computer Management MMC snap-ins, confirm that the Workstation service (LanmanWorkstation) has registered `\\.\PIPE\wkssvc`. For example, use Windows PowerShell to run a command that resembles the following cmdlet:

  ```powershell
  Get-ChildItem '\\.\PIPE\' | Where-Object { $_.Name -like "*wkssvc*" }
  ```

If the RPC issue persists, collect cluster and Health Service diagnostics.

### Scenario 2.5: Remote Windows Management Instrumentation (WMI) connectivity

Remote WMI operations commonly experience permissions issues. For baseline WMI DCOM and namespace permissions, see [Scenario guide: Troubleshoot WMI connectivity and access issues](../system-management-components/scenario-guide-troubleshoot-wmi-connectivity-access-issues.md).

To troubleshoot other possible causes of this issue, follow these steps:

1. Run `Get-CimInstance -ClassName Win32_OperatingSystem` locally on the target computer to determine whether the WMI failure is local or remote.
1. If local WMI works, run the following commands at the command prompt to inspect the dynamic port range on the target computer.

   ```cmd
   netsh int ipv4 show dynamicport tcp
   reg query HKLM\SOFTWARE\Microsoft\Rpc\Internet
   ```

1. Test the port that the winmgmt process is listening on (for example, by using PortQry).
1. In a situation in which you can't open a dynamic port, use `New-CimSession` over WS-Management (WinRM TCP port 5985 or 5986) to connect.
   For more information, see [New-CimSession](/powershell/module/cimcmdlets/new-cimsession).

### Scenario 2.6: Windows Update and in-place operating system upgrades

If `0x800706BA` occurs during the update or upgrade process, gather information from the logs to isolate the underlying cause of the issue. To find more information about how the issue occurred, check the following resources for entries that share the exact failure timestamp.

- Application log (in particular, Event ID 1000)
- Windows Error Reporting (in particular, Event ID 1001)
- WindowsUpdate.log
- CBS.log

Correlate the information from these resources to identify a process that crashed or restarted at the same time that `0x800706BA` occurred.

## Scenario 3: Recent DC removal

If a DC failed, was demoted, or was forcibly removed from the domain, verify that the DC metadata is cleaned up.

> [!IMPORTANT]  
> Use manual metadata cleanup steps only for a DC that you confirmed is permanently retired or forcibly removed, and whose metadata remains. Don't use it for a temporarily unreachable DC or as a generic repair for error 1722. For more information about this situation, including identity, role, and verification requirements, see [Clean up Active Directory Domain Controller server metadata](/windows-server/identity/ad-ds/deploy/ad-ds-metadata-cleanup).

To do this, follow these steps:

1. Start **Active Directory Sites and Services**.
1. Connect to a replication partner of the removed DC, right-click **Active Directory Sites and Services**, and then select **Change Domain Controller**. Select the name of the DC from which you want to remove the metadata, and then select **OK**.
1. Expand the site of the DC that was forcibly removed, expand **Servers**, expand the name of the DC, right-click **NTDS Settings**, and then select **Delete**.
1. In **Active Directory Sites and Services**, select **Yes** to confirm that you want to delete the NTDS Settings.
1. In **Deleting Domain Controller**, select **This Domain Controller is permanently offline and can no longer be demoted using the Active Directory Domain Services Installation Wizard (DCPROMO)**, and then select **Delete**.
1. If the DC is a global catalog server, select **Yes** in the **Delete Domain Controller** dialog box to continue the deletion.
1. If the DC currently holds one or more operations master roles, select **OK** to move the role or roles to the DC that is shown.
1. Right-click the DC that was forcibly removed, and then select **Delete**.
1. In the **Active Directory Domain Services** dialog box, select **Yes** to confirm that you want to delete the DC.

Try the operation that caused the RPC error again. If the issue persists, go to [Scenario 1: Basic RPC troubleshooting](#scenario-1-basic-rpc-troubleshooting).

## Data collection

The following sections describe how to collect data to assist in troubleshooting or requesting support.

### Collect simultaneous network traces

The following procedures use the Windows native [netsh](/windows-server/administration/windows-commands/netsh) utility. On both the source (client) computer and the target (server) computer, follow these steps to open an elevated Command Prompt window:

1. Select **Search**, and then enter *cmd*.
1. In the search results, right-click **Command Prompt**, and then select **Run as administrator**. Select **Yes** in the User Account Control window.

To collect trace data, follow these steps:

1. To start tracing on the source computer, run the following command at the source computer's command prompt:

   ```cmd
   netsh trace start scenario=netconnection capture=yes tracefile=c:\source_nettrace.etl maxsize=512 overwrite=yes report=yes
   ```

   The trace data is collected in the c:\source_nettrace.etl file.

1. To start tracing on the target computer, run the following command at the target computer's command prompt:

   ```cmd
   netsh trace start scenario=netconnection capture=yes tracefile=c:\target_nettrace.etl maxsize=512 overwrite=yes report=yes
   ```

   The trace data is collected in the c:\target_nettrace.etl file.

1. Reproduce the issue, and then stop tracing

   Using the source computer, try to reproduce your issue.

1. After you finish, stop the traces on both the source and target computers by running the following command at both command prompts:

   ```cmd
   netsh trace stop
   ```

### Collect a netlogon debug log file

To turn on netlogon debugging, on the affected target computer, open an elevated Command Prompt window, and then run the following command:  

```cmd
NLTest.exe /dbflag:2080FFFF
```

The resulting logs are stored at %windir%\debug\netlogon.log and %windir%\debug\netlogon.bak. After you reproduce the issue, run `NLTest.exe /dbflag:0x0` to turn off verbose logging.

### Data to include in a support request

Before you complete your support request, collect the following information:

- If you encountered the RPC error while attempting to promote a DC, collect the DC promotion log files. These files, dcpromo.log and dcpromoui.log, reside in the %windir%\debug folder on the server that you tried to promote.
- Include network traces that you gathered during troubleshooting, as described in [Collect simultaneous network traces](#collect-simultaneous-network-traces).
- If you don't have network traces, [collect a netlogon debug log file](#collect-a-netlogon-debug-log-file).
- Generate a troubleshooting script ([TSS](../../windows-client/windows-tss/collect-data-analyze-troubleshoot-active-directory-scenarios.md)) or repadmin report on forest-wide AD DS replication health.

Attach this information to your support request.

## References

- [Active Directory replication error 1722: The RPC server is unavailable](../active-directory/replication-error-1722-rpc-server-unavailable.md)
- [Configure Microsoft Distributed Transaction Coordinator (DTC) to work through a firewall](../application-management/configure-dtc-to-work-through-firewalls.md)
- [Error 0x800706ba "The RPC Server is unavailable" when you enroll a certificate](../certificates-and-public-key-infrastructure-pki/error-0x800706ba-certificate-enrollment.md)
- [Error when you attempt to create a DFS namespace: The namespace cannot be queried. The RPC server is unavailable](namespace-not-queried-rpc-server-unavailable.md)
- [How to configure RPC dynamic port allocation to work with firewalls](configure-rpc-dynamic-port-allocation-with-firewalls.md)
- [How to use PortQry to troubleshoot Active Directory connectivity issues](use-portqry-verify-active-directory-tcp-ip-connectivity.md)
- [Remote Procedure Call (RPC) error troubleshooting guidance](../../windows-client/networking/rpc-errors-troubleshooting.md)
- [Scenario guide: Troubleshoot WMI connectivity and access issues](../system-management-components/scenario-guide-troubleshoot-wmi-connectivity-access-issues.md)
- [Specifying endpoints](/windows/win32/rpc/specifying-endpoints)
- [Troubleshoot port exhaustion issues](../../windows-client/networking/tcp-ip-port-exhaustion-troubleshooting.md)
- [Using the PortQry command-line tool](portqry-command-line-port-scanner-v2.md)
- [Windows Server Troubleshooting: RPC server is unavailable](/archive/technet-wiki/4494.windows-server-troubleshooting-rpc-server-is-unavailable)
