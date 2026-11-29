---
title: Accented or special characters in the Subject line are corrupted in a delegate's sent meeting copy
description: Investigate garbled characters in the Subject line in a delegate's copy of a meeting invite in their Sent Items folder.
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

# Accented or special characters in the Subject line are corrupted in a delegate's sent meeting copy

## Summary

This article describes an issue in which accented or special characters in the Subject line of a meeting invite are garbled in a delegate's Sent Items folder after the delegate sends a meeting invitation on behalf of a calendar owner. The article also explains how to collect evidence and report the issue to Microsoft Support.

## Symptoms

- A delegate sends an invitation on behalf of the owner.
- The Subject line contains accented or other special characters.
- The sent copy displays a corrupted or malformed subject.

This article applies to the delegate's Sent Items folder. The owner's event and recipients' invitations might not be affected.

## Cause

To find where the text changed, compare the delegate's sent meeting copy with the owner's event and the recipients' invitations. Microsoft Support must investigate the affected message.

## Report the issue to Microsoft Support

Collect the following evidence, and then [contact Microsoft Support](/microsoft-365/admin/get-help-support) to investigate the issue. These steps don't correct the subject.

1. Compare the subject in the delegate's Sent Items, the owner's calendar, and a recipient's invitation.
1. Record the client and build, the send time with time zone, and which copies show corruption.
1. Preserve an affected message and a minimal test example. Use test subjects that don't contain personal or confidential content.
1. Contact Microsoft Support, and provide the evidence through the support request.

Don't change tenant-wide encoding settings or delegate permissions only because one sent copy is garbled.
