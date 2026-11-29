---
title: Events deleted by an author reappear in a modern shared calendar
description: Explain why an author can appear to delete another user's shared calendar event locally even though the event remains in the owner's calendar.
author: cloud-writer
ms.author: meerak
audience: ITPro
ms.topic: troubleshooting
manager: dcscontentpm
ms.reviewer: shanefe, v-kccross
ms.custom:
  - sap:Calendaring
  - Exchange Online
  - CSSTroubleshoot
search.appverid:
  - MET150
appliesto:
  - Exchange Online
ms.date: 11/28/2026
ms.service: exchange-online
ai-usage: ai-assisted
---

# Events deleted by an author reappear in a modern shared calendar

## Summary

This article explains why a user with Author access can appear to delete another user's event from a modern shared-calendar copy without an error, while the event remains in the owner's calendar and later reappears. It also describes how to grant the access that allows deletion and how to verify the result.

## Symptoms

- The receiver has **Author** permission.
- Another user created the affected event.
- Deletion removes the event from the receiver's local view, but not the owner's calendar.
- The event reappears after synchronization.

## Cause

Author access doesn't grant permission to delete other users' items. The local view can appear to accept the deletion without showing an error, but the deletion doesn't succeed in the owner's calendar.

## Resolution

If the user must delete events created by other users, the calendar owner or administrator can grant **Editor** access after approving the broader permission. Don't expand access for a user who is intended to retain Author-only capabilities.

Administrators can review the current entry by using [Get-MailboxFolderPermission](/powershell/module/exchangepowershell/get-mailboxfolderpermission). For an existing approved permission entry, use [Set-MailboxFolderPermission](/powershell/module/exchangepowershell/set-mailboxfolderpermission) to change access:

```powershell
Set-MailboxFolderPermission -Identity "owner@contoso.com:\Calendar" -User "receiver@contoso.com" -AccessRights Editor
```

Use the actual calendar path, and preserve the intended delegate configuration. Editor access doesn't make the receiver a delegate.

After the approved permission change, confirm the resulting permission and test with a disposable event that another authorized user created. Verify the deletion in the owner's web calendar and in the receiver's copy. If the deletion persists in both views, no further permission change is needed.

### If the issue persists

If the receiver has Editor access and still can't delete the test event, or the event reappears, [contact Microsoft Support](/microsoft-365/admin/get-help-support) with information about the owner and receiver identities, calendar path, resulting permission, client build, exact error, and test time with time zone. Don't broaden access further to troubleshoot the failed operation.
