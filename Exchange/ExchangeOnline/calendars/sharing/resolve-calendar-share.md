---
title: Resolve shared calendar issues
description: Find a shared calendar symptom or error and follow the matching troubleshooting article for invitations, synchronization, external access, publishing, or APIs.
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

# Resolve shared calendar issues

## Summary

This article helps you find the appropriate resolution for a shared calendar issue in Exchange Online. Find the symptom or error message that matches your issue and then use the information in the linked article to resolve it. The articles cover sharing invitations, access, synchronization, publishing, subscriptions, and APIs.

In this article, the *owner* is the user who owns the original calendar, and the *receiver* is the user who opens the shared calendar. A receiver isn't necessarily a delegate.

## Sharing invitation and access

| Symptom or error | Article |
|---|---|
| A sharing invitation has no **Accept** button, appears as an email message, or returns `WrongObjectTypeException` | [Calendar sharing invitation has no Accept button or returns WrongObjectTypeException](sharing-invitation-modified.md) |
| A delegate receives a meeting invitation as an attendee instead of on behalf of the owner | [Delegate meeting invitations lose on-behalf-of information](sharing-invitation-modified.md#delegate-meeting-invitations-lose-on-behalf-of-information) |
| An external invitation returns `InvalidSharingDataException` or a token-validation error | [External calendar sharing invitation returns InvalidSharingDataException or token-validation errors](external-sharing-invitation-fails.md) |
| External calendar availability or the expected level of detail isn't available | [External shared calendar availability or details aren't available](external-calendar-details-unavailable.md) |
| A shared calendar doesn't open, is blank after acceptance, or doesn't show `(REST)` | [Shared calendar is blank, won't open, or doesn't show REST](shared-calendar-not-rest.md) |

## Shared calendar synchronization

| Symptom or error | Article |
|---|---|
| A modern shared calendar stops updating or is missing events | [Modern shared calendar stops updating or has missing events](shared-calendar-updates-delayed.md) |
| Meetings appear only after selecting **Update Folder** | [Shared calendar meetings appear only after Update Folder](shared-calendar-updates-only-after-refresh.md) |
| An editor can't save changes, changes disappear, or the owner doesn't see a meeting that the editor created | [Shared calendar changes disappear or an editor can't save meeting changes](shared-calendar-changes-not-saved.md) |
| An event is visible in classic Outlook but not Outlook on the web, or vice versa | [Shared calendar events appear in Outlook but not Outlook on the web or vice versa](calendar-differs-between-clients.md) |
| Old events are missing or only about one year of history is visible | [Shared calendar is missing old events or shows only one year of history](shared-calendar-history-missing.md) |
| A legacy MAPI shared calendar is out of date or doesn't reflect permission changes | [Legacy MAPI shared calendar updates or permission changes are delayed](legacy-shared-calendar-updates-delayed.md) |
| Concurrent edits fail with `RemoteUpdateFailedException` | [Concurrent shared calendar changes fail with RemoteUpdateFailedException](concurrent-calendar-updates-fail.md) |

## Publishing, subscriptions, and APIs

| Symptom or error | Article |
|---|---|
| The **Publish calendar** option is missing or publishing is disabled | [The Publish calendar option is missing or calendar publishing is disabled](calendar-publish-option-missing.md) |
| An Internet Calendar subscription fails or its folder is missing | [Internet Calendar subscription fails or the subscribed calendar folder is missing](internet-calendar-subscription-fails.md) |
| A subscribed calendar updates slowly or initially contains only some events, or a one-time ICS import doesn't receive later changes | [Subscribed Internet Calendar updates are delayed or initially incomplete](internet-calendar-updates-delayed.md) |
| An ICS import or subscription fails because of file size, or an import targets a shared calendar | [Calendar ICS import fails because of file size or a shared calendar destination](calendar-import-fails.md) |
| Microsoft Graph returns access, calendar-not-found, store-object, or authentication errors | [Microsoft Graph shared calendar requests return access, not-found, or authentication errors](graph-shared-calendar-errors.md) |

## Known behavior and other issues

| Symptom or error | Article |
|---|---|
| Cancellation edits, delayed sending, or automatic acceptance don't work, or an offline setting reverts | [Shared calendar cancellation edits, delayed sending, or automatic acceptance don't work](shared-calendar-feature-limitations.md) |
| A delegate doesn't receive a meeting invitation that is marked **Private** | [Private meeting invitations aren't forwarded by inbox rules](shared-calendar-feature-limitations.md#private-meeting-invitations-arent-forwarded-by-inbox-rules) |
| A user with the Author role deletes another user's event, and the event reappears | [Events deleted by an Author reappear in a modern shared calendar](author-deleted-events-reappear.md) |
| Accented or special characters are corrupted in the subject of a meeting that a delegate sends | [Accented or special characters are corrupted in a delegate's sent meeting subjects](delegate-subject-characters-corrupted.md) |
| A delegate without private-item access can see a private event's body | [Delegate without private-item access can see a private calendar event body](private-event-body-visible.md) |

For permission errors, stale permission entries, delegate delivery rules, or hybrid delegate failures, see [Resolve calendar and delegate permission issues](../permissions/troubleshoot-calendar-delegate-permissions.md).

> [!IMPORTANT]
> To troubleshoot a confirmed modern sharing synchronization failure, don't remove and re-add permissions or turn off shared calendar improvements. First, collect information about the affected owner, receiver, and meeting. Don't delete the owner's calendar or the receiver's local copy as a general troubleshooting step.
