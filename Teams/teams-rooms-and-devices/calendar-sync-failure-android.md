---
title: Calendar sync fails in Teams Rooms for Android
description: Fix calendar sync failures on Microsoft Teams Rooms for Android when the device shows "Sync failed - Unable to load calendar."
ms.topic: troubleshooting
audience: Admin
ai-usage: ai-assisted
applies to: Microsoft Teams Rooms for Android
author: Cloud-Writer
ms.author: meerak
ms.reviewer: shupadh, joshj, iztoth, taherr, gurug, migferreira
ms.date: 12/03/2026
---

# Calendar sync fails in Teams Rooms for Android

## Summary

Use this article to troubleshoot calendar sync failures on Microsoft Teams Rooms for Android when the device shows **Sync failed - Unable to load calendar**. This issue commonly relates to network inspection, Domain Name System (DNS) resolution, Exchange Online organization settings, or Conditional Access policies that block calendar requests.

## Symptoms

You see the following error message on a Microsoft Teams Rooms for Android device:

> Sync failed - Unable to load calendar

The device doesn't load the room calendar, and pulling to refresh doesn't restore meetings.

In some environments, the issue starts after you update the device software.

## Cause

This issue occurs when Microsoft Teams Rooms for Android can't complete calendar requests to Exchange Online.

Known causes include the following conditions:

- A Secure Sockets Layer (SSL) inspection or a proxy intercepts HTTPS traffic and breaks certificate validation.
- A firewall or network path blocks calendar traffic and causes request timeouts.
- DNS can't resolve the Exchange Online calendar endpoint.
- Exchange Online organization settings block the device user agent through an allow list or block list configuration.
- A Conditional Access policy blocks Exchange Online token acquisition or refresh for the device account.

## Resolution

1. Confirm that the device software is current, and then reproduce the issue so that you can validate the current behavior on the device screen.

1. Check whether your network allows Microsoft 365 and Exchange Online endpoints that Microsoft Teams Rooms requires. Review the endpoint guidance in [Microsoft 365 URLs and IP address ranges](/microsoft-365/enterprise/urls-and-ip-address-ranges).

1. If your network uses SSL inspection, TLS interception, or a secure web proxy, exclude Microsoft Teams Rooms for Android traffic from SSL inspection, and then test calendar sync again.

1. If your network uses DNS filtering or custom DNS forwarding, verify that the device can resolve Exchange Online endpoints correctly, and then test calendar sync again.

1. If your firewall or proxy enforces outbound filtering, verify that it doesn't block requests to Exchange Online calendar services, and then test calendar sync again.

1. Check your Exchange Online organization settings for application access restrictions. Run the following commands in Exchange Online PowerShell:

   ```powershell
   Import-Module ExchangeOnlineManagement
   Connect-ExchangeOnline
   Get-OrganizationConfig | Select EwsApplicationAccessPolicy, EwsAllowList, EwsBlockList | Format-List
   ```

1. If EwsApplicationAccessPolicy uses an allow list, make sure that the device user agent is allowed. If you use a block list, make sure that the device user agent isn't blocked.

   > [NOTE]
   > Some affected environments block the "okhttp" user agent that Microsoft Teams Rooms for Android uses for calendar requests.

1. Check Microsoft Entra sign-in logs for the "Office 365 Exchange Online" resource to identify Conditional Access failures that affect the room account. Look for failures that indicate app protection requirements, compliant app requirements, or sign-in frequency enforcement.

1. If you find a Conditional Access policy that blocks Exchange Online access for the device account, update that policy so that Microsoft Teams Rooms for Android can authenticate to Exchange Online successfully, and then test calendar sync again.

1. If your environment enforces sign-in frequency through Conditional Access, review whether that policy blocks token refresh for the room account, and adjust the policy if needed.

1. After you make each change, refresh the calendar on the device and confirm that meetings appear.

## More information

Microsoft Teams Rooms for Android uses direct REST-based calendar access to Exchange Online.

If your organization still uses EWS application allow lists or block lists, those settings can still affect REST-based calendar access while they're enabled.

For related Conditional Access guidance on Android-based Teams devices, see [Troubleshoot Conditional Access issues on Teams Android devices](/troubleshoot/microsoftteams/teams-rooms-and-devices/teams-android-devices-conditional-access-issues).

For broader sign-in and calendar troubleshooting on Teams Rooms, see [Teams Rooms sign-in fails and meetings don't appear](/troubleshoot/microsoftteams/teams-rooms-and-devices/teams-rooms-sign-in-fails-meetings-do-not-appear).
