---
title: Azure Serial Console for Windows VMs and scale sets
description: Use the Azure Serial Console to access Windows VMs and scale sets when network or OS issues block connections. Enable SAC, run CMD, and send NMI calls.
services: virtual-machines
documentationcenter: ''
ms.topic: troubleshooting
ms.reviewer: mimckitt, mbifeld
author: kaushika-msft
manager: dcscontentpm
ms.author: kaushika
tags: azure-resource-manager
ms.service: azure-virtual-machines
ms.collection: windows
ms.tgt_pltfrm: vm-windows
ms.workload: infrastructure-services
ms.date: 12/18/2026
ms.custom: sap:Cannot connect to my VM
ai-usage: ai-assisted
---
# Azure Serial Console for Windows VMs and scale sets

**Applies to:** :heavy_check_mark: Windows VMs

[!INCLUDE [Feedback](../../../includes/feedback.md)]

## Summary

The Azure Serial Console gives you text-based access to Windows virtual machines (VMs) and virtual machine scale set instances when network or OS problems prevent normal connections. Learn how to enable the serial console, open a CMD or PowerShell instance, and send non-maskable interrupt (NMI) calls to troubleshoot unresponsive VMs.

The Serial Console in the [Azure portal](https://portal.azure.com) provides access to a text-based console for Windows VMs and virtual machine scale set instances. This serial connection connects to the COM1 serial port of the VM or virtual machine scale set instance, providing access to it independent of the network or operating system state. You can access the serial console only by using the Azure portal. Only users with an access role of Contributor or higher to the VM or virtual machine scale set can use it.

Serial Console works in the same manner for VMs and virtual machine scale set instances. In this article, all mentions to VMs implicitly include virtual machine scale set instances unless otherwise stated.

Serial Console is generally available in global Azure regions, Azure Government, and the Azure China cloud.

For serial console documentation for Linux, see [Azure Serial Console for Linux](../linux/serial-console-linux.md).

## Prerequisites

See [Prerequisites to access the Azure Serial Console](serial-console-overview.md#prerequisites-to-access-the-azure-serial-console).

## Enable Serial Console functionality for Windows Server

> [!NOTE]
> If you don't see anything in the serial console, ensure that you enable boot diagnostics on your VM or virtual machine scale set.

### Enable the serial console in custom or older images

Newer Windows Server images on Azure have [Special Administration Console](/previous-versions/windows/it-pro/windows-server-2003/cc787940(v=ws.10)) (SAC) enabled by default. SAC is supported on server versions of Windows. On client versions of Windows, SAC is available on Windows 10, version 2004 or later, and on Windows 11. Serial Console is available for these images when SAC is enabled. SAC isn't available on older client versions (for example, earlier builds of Windows 10, Windows 8, or Windows 7).

For older Windows Server images (created before February 2018), you can automatically enable the serial console through the Azure portal's run command feature. In the Azure portal, select **Run command**, then select the command named **EnableEMS** from the list.

:::image type="content" source="media/serial-console-windows/run-command.png" alt-text="Screenshot of the Run command page of the Azure portal, with EnableEMS command highlighted." lightbox="media/serial-console-windows/run-command.png":::

Alternatively, to manually enable the serial console for Windows VMs or virtual machine scale sets created before February 2018, follow these steps:

1. Connect to your Windows virtual machine by using Remote Desktop.
1. From an administrative command prompt, run the following commands:
    * `bcdedit /ems {current} on`, or `bcdedit /ems '{current}' on` if you're using PowerShell.
    * `bcdedit /emssettings EMSPORT:1 EMSBAUDRATE:115200`.
1. Reboot the system to enable the SAC console.

You can also enable the SAC offline:

1. Attach the Windows disk for which you want to configure SAC as a data disk to the existing VM.
1. From an administrative command prompt, run the following commands:
   * `bcdedit /store <mountedvolume>\boot\bcd /ems {default} on`
   * `bcdedit /store <mountedvolume>\boot\bcd /emssettings EMSPORT:1 EMSBAUDRATE:115200`

#### How do I know if SAC is enabled?

If [SAC](/previous-versions/windows/it-pro/windows-server-2003/cc787940(v=ws.10)) isn't enabled, the serial console doesn't display the SAC prompt. In some cases, the console shows VM health information, and in other cases it's blank. If you're using a Windows Server image created before February 2018, SAC probably isn't enabled.

### Enable the Windows boot menu in the serial console

If you need to enable Windows boot loader prompts to display in the serial console, add the following options to your boot configuration data. For more information, see [bcdedit](/windows-hardware/drivers/devtest/bcdedit--set).

1. Connect to your Windows VM or virtual machine scale set instance by using Remote Desktop.
1. From an administrative command prompt, run the following commands:
   * `bcdedit /set {bootmgr} displaybootmenu yes`
   * `bcdedit /set {bootmgr} timeout 10`
   * `bcdedit /set {bootmgr} bootems yes`

1. Reboot the system to enable the boot menu.

> [!NOTE]
> The timeout that you set for the boot manager menu to display affects your OS boot time. If you think the 10-second timeout value is too short or too long, set it to a different value.

## Use Serial Console

### Use CMD or PowerShell in Serial Console

1. Connect to the serial console. If you successfully connect, the prompt is **SAC>**:

   :::image type="content" source="media/serial-console-windows/connect-sac.png" alt-text="Screenshot of the output of the command for connecting to the serial console, which prompts SAC>." lightbox="media/serial-console-windows/connect-sac.png" border="false":::

1. Enter `cmd` to create a channel that has a CMD instance.
1. Enter `ch -si 1` or press the `<esc>+<tab>` shortcut keys to switch to the channel that's running the CMD instance.
1. Press **Enter**, and then enter sign-in credentials with administrative permissions.
1. After you enter valid credentials, the CMD instance opens.
1. To start a PowerShell instance, enter `PowerShell` in the CMD instance, and then press **Enter**.

   :::image type="content" source="media/serial-console-windows/start-powershell.png" alt-text="Screenshot of the output of the start PowerShell command." lightbox="media/serial-console-windows/start-powershell.png" border="false":::

### Use the serial console for NMI calls

A non-maskable interrupt (NMI) creates a signal that software on a virtual machine can't ignore. Historically, use NMIs to monitor for hardware issues on systems that require specific response times. Today, programmers and system administrators often use NMI as a mechanism to debug or troubleshoot systems that aren't responding.

You can use the serial console to send an NMI to an Azure virtual machine by selecting **Send** > **Send Non-Maskable Interrupt (NMI)** in the toolbar. After the NMI is delivered, the virtual machine configuration controls how the system responds. You can configure Windows to crash and create a memory dump file when it receives an NMI.

:::image type="content" source="media/serial-console-windows/send-nmi.png" alt-text="Screenshot of the Send menu with the Send Non-Maskable Interrupt (NMI) option in the Serial Console toolbar." lightbox="media/serial-console-windows/send-nmi.png":::

For information on configuring Windows to create a crash dump file when it receives an NMI, see [How to generate a crash dump file by using an NMI](https://support.microsoft.com/help/927069/how-to-generate-a-complete-crash-dump-file-or-a-kernel-crash-dump-file).

### Use function keys in serial console

You can use function keys with the serial console in Windows VMs. The F8 key in the serial console dropdown makes it easy to enter the Advanced Boot Settings menu, but the serial console works with all other function keys. Depending on the computer you're using, you might need to press **Fn** + **F1** (or F2, F3, and so on) on your keyboard.

### Use WSL in serial console

The Windows Subsystem for Linux (WSL) is available for Windows Server 2019 or later. You can enable WSL for use within the serial console if you're running Windows Server 2019 or later. This feature is useful if you're familiar with Linux commands. For instructions to enable WSL for Windows Server, see the [Installation guide](/windows/wsl/install-on-server).

### Restart your Windows VM or virtual machine scale set instance within Serial Console

You can restart your VM from the serial console. Open the **Restart VM** menu in the toolbar and select **Restart VM**. This action restarts your VM. You see a notification in the Azure portal about the restart.

This feature is useful when you want to access the boot menu without leaving the serial console.

:::image type="content" source="media/serial-console-windows/restart-button-windows.png" alt-text="Screenshot of the Restart VM menu in the Serial Console toolbar, with Restart VM and Reset VM (Hard) options." lightbox="media/serial-console-windows/restart-button-windows.png":::

## Disable the Serial Console

By default, all subscriptions have serial console access enabled. You can disable the serial console at either the subscription level or the VM or virtual machine scale set level. For detailed instructions, see [Enable and disable the Azure Serial Console](./serial-console-enable-disable.md).

## Serial Console security

### Use Serial Console with custom boot diagnostics storage account firewall enabled

> [!IMPORTANT]
> In the current serial console operation, the web socket opens to an endpoint like `<region>.gateway.serialconsole.azure.com`. Ensure the endpoint `serialconsole.azure.com` is allowed for browser clients in your organization. In the US Government (Fairfax) cloud, the endpoint suffix is `serialconsole.azure.us`.

#### Azure public cloud

Serial Console no longer accesses the boot diagnostics storage account to establish a connection. The following IP addresses were previously required as firewall exceptions for custom boot diagnostics storage accounts. If you added any of these entries solely for Serial Console, you can remove them. This change has no impact on serial logs or screenshots.

| Geography | Regions | IP addresses no longer required |
|---|---|---|
| Asia | Asia East, Asia Southeast | 4.145.74.168, 20.195.85.180, 20.195.85.181, 20.205.68.106, 20.205.68.107, 20.205.69.28, 23.97.88.117, 23.98.106.151 |
| Australia | Australia Central, Australia Central 2, Australia East, Australia Southeast | 4.198.45.55, 4.200.251.224, 20.37.198.141, 20.167.131.228, 20.53.52.250, 20.53.53.224, 20.53.55.174, 20.70.222.112, 20.70.222.113, 68.218.123.133 |
| Brazil | Brazil South, Brazil Southeast | 20.206.0.192, 20.206.0.193, 20.206.0.194, 20.226.211.157, 108.140.5.172, 191.234.136.63, 191.238.77.232, 191.238.77.233 |
| Canada | Canada Central, Canada East | 20.175.7.183, 20.48.201.78, 20.48.201.79, 20.220.7.246, 52.139.106.74, 52.139.106.75, 52.228.86.177, 52.242.40.90 |
| Canary (EUAP) | US Central EUAP, US East 2 EUAP | 20.45.242.18, 20.45.242.19, 20.45.242.20, 20.47.232.186, 20.47.232.187, 20.51.21.252, 68.220.123.194, 168.61.232.59 |
| Europe | Europe North, Europe West | 4.210.131.60, 20.105.209.72, 20.105.209.73, 40.113.178.49, 52.146.137.65, 52.146.139.220, 52.146.139.221, 98.71.107.78 |
| France | France Central, France South | 20.111.0.244, 40.80.103.247, 51.138.215.126, 51.138.215.127, 52.136.191.8, 52.136.191.9, 52.136.191.10, 98.66.128.35 |
| Germany | Germany North, Germany West Central | 20.52.94.114, 20.52.94.115, 20.52.95.48, 20.113.251.155, 51.116.75.88, 51.116.75.89, 51.116.75.90, 98.67.183.186 |
| India | India Central, India South, India West, India South Central | 4.187.107.68, 20.192.47.134, 20.192.47.135, 20.192.152.150, 20.192.152.151, 20.192.153.104, 20.192.168.150, 20.207.175.96, 52.172.82.199, 57.159.151.112, 57.159.151.113, 98.70.20.180, 172.198.95.140, 172.198.95.141, 172.198.107.56, 172.198.107.57 |
| Japan | Japan East, Japan West | 20.18.7.188, 20.43.70.205, 20.89.12.192, 20.89.12.193, 20.189.194.100, 20.189.228.222, 20.189.228.223, 20.210.144.254 |
| Korea | Korea Central, Korea South | 20.200.166.136, 20.200.194.238, 20.200.194.239, 20.200.196.96, 20.214.133.81, 52.147.119.28, 52.147.119.29, 52.147.119.30 |
| Norway | Norway East, Norway West | 20.100.1.154, 20.100.1.155, 20.100.1.184, 20.100.21.182, 51.13.138.76, 51.13.138.77, 51.13.138.78, 51.120.183.54 |
| South Africa | South Africa North, South Africa West | 20.87.80.28, 20.87.86.207, 40.117.27.221, 102.37.86.192, 102.37.86.193, 102.37.86.194, 102.37.166.222, 102.37.166.223 |
| Sweden | Sweden Central, Sweden South | 20.91.100.236, 51.12.22.174, 51.12.22.175, 51.12.22.204, 51.12.72.222, 51.12.72.223, 51.12.73.92, 172.160.216.6 |
| Switzerland | Switzerland North, Switzerland West | 20.199.207.188, 20.208.4.98, 20.208.4.99, 20.208.4.120, 20.208.149.229, 51.107.251.190, 51.107.251.191, 51.107.255.176 |
| UAE | UAE Central, UAE North | 20.38.141.5, 20.45.95.64, 20.45.95.65, 20.45.95.66, 20.203.93.198, 20.233.132.205, 40.120.87.50, 40.120.87.51 |
| United Kingdom | UK South, UK West | 20.58.68.62, 20.58.68.63, 20.90.32.180, 20.90.132.144, 20.90.132.145, 51.104.30.169, 172.187.0.26, 172.187.65.53 |
| United States | US Central, US East, US East 2, US East 2 EUAP, US North, US South, US West, US West 2, US West 3 | 4.149.249.197, 4.150.239.210, 20.14.127.175, 20.40.200.175, 20.45.242.18, 20.45.242.19, 20.45.242.20, 20.47.232.186, 20.51.21.252, 20.69.5.160, 20.69.5.161, 20.69.5.162, 20.83.222.100, 20.83.222.101, 20.83.222.102, 20.98.146.84, 20.98.146.85, 20.98.194.64, 20.98.194.65, 20.98.194.66, 20.168.188.34, 20.241.116.153, 48.221.131.36, 52.159.214.194, 57.152.124.244, 57.167.185.233, 68.220.123.194, 74.249.127.175, 74.249.142.218, 130.213.49.7, 134.138.85.69, 135.222.48.114, 157.55.93.0, 168.61.232.59, 172.182.191.87, 172.183.234.204, 172.185.110.6, 172.191.219.35 |

#### Azure Government and Azure China

Serial Console still accesses the boot diagnostics storage account to connect in these clouds. If your custom storage account has a firewall, [add IP network rules](/azure/storage/common/storage-network-security?tabs=azure-portal#managing-ip-network-rules) for the Serial Console service IP addresses for the VM's cloud.

| Geography | Regions | IP addresses to allow |
|---|---|---|
| China | China North 3, China East 3 | 163.228.102.122, 163.228.102.123, 52.131.192.182, 52.131.192.183, 159.27.255.76, 159.27.253.236, 163.228.102.122, 163.228.102.123, 52.131.192.182, 52.131.192.183 |
| USGov | All US Government Cloud regions | 20.140.104.48, 20.140.105.3, 20.140.144.58, 20.140.144.59, 20.140.147.168, 20.140.53.121, 20.141.10.130, 20.141.10.131, 20.141.13.121, 20.141.15.104, 52.127.55.131, 52.235.252.252, 52.235.252.253, 52.243.247.124, 52.245.155.139, 52.245.156.185, 62.10.84.240 |

> [!NOTE]
> Serial Console can't connect in Azure Government or Azure China if the custom boot diagnostics storage account has a read-only lock. If the storage firewall blocks a connection by using [az serial-console](/cli/azure/serial-console), try connecting from the Azure portal.

### Access security

You can access the serial console only if you have an access role of [Virtual Machine Contributor](/azure/role-based-access-control/built-in-roles#virtual-machine-contributor) or higher for the virtual machine. If your Microsoft Entra tenant requires multifactor authentication (MFA), you also need MFA to access the serial console because the serial console's access is through the [Azure portal](https://portal.azure.com).

### Channel security

TLS 1.2 or a later version encrypts all data that's sent back and forth.

### Data storage and encryption

Azure Serial Console doesn't review, inspect, or store any data that's transmitted in and out of the virtual machine serial port. Therefore, there's no data to encrypt at rest.

To ensure that any in-memory data that virtual machines running Azure Serial Console page to disks is encrypted, use the [host-based encryption](/azure/virtual-machines/disk-encryption#encryption-at-host---end-to-end-encryption-for-your-vm-data). The host-based encryption is enabled by default for all Azure Serial Console connections.

### Data residency

The Azure portal or [Azure CLI](/cli/azure/serial-console) act as remote terminals to the virtual machine serial port. Because these terminals can't directly connect to the servers that host the virtual machine over the network, the service uses an intermediate service gateway to proxy the terminal traffic. Azure Serial Console doesn't store or process this customer data. The intermediate service gateway that transfers the data resides in the geography of the virtual machine.

### Audit logs

The [boot diagnostics](./boot-diagnostics.md) logs of the virtual machine currently log all access to the serial console. The Azure virtual machine administrator owns and controls access to these logs.

> [!CAUTION]
> The logs don't include access passwords for the console. However, if commands that you run in the console contain or output passwords, secrets, user names, or any other form of personally identifiable information (PII), the logs include those values. The logs include these values along with all other visible text as part of the implementation of the serial console's scroll back function. These logs are circular and only individuals with read permissions to the diagnostics storage account can access them. However, to protect secrets and PII, use Remote Desktop.

### Concurrent usage

If a user is connected to the serial console and another user successfully requests access to that same virtual machine, the first user is disconnected and the second user connects to the same session.

> [!CAUTION]
> This behavior means that a user who's disconnected isn't logged out. The ability to enforce a logout upon disconnect (by using SIGHUP or similar mechanism) is still in the roadmap. For Windows, SAC enables an automatic timeout; for Linux, you can configure the terminal timeout setting.

## Accessibility

Accessibility is a key focus for the Azure serial console. To that end, the Azure team ensured that the serial console is accessible for people with vision impairment, or who are hard of hearing, as well as people who might not be able to use a mouse.

### Keyboard navigation

Use the **Tab** key on your keyboard to navigate in the serial console interface from the Azure portal. Your location is highlighted on screen. To leave the focus of the serial console window, press **Ctrl**+**F6** on your keyboard.

### Use the serial console with a screen reader

The serial console has screen reader support built in. When you turn on a screen reader, it reads the alt text for the currently selected button aloud as you navigate around.

## Common scenarios for accessing the serial console

The following table lists common scenarios where you might need to access the serial console and the corresponding actions to take.

Scenario          | Actions in the serial console
:------------------|:-----------------------------------------
Incorrect firewall rules | Access Serial Console and fix Windows Firewall rules.
Filesystem corruption/check | Access the serial console and recover the filesystem.
RDP configuration issues | Access the serial console and change the settings. For more information, see the [RDP documentation](/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access).
Network lock down system | Access the serial console from the Azure portal to manage the system. Some network commands are listed in [Windows commands: CMD and PowerShell](serial-console-cmd-ps-commands.md).
Interacting with bootloader | Access BCD through the serial console. For information, see [Enable the Windows boot menu in the serial console](#enable-the-windows-boot-menu-in-the-serial-console).

## Known issues

We're aware of some issues with the serial console and the VM's operating system. Here's a list of these issues and steps for mitigation for Windows VMs. These issues and mitigations apply for both VMs and virtual machine scale set instances. If these don't match the error you're seeing, see the common serial console service errors at [Common Serial Console errors](./serial-console-errors.md).

The following table lists known issues with the serial console on Windows VMs and their corresponding mitigations.

Issue                             |   Mitigation
:---------------------------------|:--------------------------------------------|
Pressing **Enter** after the connection banner doesn't display a sign-in prompt. |This error can occur if you're running a custom VM, hardened appliance, or boot config that causes Windows to fail to properly connect to the serial port. This error also occurs if you're running a Windows 10 VM, because only Windows Server VMs are configured to have EMS enabled.
Only health information shows when connecting to a Windows VM| This error occurs if the Special Administration Console isn't enabled for your Windows image. See [Enable the serial console in custom or older images](#enable-the-serial-console-in-custom-or-older-images) for instructions on how to manually enable SAC on your Windows VM.
SAC doesn't take up the entire Serial Console area in the browser | This is a known issue with Windows and the terminal emulator. Microsoft is tracking this issue with both teams but for now there's no mitigation.
Unable to type at SAC prompt if kernel debugging is enabled. | RDP to VM and run `bcdedit /debug {current} off` from an elevated command prompt. If you can't RDP, you can instead attach the OS disk to another Azure VM and modify it while attached as a data disk by running `bcdedit /store <drive letter of data disk>:\boot\bcd /debug <identifier> off`, then swapping the disk back.
Pasting into PowerShell in SAC results in a third character if the original content had a repeating character. | For a workaround, run `Remove-Module PSReadLine` to unload the PSReadLine module from the current session. This action doesn't delete or uninstall the module.
Some keyboard inputs produce strange SAC output (for example, **[A**, **[3~**). | [VT100](/windows/console/console-virtual-terminal-sequences) escape sequences aren't supported by the SAC prompt.
Pasting long strings doesn't work. | The serial console limits the length of strings pasted into the terminal to 2,048 characters to prevent overloading the serial port bandwidth.

## Frequently asked questions

**Q. How can I send feedback?**

A. Provide feedback by creating a GitHub issue at <https://aka.ms/serialconsolefeedback>. Alternatively (less preferred), send feedback via azserialhelp@microsoft.com or in the virtual machine category of <https://feedback.azure.com>.

**Q. Does the serial console support copy and paste?**

A. Yes. Use **Ctrl**+**C** and **Ctrl**+**V** to copy and paste into the terminal.

**Q. Who can enable or disable the serial console for my subscription?**

A. To enable or disable the serial console at a subscription-wide level, you must have write permissions to the subscription. Roles that have write permission include administrator or owner roles. Custom roles can also have write permissions.

**Q. Who can access the serial console for my VM?**

A. You must have the Virtual Machine Contributor role or higher for a VM to access the VM's serial console.

**Q. My serial console isn't displaying anything. What do I do?**

A. Your image is likely misconfigured for serial console access. For information about configuring your image to enable the serial console, see [Enable the serial console in custom or older images](#enable-the-serial-console-in-custom-or-older-images).

**Q. Is the serial console available for virtual machine scale sets?**

A. Yes, it is! See [Get started with Serial Console](serial-console-overview.md#get-started-with-serial-console).

## References

- For an in-depth guide to CMD and PowerShell commands you can use in the Windows SAC, see [Windows commands: CMD and PowerShell](serial-console-cmd-ps-commands.md).
- The serial console is also available for [Linux](../linux/serial-console-linux.md) VMs.
- Learn more about [boot diagnostics](boot-diagnostics.md).