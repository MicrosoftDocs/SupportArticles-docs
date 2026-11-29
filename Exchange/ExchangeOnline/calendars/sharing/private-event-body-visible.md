---
title: Delegate without access to private items can see a private calendar event
description: Report unexpected visibility of private calendar event content when a delegate doesn't have permission to view private items in Exchange Online.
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

# Delegate without access to private items can see a private calendar event

## Summary

This article explains why a delegate who doesn't have permission to view private items can see the body of a private calendar event. The visibility of private events doesn't depend only on the calendar's **View Private Items** setting but also on the client and the mailbox access model. If the documented permission model doesn't explain the access, the article describes how to report the issue to Microsoft Support.

## Symptoms

- An event in the owner's calendar is marked **Private**.
- The delegate isn't intended to view private items.
- The delegate can see body text that should be hidden.

## Cause

The following details of the [client and permission model behavior](../../user-and-shared-mailboxes/private-items-not-display.md#client-and-permission-model-behavior) explain the visibility of private items:

- Modern REST clients, including Outlook on the web and new Outlook, can display private items through **Full Access** mailbox permissions even when the `CanViewPrivateItems` flag isn't enabled for the Calendar folder.
- Folder-level calendar sharing hides the details of private item unless the `CanViewPrivateItems` flag is enabled for the delegate.
- Legacy classic Outlook MAPI access hides private items unless access to view private items is granted explicitly.

If these conditions don't explain the visibility of private items in your scenario, contact Microsoft Support to investigate the issue.

## Report the issue to Microsoft Support

Collect the following information, and then [contact Microsoft Support](/microsoft-365/admin/get-help-support).

1. Review the delegate's individual calendar permissions by using the [Get-MailboxFolderPermission](/powershell/module/exchangepowershell/get-mailboxfolderpermission) and [Get-MailboxPermission](/powershell/module/exchangepowershell/get-mailboxpermission) cmdlets:

   ```powershell
   Get-MailboxFolderPermission -Identity "owner@contoso.com:\Calendar"
   Get-MailboxPermission -Identity "owner@contoso.com"
   ```

1. Compare the affected client's effective permissions with the information in the [Cause](#cause) section. Don't change permissions only to test access to confidential content.
1. If the visibility remains unexplained, record the affected client and build, the calendar identity, the owner and delegate identities, and the observation time with time zone. If Microsoft Support needs confirmation, use a disposable event with nonsensitive body text.
1. Contact Microsoft Support promptly, and provide the permission output and your observations through the support request.

Follow your organization's privacy incident procedures for any unintended exposure. Don't grant the `CanViewPrivateItems` access permission to make the access match the permission entry. Don't include confidential body content in a public post or trace.
