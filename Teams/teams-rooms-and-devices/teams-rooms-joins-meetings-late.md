---
title: Teams Rooms joins meetings late
description: Fix persistent clock drift on a Microsoft Teams Rooms for Windows device so meetings join at the correct time.
ms.topic: troubleshooting
audience: Admin
ai-usage: ai-assisted
applies to: Microsoft Teams Rooms for Windows
author: Cloud-Writer
ms.author: meerak
ms.reviewer: shupadh, joshj, iztoth, taherr, gurug, migferreira
ms.date: 12/11/2026
---

# Teams Rooms joins meetings late

Use this article if your Microsoft Teams Rooms for Windows device joins meetings late because the device time drifts out of sync. This article explains how to confirm the current time source and reconfigure the Windows Time service to use a manual network time source.

## Symptoms

A Teams Rooms for Windows device joins scheduled meetings later than expected. Also, the device time becomes inaccurate again after you correct it manually.

## Cause

The device uses the local hardware clock as its time source instead of a reliable network time source. This configuration can cause the clock to drift over time.

## Resolution

1. Sign in to the Microsoft Teams Rooms device with an administrator account.
1. Open **Command Prompt** as an administrator.
1. Run the following command to identify the current time source:
   ```cmd
   w32tm /query /source
   ```
1. If the command shows that the device uses the local hardware clock, configure the [Windows Time service](/windows-server/networking/windows-time-service/windows-time-service-top) to use a manual network time source:
   ```cmd
   w32tm /config /syncfromflags:manual /manualpeerlist:"time.windows.com,0x8" /update
   ```
1. Restart the Windows Time service:
   ```cmd
   net stop w32time
   net start w32time
   ```
1. Force an immediate time synchronization:
   ```cmd
   w32tm /resync
   ```
1. Confirm that the device now uses the configured network time source:
   ```cmd
   w32tm /query /source
   ```
1. Verify that the device time stays accurate and that the room joins meetings at the expected time.

> [!NOTE]
> If you previously changed the time source and the issue returned after a few hours, reconfigure the Windows Time service by using the full command in step 4.

## More information

You can review additional commands and configuration details in [Windows Time service tools and settings](/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings?tabs=config).

If your Teams Rooms device has Windows update issues and you need general date and time validation as part of that separate scenario, see [Teams Rooms app doesn't start automatically after a Windows update](/microsoftteams/troubleshoot/teams-rooms-and-devices/teams-rooms-device-windows-update-issues).
