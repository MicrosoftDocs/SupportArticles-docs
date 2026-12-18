---
title: "Windows Update Issues: Frequently Asked Questions"
description: Windows update issues? Find answers to common errors like 0x800F081F and 0x80070005, plus steps to resolve failed updates.
ms.date: 12/18/2026
ms.topic: faq
ai-usage: ai-assisted
manager: dcscontentpm
ms.reviewer: kaushika, cpuckett
ms.collection: highpri
ms.custom:
- sap:Windows Servicing, Updates and Features on Demand\Windows Update - Install errors unknown or code not listed
- pcy:WinComm Devices Deploy
audience: itpro
appliesto:
  - <a href=https://learn.microsoft.com/windows/release-health/supported-versions-windows-client target=_blank>Supported versions of Windows Client</a>
  - <a href=https://learn.microsoft.com/windows/release-health/windows-server-release-info target=_blank>Supported versions of Windows Server</a>
---

# Windows update issues: Frequently asked questions

## December 2026 Windows update issues

The Microsoft Security Blog and field talking points provide investigation, containment, and recovery guidance.

- [MSRC customer guidance for the out-of-band IIS security update](https://www.microsoft.com/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)

- [Microsoft Security Blog: Critical ASP.NET and IIS vulnerabilities – Exploitation, mitigation, and Microsoft Defender guidance](https://www.microsoft.com/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)

- [Azure WAF mitigation guidance](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166)

### Fix errors when installing updates

| **Error family** | **Primary resolution steps** | **Secondary resolution steps** |
|---|---|---|
| 0x80073701 | [Fix Windows Update corruptions and installation failures](/troubleshoot/windows-server/installing-updates-features-roles/fix-windows-update-errors) | [Perform an in-place upgrade of Windows Server](/windows-server/get-started/upgrade-in-place) |
| 0x800F081F | [Configure a Windows Repair Source](/windows-hardware/manufacture/desktop/configure-a-windows-repair-source?view=windows-11&preserve-view=true) | - [Fix Windows Update corruptions and installation failures](/troubleshoot/windows-server/installing-updates-features-roles/fix-windows-update-errors)- [Perform an in-place upgrade of Windows Server](/windows-server/get-started/upgrade-in-place)- [Fix issues by reinstalling the current version of Windows 11](https://support.microsoft.com/en-us/windows/deployment/install-upgrade/fix-issues-by-reinstalling-the-current-version-of-windows) |
| 0x800F0922 / 0x800F0920 | [Error 0x800F0922 caused by corrupted scheduled task](/troubleshoot/windows-server/installing-updates-features-roles/error-0x800f0922-installing-windows-updates) | Windows Update common errors [0x800F0920](/troubleshoot/windows-client/installing-updates-features-roles/common-windows-update-errors) and [0x800f0922](/troubleshoot/windows-client/installing-updates-features-roles/common-windows-update-errors)|
| 0x8007000D | [Error 0x8007000D at startup after you install a Windows update](/troubleshoot/windows-server/installing-updates-features-roles/error-invalid-data-startup-installing-updates) | [Perform an in-place upgrade of Windows Server](/windows-server/get-started/upgrade-in-place) |
| 0x800F0983-0x800F0986 | [Fix Windows Update corruptions and installation failures](/troubleshoot/windows-server/installing-updates-features-roles/fix-windows-update-errors) | [Windows Update errors that require in-place upgrades (Azure VMs)](/troubleshoot/azure/virtual-machines/windows/windows-update-errors-requiring-in-place-upgrade) |
| 0x80070005 | [Troubleshoot Windows Update error 0x80070005](/troubleshoot/windows-client/installing-updates-features-roles/troubleshoot-windows-update-error-0x80070005) | n/a |
| 0x80240017 / not applicable | [Windows Update troubleshooting guidance](/troubleshoot/windows-client/installing-updates-features-roles/troubleshoot-windows-update-issues) [("The update is not applicable to your computer" section)](/troubleshoot/windows-client/installing-updates-features-roles/troubleshoot-windows-update-issues) | [Windows Update error codes by component](/windows/deployment/update/windows-update-error-reference) |
| 0x800F0838 | [Checkpoint cumulative updates and Microsoft Update Catalog usage](/windows/deployment/update/catalog-checkpoint-cumulative-updates) | n/a |
| 0x8007* | [Troubleshoot Windows Update 0x8007 errors](/troubleshoot/windows-server/installing-updates-features-roles/error-0x80070003-windows-update-fails) | For more [troubleshooting topics](/troubleshoot/windows-server/installing-updates-features-roles/windows-servicing-updates-and-features-on-demand-overview), use the left menu to select from the **Windows Update - Install errors starting with 0x8007 (ERROR)** section. |
| 0x800F* | [Troubleshoot Windows Update 0x800F errors](/troubleshoot/windows-server/installing-updates-features-roles/error-0x800f0831-installing-update) | For more [troubleshooting topics](/troubleshoot/windows-server/installing-updates-features-roles/windows-servicing-updates-and-features-on-demand-overview), use the left menu to select from the **Windows Update - Install errors starting with 0x800F (CBS E)** section. |
| 0x8024* | [Troubleshoot Windows Update 0x8024 errors](/troubleshoot/windows-client/installing-updates-features-roles/troubleshoot-windows-update-error-0x8024001e) | For more [troubleshooting topics](/troubleshoot/windows-server/installing-updates-features-roles/windows-servicing-updates-and-features-on-demand-overview), use the left menu to select from the **Windows Update - Install errors starting with 0x8024 (WU E Setup)** section. |


## Frequently asked questions

### 1. What should I do if a December 2026 Windows update fails to install?

Start by restarting your device, checking your internet connection, and trying the update again through **Settings** > **Windows Update** > **Check for updates**.

If the update continues to fail:

1. Write down the error code displayed in Windows Update.
1. Run the Windows Update troubleshooter, if available.
1. Check that your device has sufficient free storage.
1. Contact your IT administrator if the problem persists, especially on a work-managed device.

For more information, see [Troubleshoot Windows Update issues](/troubleshoot/windows-client/installing-updates-features-roles/troubleshoot-windows-update-issues).

### 2. How can I find the error code for a failed Windows update?

Open **Settings** > **Windows Update** > **Update history**. Look for the failed update and record its error code, usually beginning with `0x`.

Include the update name, KB number, and Windows version when requesting assistance.


### 3. Can I repair Windows without deleting my personal files?

Some Windows repair options can preserve personal files, applications, and settings. For supported Windows 11 devices, the option to reinstall the current version through Windows Update might be available.  

Back up important data first and confirm which recovery option applies to your device.

For more information, see [Fix issues by reinstalling the current version of Windows](https://support.microsoft.com/windows/deployment/install-upgrade/fix-issues-by-reinstalling-the-current-version-of-windows).

### 4. What should I do if Windows updates keep failing after several attempts?

Avoid repeatedly installing the same failed update without identifying the cause. Record the error code and KB number, and then contact IT. Administrators should review Windows Update and CBS logs, repair any identified corruption, and consider an in-place repair if appropriate.

Record the error code and KB number, and then contact IT. Administrators should review Windows Update and CBS logs, repair any identified corruption, and consider an in-place repair if appropriate.
You can collect information about your issue before reaching out to Microsoft support. See [Collect data to analyze and troubleshoot Windows servicing, Updates, and Features on Demand scenarios ](/troubleshoot/windows-client/windows-tss/collect-data-analyze-troubleshoot-windows-servicing-scenarios).

### 5. How can organizations prevent recurring Windows Update failures?

IT administrators can reduce recurring issues by:

- Keeping device images and servicing baselines consistent.
- Using a tested source strategy for optional features.
- Validating update prerequisites before deployment.
- Testing updates with a pilot group before broader rollout.
- Tracking repeated errors across device groups.
