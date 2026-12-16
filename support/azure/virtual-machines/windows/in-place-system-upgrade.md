---
title: Perform in-place upgrade for supported VMs running Windows in Azure (Windows client)
description: Learn how to run an in-place upgrade on Windows client VMs in Azure, recover from a failed upgrade, and repair Windows 11. Follow the steps to upgrade now.
ms.date: 12/07/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: joscon, scotro, ericor, azurevmcptcic, maulikshah, yogitagohel, v-weizhu
ms.service: azure-virtual-machines
ms.collection: windows
ms.custom: 
   - sap:Windows Update, Guest Patching and OS Upgrades
   - sap:Windows Update and OS Upgrades
ai-usage: ai-assisted
---
# Perform an in-place upgrade for Windows client VMs in Azure

**Applies to:** :heavy_check_mark: Windows VMs

_Original product version:_ &nbsp; Windows 10, version 1803, all editions, Windows 10, version 1709, all editions, Virtual Machine running Windows, Windows 10, Windows 8.1, Windows 7 Enterprise  
_Original KB number:_ &nbsp; 4014997

## Summary

This article explains how to perform an in-place upgrade of supported Windows 10 and Windows 11 Azure Virtual Machines (VMs). It also describes how to recover from a failed upgrade and provides workarounds for VMs that don't support in-place upgrades.

## Scenarios

The following table helps you find the guidance that matches your scenario.

| My situation | Go to |
|---|---|
| I have a Windows 10 or Windows 11 single-session VM and want to apply a feature update. | See [In-place system upgrade process](#in-place-system-upgrade-process-for-a-windows-10-or-windows-11-vm). |
| Windows Update keeps failing on my Windows 11 VM and I want to repair Windows without changing the version. | See [Repair the current version of Windows 11 ("Reinstall now")](#repair-the-current-version-of-windows-11-reinstall-now). |
| My in-place upgrade failed or the VM won't start. | See [What to do if the upgrade fails](#what-to-do-if-the-upgrade-fails). |
| I have an Azure Virtual Desktop session host (any type). | See [Azure Virtual Desktop session host upgrade guidance](#azure-virtual-desktop-session-host-upgrade-guidance). |
| My VM or session host isn't supported for in-place upgrade. | See [Workaround when in-place upgrade isn't supported](#workaround-when-in-place-upgrade-isnt-supported). |
| I'm not sure what Windows SKU my VM runs. | Run `winver` on the VM. If the result includes **multi-session**, go to the Azure Virtual Desktop guidance previously mentioned in this table. |

> [!NOTE]  
> **Looking for Windows Server?**  
> For Azure VMs running Windows Server, see [In-place upgrade for supported Windows Server VMs](/azure/virtual-machines/windows-in-place-upgrade).

> [!CAUTION]
> Following the process in this article causes a disconnection between the data plane and the [control plane](/azure/architecture/guide/multitenant/considerations/control-planes#responsibilities-of-a-control-plane) of the VM. Azure capabilities like [Auto guest patching](/azure/virtual-machines/automatic-vm-guest-patching#how-does-automatic-vm-guest-patching-work), [Auto OS image upgrades](/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade), [Hotpatching](/windows-server/get-started/hotpatch?toc=%2Fazure%2Fvirtual-machines%2Ftoc.json#supported-updates), and [Azure Update Manager](/azure/update-manager/overview) aren't available. To use these features, create a new VM by using your preferred operating system instead of performing an in-place upgrade.

[!INCLUDE [Azure VM Windows Update / Windows OS Upgrade Diagnostic Tools](~/includes/azure/virtual-machines-runcmd-wu-tools.md)]

## In-place upgrade methods for Windows client VMs

The term *in-place upgrade* refers to updating the Windows operating system version on an existing VM while retaining user data, applications, and settings. In-place upgrades can be performed through the following methods:

- **ISO-based upgrade** — Mounting a Windows installation ISO and running `setup.exe /auto upgrade`.
- **Windows Update via Settings app** — Using **Settings** > **Windows Update** to install a feature update.
- **Windows Server Update Services (WSUS)** — Deploying feature updates through WSUS to managed VMs.

> [!IMPORTANT]
> An in-place upgrade that changes the Windows version (for example, Windows 10 to Windows 11) is an *OS version upgrade*. An in-place upgrade that updates to a newer feature release of the same version (for example, Windows 11 24H2 to 25H2) is a *feature update*. These scenarios have different supportability depending on the VM type and Azure Virtual Desktop configuration. For more information, see [Azure Virtual Desktop in-place upgrade support matrix](#azure-virtual-desktop-in-place-upgrade-support-matrix).

## Symptoms

Consider the following scenario:

- You have a VM that's running Windows in a Microsoft Azure environment.
- You run an in-place upgrade of the VM to a newer version of the operating system.

In this scenario, the upgrade may fail or become blocked and require direct console access.

## Cause

In-place system upgrades are supported for specific versions of Azure Windows VMs. Microsoft is working to broaden support of in-place system upgrade (as a feature update) to other versions soon.

### Windows versions supported for in-place system upgrades

The following Windows versions are supported for in-place system upgrades:

- Windows 10 single-session, all editions, all versions.
- Windows 11 single-session, all editions, feature updates within Windows 11 (for example, 24H2 to 25H2), when the VM meets the [Windows 11 virtual machine requirements](/windows/whats-new/windows-11-requirements#virtual-machine-support).

> [!NOTE]
> - You can't do an in-place upgrade from a single-session SKU of Windows to a multi-session SKU. For more information, see [Can I upgrade a Windows VM to Windows Enterprise multi-session?](/azure/virtual-desktop/windows-multisession-faq#can-i-upgrade-a-windows-vm-to-windows-enterprise-multi-session).
> - When migrating from Windows 10 to Windows 11, follow best practices by deploying new VMs. This approach avoids potential compatibility issues and ensures an optimized configuration. The VM must meet the [hardware requirements for Windows 11](/windows/whats-new/windows-11-requirements#virtual-machine-support).

### Windows versions that don't support in-place system upgrades

The following Windows versions and scenarios aren't supported for in-place system upgrades:

- Windows 10 and 11 multi-session (all versions) — commonly used as Azure Virtual Desktop session hosts.
- Windows 10 and 11 single-session up to Windows 10 and 11 multi-session (cross-SKU).
- Windows 8.1.
- Windows 7 Enterprise.

> [!IMPORTANT]
> **Azure Virtual Desktop session hosts** - In-place upgrade supportability depends on the session host type, Windows SKU, and upgrade scenario. See the following support matrix and [Azure Virtual Desktop session host upgrade guidance](#azure-virtual-desktop-session-host-upgrade-guidance) for details.

### Azure Virtual Desktop in-place upgrade support matrix

The following table shows in-place upgrade supportability for Azure Virtual Desktop session hosts and standard Azure VMs. Supportability for Azure Virtual Desktop session hosts depends on the upgrade method. The Azure Virtual Desktop guidance in this article follows [Windows update management methodologies for session hosts](/azure/virtual-desktop/windows-update-management-methodologies-session-hosts) as of October 2026.

> [!NOTE]
> ISO-based in-place upgrades aren't supported on Azure Virtual Desktop multi-session because Microsoft doesn't provide an ISO for it.  
> For the supportability of each method, see the table after the matrix.

**Summary** - This article separates two kinds of in-place upgrade:

- **OS version upgrades** (for example, Windows 10 to Windows 11) aren't supported on any session host type or standard Azure VM. Deploy new VMs from an image of the target version instead.
- **Feature updates** within the same Windows version are supported. For single-session (personal) hosts, Windows Update is the recommended method. Setup.exe or an ISO isn't recommended.

| Upgrade scenario | Azure Virtual Desktop single-session (personal) | Azure Virtual Desktop multi-session (pooled) | Azure VM (non-Azure Virtual Desktop) | Recommendation |
|---|---|---|---|---|
| **Windows 10 feature update** (for example, 21H2 to 22H2) | Supported | Not recommended | Supported | Azure Virtual Desktop single-session: Windows Update. Azure Virtual Desktop multi-session: image-based replacement, such as session host update |
| **Windows 10 to Windows 11** (OS version upgrade) | Not supported | Not supported | Not supported | Deploy new VMs with the target OS |
| **Windows 11 feature update** (for example, 24H2 to 25H2) | Supported | Not recommended | Supported | Azure Virtual Desktop single-session: Windows Update. Azure Virtual Desktop multi-session: image-based replacement, such as session host update |

The following table shows the Azure Virtual Desktop guidance for feature updates by method. The columns are Windows client Enterprise (single-session) and Windows client multi-session.

| Feature update method | Azure Virtual Desktop single-session | Azure Virtual Desktop multi-session |
|---|---|---|
| Windows Update (Settings app) | Recommended | Not recommended |
| WSUS | Not supported | Not recommended |
| ISO (`Setup.exe`) | Not recommended | Not supported |

For multi-session hosts, don't use an in-place method. Use image-based replacement instead, such as [session host update](/azure/virtual-desktop/session-host-update). Session host update deploys new session hosts from an updated image, so it isn't an in-place upgrade.

For OS version upgrades, such as Windows 10 to Windows 11, no in-place method is supported. Deploy new VMs from a new image instead.

> [!IMPORTANT]
> **The VM SKU and configuration must meet Windows 11 hardware requirements.** Even for upgrade scenarios marked **Supported** in the preceding matrix, the VM must meet the [Windows 11 virtual machine requirements](/windows/whats-new/windows-11-requirements#virtual-machine-support). That includes **Generation 2**, **Trusted Launch with vTPM** (virtual Trusted Platform Module (TPM) 2.0) enabled, **Secure Boot**, and a supported virtual CPU. A common cause of failed or unsupported in-place upgrades is a Generation 1 VM or a Generation 2 VM without Trusted Launch or vTPM enabled. Verify the VM meets these requirements before you attempt any in-place upgrade. VMs that don't meet the requirements aren't eligible for Windows 11 feature updates or OS version upgrades, regardless of the support matrix.

> [!NOTE]
> - For WSUS-distributed feature updates, publish the correct feature updates to WSUS. Make sure the target VMs meet the hardware requirements in the preceding callout.
> - **Windows 10 to Windows 11** - Not supported for any session host type or standard Azure VM as an in-place upgrade. Deploy new VMs with the target Windows version instead.
> - **Windows 11 feature updates (for example, 24H2 to 25H2)** - Supported for single-session (personal) hosts and standard Azure VMs, provided the VM meets Windows 11 hardware requirements. For multi-session (pooled) hosts, Windows Update and WSUS aren't recommended and ISO isn't supported. Use image-based replacement, such as session host update, instead.

> [!WARNING]
> **Windows Update may offer the Windows 10 → Windows 11 upgrade even though this scenario isn't supported.** The Windows Update Feature Update ring can offer a Windows 10 to Windows 11 upgrade on Azure VMs and Azure Virtual Desktop session hosts. It does this even though the preceding matrix classifies the path as **Not supported**. If you see this upgrade offered in Windows Update settings or through WSUS, don't start it on an Azure VM or Azure Virtual Desktop session host. Microsoft doesn't support this path. If you attempt it and it fails or leaves the VM in an unsupported state, you might need to redeploy the VM or the Azure Virtual Desktop environment.

> [!CAUTION]
> For pooled (multi-session) session hosts, we recommend image-based servicing. That means deploying new session hosts from an updated image instead of upgrading existing hosts in place. For personal (single-session) hosts, Windows Update is the recommended feature update method. Continuing to use an existing Azure Virtual Desktop environment after an in-place upgrade carries risk of failed upgrades, broken session host registration, and loss of FSLogix profile connectivity. If issues occur after an in-place upgrade on an Azure Virtual Desktop session host, the resolution may require deleting and redeploying the Azure Virtual Desktop environment.

> [!NOTE]
> **What "Supported" means for Azure Virtual Desktop session hosts** - **Supported** in the preceding matrix means Microsoft acknowledges this upgrade path as technically valid. It doesn't guarantee a successful outcome or that Microsoft support will resolve issues without redeployment. An in-place upgrade can fail on an Azure Virtual Desktop session host even in a supported scenario. Microsoft support might then require you to redeploy the session host or the Azure Virtual Desktop environment.

## In-place system upgrade process for a Windows 10 or Windows 11 VM

This process takes 45-60 minutes to complete and restarts the VM.

### Prerequisites

Verify all of the following before you start. If any prerequisite isn't met, don't proceed. Use the [workaround](#workaround-when-in-place-upgrade-isnt-supported) or image-based replacement instead.

- The VM runs a supported Windows version (see [Windows versions supported for in-place system upgrades](#windows-versions-supported-for-in-place-system-upgrades)).
- The VM doesn't use an [Ephemeral OS Disk](/azure/virtual-machines/ephemeral-os-disks). Ephemeral OS disks aren't supported.
- The VM has at least **two GB of RAM** and **12 GB of free disk space** on the system disk.
- For Windows 11 feature updates, the VM meets the [Windows 11 virtual machine requirements](/windows/whats-new/windows-11-requirements#virtual-machine-support): Generation 2, Trusted Launch with vTPM 2.0 enabled, and Secure Boot.
- You have a verified backup. Follow step 4 in the following guidance before proceeding.

### Steps

Follow these steps to perform an in-place system upgrade on a Windows 10 or Windows 11 VM:

1. To validate the OS upgrade path and check for any known issues, run the [Azure Virtual Machine (VM) Windows OS Upgrade Assessment Tool](windows-vm-osupgradeassessment-tool.md). The tool reports the VM's upgrade eligibility. If it reports the VM isn't eligible, stop and use the [workaround](#workaround-when-in-place-upgrade-isnt-supported) instead.
1. To confirm that the VM can run the upgrade, verify that it doesn't use [Ephemeral OS Disk](/azure/virtual-machines/ephemeral-os-disks). This feature isn't currently supported.
1. To make sure the upgrade has room to run, verify that the VM has at least two GB of RAM. Also verify that it has 12 GB of free disk space on the system disk.
1. To prevent data loss, back up the VM by using [Azure Backup](/azure/backup/). You can also use a third-party backup solution from [Azure Marketplace Backup & Recovery](https://azuremarketplace.microsoft.com/marketplace/apps?search=Backup%20%26%20Recovery&page=1).
1. To check that the backup worked, turn off the original VM. Then verify that you can restore a new VM from the backup and that all applications run correctly.

   > [!NOTE]  
   > You can use either the original VM or the restored VM as a source for an in-place system upgrade. The VMs can't run simultaneously unless you change one VM's system name and IP address to avoid conflicts.
  
1. To start Windows Update, connect to the VM:
   - **Windows 10:** go to **Settings** > **Update & Security** > **Windows Update**.
   - **Windows 11:** go to **Settings** > **Windows Update**.
1. To check for available feature updates, select **Check for updates** in Windows Update.
1. When the Feature Update item appears, select **Download and install now**. The update downloads and installs, keeps your user settings and data, and restarts the VM automatically.

#### Validate the upgrade

Follow these steps:

1. Run `winver` on the VM and check that the version and build match the feature update you installed.
1. In **Settings** > **Windows Update** > **Update history**, check that the feature update shows as **Successfully installed**.
1. Check that your applications start and that you can still connect to the VM by using Remote Desktop Protocol (RDP) from outside the VM's subnet.

If any check fails, go to [What to do if the upgrade fails](#what-to-do-if-the-upgrade-fails).

If you have general questions about this procedure, post them to [Microsoft Q&A](/answers/topics/azure-virtual-machines.html). Add the `azure-virtual-machines` tag to your questions.

### What to do if the upgrade fails

If the upgrade fails or the VM becomes unresponsive during the process, follow these steps:

1. **Check the Windows Setup logs.** Connect to the VM by using the Azure Serial Console, or attach the OS disk to a rescue VM if the VM doesn't boot. Review `C:\$WINDOWS.~BT\Sources\Panther\setuperr.log` and `setupact.log` for the failure reason.
1. **Match the error code to a cause.** See the following table for common error codes, their causes, and recommended actions.

   | Error code | Cause | Action |
   |---|---|---|
   | `0xC1900101` | Driver or hardware compatibility failure — the most common failure on Azure VMs. | Update or remove incompatible drivers and apps flagged in `setuperr.log`. Run the [Azure VM Windows OS Upgrade Assessment Tool](windows-vm-osupgradeassessment-tool.md). **If the target is Windows 11**, also verify the VM meets Windows 11 hardware requirements (Generation 2, Trusted Launch, vTPM 2.0, Secure Boot); a Generation 1 VM or one without Trusted Launch can't be upgraded to Windows 11 in place — use image-based replacement. |
   | `0x8007002C-0x4001E` | Installation failed in SAFE_OS phase — typically insufficient disk space or a corrupted update cache. | Free at least 12 GB on the system disk. Clear the Windows Update cache (`net stop wuauserv` → delete `C:\Windows\SoftwareDistribution\Download` → `net start wuauserv`) and retry. |
   | `0x80070005` | Access denied — often caused by security software or disk permission issues blocking setup. | Temporarily disable third-party security software and retry. If the error persists, check disk permissions on the system drive and review the setup log for the specific file that was denied. |

1. **If the VM doesn't boot after a failed upgrade** - Use the [Azure Serial Console](/azure/virtual-machines/troubleshooting/serial-console-overview) to diagnose the boot state. If you can't recover the VM, restore from the backup you created in step 4.
1. **If you can't recover the VM** - Restore the VM from the backup you created in step 4. Then use image-based replacement or the [workaround](#workaround-when-in-place-upgrade-isnt-supported) instead of retrying the in-place upgrade.

After you apply a fix, retry the upgrade. Then run the checks in [Validate the upgrade](#validate-the-upgrade) again. The upgrade is fixed when `winver` shows the new version and the VM accepts RDP connections.

> [!WARNING]
> Replacing a pooled Azure Virtual Desktop session host from an updated image removes the old VM and any data that exists only on its disks. Before you replace a session host, back up anything that you need from its disks. See [Session host update](/azure/virtual-desktop/session-host-update). Personal (single-session) session hosts follow the preceding steps for standard Azure VMs.

If you can't resolve the issue by using the steps in this article, [contact Azure Support](https://azure.microsoft.com/support/create-ticket/).

## Repair the current version of Windows 11 ("Reinstall now")

If Windows Update fails because system files or components are damaged, Windows 11 can reinstall the same version of Windows that's already on the VM. This repair keeps your apps, files, and settings. It doesn't change the Windows version, so it isn't an in-place upgrade. For the full procedure, see [Fix issues by reinstalling the current version of Windows](https://support.microsoft.com/windows/fix-issues-by-reinstalling-the-current-version-of-windows-497ac6da-7cac-4641-82a5-f50398d879a0).

### Before you start

The following considerations apply before you start the repair:

- **Availability** - The option appears only on Windows 11 with the 2022 annual update or later, with the February 2024 optional update or a later update installed. It isn't available on Windows 10, and it isn't available on Windows Server. For Windows Server, see [Troubleshoot Windows Update errors that require in-place upgrades for Azure VMs](windows-update-errors-requiring-in-place-upgrade.md). As of September 2026, the Windows Update platform team supports this repair on Windows 11 VMs in Azure that get updates from Windows Update.
- **Managed VMs** - Windows hides the option on VMs whose updates are managed. It hides the option if the VM is enrolled in Windows Autopatch, uses the Windows Update for Business deployment service, or points to WSUS. It also hides the option if update deferral, target-release-version, or "remove access to Windows Update" policies are set by Group Policy or mobile device management (MDM). Many Azure VMs are managed this way. If you don't see the option, check with whoever manages updates for the VM before you change policy.
- **Azure Virtual Desktop** - Don't run this repair on multi-session (pooled) session hosts. Replace the session host from your image instead. See [Azure Virtual Desktop session host upgrade guidance](#azure-virtual-desktop-session-host-upgrade-guidance).
- **Back up first** - Back up the VM with [Azure Backup](/azure/backup/) or a snapshot of the OS disk, and verify that you can restore it. There's no physical console on an Azure VM. If the repair leaves the VM unable to boot, restoring the backup is the recovery path.
- **Stay connected** - Keep the VM running and connected to the internet until the repair finishes. Don't stop, deallocate, or resize the VM during the repair.

### Run the repair

Follow these steps:

1. Connect to the VM and go to **Settings** > **System** > **Recovery**.
1. Under **Fix problems using Windows Update**, select **Reinstall now**.
1. Choose whether to let the VM restart automatically 15 minutes after the installation finishes, then select **OK**.
1. Windows Update downloads and installs a repair version of the last update that installed successfully. When it finishes, restart the VM if you didn't choose an automatic restart.

Windows Update might also recommend this repair. It shows the message "Reinstall your current version of Windows to repair system files and components." Select **Reinstall now** there to start the same repair.

### Confirm the repair worked

Follow these steps:

1. Run `winver` and check that the version is the same as before the repair. A repair doesn't change the Windows version.
1. In **Settings** > **Windows Update**, select **Check for updates**, and install the update that was failing before. It should now install.
1. At an elevated command prompt, run `DISM /Online /Cleanup-Image /ScanHealth`. Deployment Image Servicing and Management (DISM) should report that no component store corruption was detected.

If the update still fails, go to the next section.

### If the repair fails or the VM doesn't come back

The following guidance helps you recover the VM if the repair fails or the VM doesn't come back online:

- **The VM doesn't respond to RDP after the restart** - wait at least 30 minutes, then check **Boot diagnostics** in the [Azure portal](https://portal.azure.com) to see whether Windows is still installing. The repair is done when RDP connects again.
- **The VM is stuck or doesn't boot** - Use the [Azure Serial Console](/azure/virtual-machines/troubleshooting/serial-console-overview) to see the boot state. For startup failures, see [Troubleshoot Windows VM boot errors](boot-error-troubleshoot-windows.md). The VM is recovered when Windows reaches the sign-in screen.
- **The repair finished but Windows Update still fails** - Run the [Azure VM Windows Update Error Detection Tool](windows-vm-ipu-tool.md). If it reports servicing-stack corruption, you might need an in-place upgrade from installation media. The tool reports no errors when the problem is fixed.
- **You can't recover the VM** - Restore it from the backup you took before starting. If you still can't resolve the issue, [contact Azure Support](https://azure.microsoft.com/support/create-ticket/).

## Workaround when in-place upgrade isn't supported

If your VM or Azure Virtual Desktop session host isn't supported for in-place upgrade, use image-based replacement. For Azure Virtual Desktop, see [Recommended approach: Image-based replacement for Azure Virtual Desktop](#recommended-approach-image-based-replacement-for-azure-virtual-desktop). If you can't replace the VM from an image, you can upgrade a local virtual hard disk (VHD) copy and re-upload it to Azure.

> [!WARNING]
> **The following workaround is destructive.** Uploading a new VHD replaces the existing OS disk. Data on the VM that isn't backed up will be lost. Complete the backup step before proceeding. If backup fails or you can't verify the restore, don't proceed.

To prevent data loss, back up the Windows 10 VM by using [Azure Backup](/azure/backup/). Or, use a third-party backup solution from [Azure Marketplace Backup & Recovery](https://azuremarketplace.microsoft.com/marketplace/apps?search=Backup%20%26%20Recovery&page=1).

### Download and upgrade the VHD

The following steps guide you through downloading the VHD, performing an in-place upgrade locally, and then uploading the upgraded VHD back to Azure.

#### Step 1: Do an in-place upgrade in a local Hyper-V VM

Follow these steps:

1. [Download the VHD of the VM](/azure/virtual-machines/windows/download-vhd).
1. Attach the VHD to a local Hyper-V VM.
1. Start the VM.
1. Run the in-place upgrade.

#### Step 2: Upload the VHD to Azure

Follow the steps in [Upload a generalized VHD and use it to create new VMs in Azure](/azure/virtual-machines/windows/upload-generalized-managed) to upload the VHD to Azure and to deploy the VM.

> [!NOTE]  
> When you perform an in-place upgrade on Azure Windows VMs, the VM properties on the Azure portal aren't updated. The changes are reflected only within the OS. This means that the source image information in the VM properties (including the publisher, offer, and plan) remains unchanged. The image that's used to deploy the VM remains the same. Only the OS is upgraded.

## Azure Virtual Desktop session host upgrade guidance

Azure Virtual Desktop session hosts have specific supportability considerations for in-place upgrades. We recommend image-based servicing for pooled (multi-session) Windows client hosts. For personal hosts that run single-session Windows, Windows Update is the recommended feature update method. Pooled Windows Server hosts are patched in place, by using [Azure Update Manager](/azure/update-manager/overview) or [automatic VM guest patching](/azure/virtual-machines/automatic-vm-guest-patching), so replacing them from an image doesn't apply. For more details, see [Windows update management methodologies for session hosts](/azure/virtual-desktop/windows-update-management-methodologies-session-hosts) and the [support matrix](#azure-virtual-desktop-in-place-upgrade-support-matrix).

> [!WARNING]
> Performing an in-place upgrade on an Azure Virtual Desktop session host — even in a supported scenario — carries inherent risk. If the upgrade fails or causes issues, Microsoft support might require you to **delete and redeploy the Azure Virtual Desktop environment** as the resolution path. Customers must fully understand this risk before proceeding.

### Why in-place upgrades are risky for Azure Virtual Desktop 

Attempting an in-place upgrade on Azure Virtual Desktop session hosts can cause the following:

- Broken session host registration with the Azure Virtual Desktop host pool.
- User connection failures.
- Loss of FSLogix profile container connectivity.
- Session host unavailability requiring manual recovery or full redeployment.

### Recommended approach: Image-based replacement for Azure Virtual Desktop

Instead of upgrading the OS on an existing session host, replace session hosts with new VMs built from an updated image. With image-based servicing, user data and local storage on the old session host aren't saved. [Session host update](/azure/virtual-desktop/session-host-update) is the recommended way to do this for pooled Azure Virtual Desktop environments with a session host configuration. When you change the configuration's image, session host update drains, deletes, and replaces the session hosts for you.

If your host pool doesn't have a session host configuration, you need to do this manually by doing the following steps:

1. **Create a new golden image** — Build a new VM image with the target Windows version. Install the required applications, and configure FSLogix and other Azure Virtual Desktop components.
1. **Add new session hosts** — Deploy new session hosts from the updated image into the existing host pool, ensuring they are properly registered and configured.
1. **Drain existing session hosts** — Set existing (old-version) session hosts to drain mode so no new user sessions connect to them, allowing current sessions to complete gracefully.
1. **Remove old session hosts** — After users move to the new session hosts, remove the old VMs from the host pool and deallocate them to free up resources.

For more information, see:

- [Create a golden image in Azure](/azure/virtual-desktop/set-up-golden-image)
- [Host pool management approaches for Azure Virtual Desktop](/azure/virtual-desktop/host-pool-management-approaches)

### WSUS feature updates for Azure Virtual Desktop session hosts

Windows client multi-session session hosts can receive feature updates through WSUS (for example, Windows 11 24H2 to 25H2), but Azure Virtual Desktop doesn't recommend it. WSUS isn't supported for feature updates on single-session Windows client Enterprise hosts. If you use WSUS for multi-session hosts, make sure that:

- The correct feature updates are published to WSUS.
- The VM meets the target OS hardware requirements (for example, [Windows 11 requirements](/windows/whats-new/windows-11-requirements#virtual-machine-support)).

If a WSUS feature update fails, the session host might need redeployment. For production Azure Virtual Desktop environments, use image-based replacement instead of WSUS feature updates.

### Azure Virtual Desktop personal desktop exception

Azure Virtual Desktop personal desktop session hosts with single-session Windows 10 or Windows 11 upgrade in place the same way as standard Azure VMs. For the steps involved, see [In-place system upgrade process for a Windows 10 or Windows 11 VM](#in-place-system-upgrade-process-for-a-windows-10-or-windows-11-vm).

> [!NOTE]
> - Personal desktops that use single-session Windows are eligible for in-place feature updates (for example, Windows 10 21H2 to 22H2, or Windows 11 24H2 to 25H2). Windows Update is the recommended method, and an ISO (`Setup.exe`) upgrade isn't recommended. OS version upgrades (Windows 10 to Windows 11) aren't supported. For more information, see the [Support matrix](#azure-virtual-desktop-in-place-upgrade-support-matrix).
> - Personal desktops that use multi-session Windows aren't eligible for in-place upgrade. Verify the Windows SKU before attempting an upgrade. Run `winver` or check `SystemInfo` on the session host to confirm whether it's single-session or multi-session.
> - For Azure Virtual Desktop personal host pools, see [Can I do an in-place upgrade of a session host's OS?](/azure/virtual-desktop/faq#can-i-do-an-in-place-upgrade-of-a-session-host-s-operating-system).

## References

- [Microsoft server software support for Microsoft Azure virtual machines](https://support.microsoft.com/help/2721672).
- [Windows update management methodologies for session hosts](/azure/virtual-desktop/windows-update-management-methodologies-session-hosts)
- [Session host update](/azure/virtual-desktop/session-host-update)

[!INCLUDE [Third-party contact disclaimer](~/includes/third-party-contact-disclaimer.md)]
