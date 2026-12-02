---
title: Join button missing in Teams Rooms
description: Describes why the Join button is missing in Teams Rooms and other room systems, and how to fix it.
ms.topic: troubleshooting
audience: Admin
ai-usage: ai-assisted
applies to: Microsoft Teams, Microsoft Teams Rooms for Windows, Microsoft Teams Rooms for Android
author: Cloud-Writer
ms.author: meerak
ms.reviewer: shupadh, joshj, iztoth, taherr, gurug, migferreira
ms.date: 12/01/2026
---

# Join button missing in Teams Rooms

## Summary

This article explains why the **Join** button might be missing for a meeting on a Teams Rooms device or another room system and how to restore it.

## Symptoms

The **Join** button is missing in either of the following scenarios:

- A meeting link is copied and pasted manually into the room's calendar invite.
- A meeting is forwarded to the room resource mailbox. The meeting appears on the room system's calendar, but the **Join** button doesn't appear.

## Cause

The **Join** button can be missing for the following reasons:

- Copying and pasting a meeting link into a calendar invite manually isn't a supported way to schedule meetings for room systems. This method can add formatting errors, such as hidden characters or line breaks, that prevent the device from recognizing the meeting.
- The room resource mailbox calendar-processing settings don't preserve or process the meeting details required to recognize a forwarded meeting.

## Resolution

Use the resolution that matches the affected scenario.

### The meeting link was copied into a calendar invite

1. Open the original Teams meeting invite.
1. Forward the meeting invite directly to the room resource mailbox.
1. Don't copy and paste the meeting link into a new or existing calendar item.
1. Confirm that the meeting appears on the room system's calendar.
1. Verify that the **Join** button appears for the meeting.

### The meeting was forwarded to the room resource mailbox

Verify that the resource mailbox is configured to automatically accept meeting requests.

1. Connect to Exchange Online PowerShell.
1. Run the [Set-CalendarProcessing](/powershell/module/exchangepowershell/set-calendarprocessing) command:

   ```powershell
   Set-CalendarProcessing -Identity <resource account> -ProcessExternalMeetingMessages $true -DeleteComments $false
   ```

1. Replace `<resource account>` with the room resource mailbox.
1. Forward the original Teams meeting invite to the room resource mailbox again.
1. Confirm that the meeting appears on the room system's calendar and that the **Join** button is available.

The calendar-processing settings for forwarded meetings apply to room resource mailboxes and aren't specific to Surface Hub.
