---
title: Teams Rooms sign-in fails or meetings don't appear
description: Troubleshoot sign-in issues in Microsoft Teams Rooms when the device shows sign-in errors, can't fetch the calendar, or doesn't display meetings.
ms.topic: troubleshooting
audience: Admin
ai-usage: ai-assisted
applies to: Microsoft Teams Rooms for Windows
author: Cloud-Writer
ms.author: meerak
ms.reviewer: shupadh, joshj, iztoth, taherr, gurug, migferreira
ms.date: 12/02/2026
---

# Teams Rooms sign-in fails or meetings don't appear

## Summary

This article helps to diagnose and resolve issues that you might experience in Microsoft Teams Rooms on Windows when the device can't sign in to Microsoft Teams, Skype for Business, or Exchange, or when scheduled meetings don't appear.

## Symptoms

You might see one or more of the following issues on a Microsoft Teams Rooms on Windows device:

- A sign-in error banner appears on the home screen.
- The device stays on a spinning sign-in screen.
- The device shows the **Unable to sign into Teams** error message.
- The device shows the **Unable to fetch calendar** error message.
- Scheduled meetings don't appear.
- The **Join** button is unavailable for scheduled meetings.
- The **New meeting** button is missing.
- On Teams Rooms on Windows version 5.6 or 5.7, the device shows **Access Denied** or **Incorrect configuration** during sign-in.

## Cause

Sign-in failures can occur for different reasons. Common causes include the following conditions:

- The device doesn't have internet connectivity.
- A proxy is configured incorrectly or blocks required requests.
- The resource account credentials are incorrect.
- The resource account configuration doesn't meet Teams Rooms requirements.
- Conditional Access requirements can't be satisfied by the device.
- Proxy authentication is required for Exchange traffic.
- On Teams Rooms on Windows version 5.6 or 5.7, the room account password contains unsupported characters.

## Resolution

### Check basic connectivity and account access

1. Verify that the device has internet connectivity.
1. Check the network connection and cabling.
1. Review any proxy configuration, and make sure that it allows the required Microsoft Teams Rooms traffic. For more information, see the Microsoft Teams Rooms environment preparation guidance.
1. Sign in to the device with the local admin account, open a browser, and test sign-in to Teams on the web and Outlook on the web by using the room resource account.
1. Confirm that the resource account is enabled, licensed correctly, and configured for Microsoft Teams Rooms.

### Identify which service isn't signing in

1. Determine whether the issue affects Teams, Skype for Business, Exchange, or all services.
1. If only calendar data is missing, focus on Exchange troubleshooting.
1. If all services fail, start with network, proxy, credentials, and account configuration checks.

### If the device has network or proxy issues

1. Test internet access directly from the device while you're signed in as a local admin.
1. Correct any proxy settings that block outbound authentication, autodiscovery, or service traffic.
1. If your environment requires proxy authentication, remove that requirement for Microsoft Teams Rooms traffic because proxy authentication isn't supported in this scenario.

### If all services report sign-in failures

1. Test the same resource account on another device by signing in to Teams with the desktop client.
1. If sign-in also fails there, fix the account or identity issue before you continue on the Teams Rooms device.
1. Review the Teams Rooms account configuration, and make sure that the account meets the documented requirements.

### If Exchange sign-in fails or the calendar doesn't appear

1. Make sure that modern authentication is enabled.
1. If your organization uses Conditional Access, verify that the policy doesn't require conditions that the Teams Rooms device can't meet.
1. If the Exchange mailbox is hosted on-premises, make sure that your deployment uses the supported hybrid configuration.
1. If the issue appears related to autodiscovery, review the account configuration and Exchange autodiscovery settings.
1. Test Exchange Web Services (EWS) connectivity by using a public or customer-accessible Exchange troubleshooting method that matches your authentication model.

> [!NOTE]
> Exchange on-premises isn't supported as a standalone mailbox location for Microsoft Teams Rooms. For on-premises deployments, use the supported hybrid configuration.

### Teams sign-in failures

1. Review the Teams Rooms account configuration, and make sure that the resource account is configured correctly.
1. Test the same account in the Teams desktop client on another device.
1. If your organization uses Active Directory Federation Services (AD FS), make sure that forms authentication is enabled.
1. Review Windows Azure Active Directory (Azure AD) event logs on the device for authentication failures related to Teams sign-in.
1. Clear the Teams cache on the device:
   1. Sign in to the device with the local admin account.
   1. Make sure that the Skype user is signed out in Task Manager under **Users**.
   1. Delete the following folder:
      ```text
      C:\Users\Skype\AppData\Local\Packages\Microsoft.SkypeRoomSystem_8wekyb3d8bbwe\LocalCache\Roaming\Microsoft\Teams
      ```
   1. Restart the device.
1. Test sign-in again.

### Teams Rooms on Windows 5.6 or 5.7 shows Access Denied or Incorrect configuration

1. Confirm that the affected device runs Teams Rooms on Windows version 5.6 or 5.7.
1. Record the exact sign-in error text and the time of the failure.
1. If the password contains unsupported characters, have the identity administrator reset the password to a new unique value that doesn't include those characters.
1. Update the stored credential on one affected device, and test sign-in again.
1. If sign-in succeeds, apply the same change to the other affected devices.
