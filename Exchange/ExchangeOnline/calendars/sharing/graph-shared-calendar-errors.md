---
title: Microsoft Graph shared calendar requests return access, not-found, or authentication errors
description: Troubleshoot Microsoft Graph shared calendar errors including Access Denied, ResourceNotFound, store-object-not-found, and InvalidAuthenticationToken.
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

# Microsoft Graph shared calendar requests return access, not-found, or authentication errors

## Summary

This article helps you troubleshoot Microsoft Graph requests to a shared or delegated calendar that fail with an access, not-found, or authentication error. It explains how to use the exact error and request context to distinguish authorization, calendar identity, item state, and authentication failures, and how to resolve each error.

Use Microsoft Graph for current implementations instead of the retired Outlook REST API.

## Symptoms

A request to read or modify a shared or delegated calendar fails with one of these [Microsoft Graph errors](/graph/errors):

- `Access Denied` or `Insufficient Permissions`: typically with HTTP 401 or 403.
- `ResourceNotFound` or `Calendar not found`: typically with HTTP 404.
- `The specified object was not found in the store`
- `InvalidAuthenticationToken`

## Cause

- `Access Denied` or `Insufficient Permissions` errors can occur when missing consent, missing OAuth permissions, or insufficient access to the shared calendar prevent the operation.
- `ResourceNotFound` or `Calendar not found` errors occur when the request addresses the wrong mailbox or uses a calendar ID that doesn't belong to that mailbox.
- `The specified object was not found in the store` error occurs if the item is deleted, moved to a different calendar, or addressed by a stale identifier.
- `InvalidAuthenticationToken` error occurs when the access token is expired or invalid for the intended request.

Delegated access uses both application consent and the signed-in user's access. Application-only access uses a different authorization model. Granting a user Editor rights doesn't authorize an application.

## Resolution

Follow the appropriate resolution steps for the error you need to resolve. 

### Access Denied or Insufficient Permissions error

1. Identify whether the request uses delegated or application-only authentication.
1. For delegated shared calendar access, verify the required `Calendars.Read.Shared` or `Calendars.ReadWrite.Shared` scope and the signed-in user's calendar access. For application-only access, verify the documented application permission and any applicable mailbox access restrictions.
1. Confirm that consent is granted for the selected permission type. Acquire a new token after you correct consent.
1. Compare the selected operation with [Get shared or delegated Outlook calendar and its events](/graph/outlook-get-shared-events-calendars). Request only the access that the operation needs.
1. After an approved consent or access correction, repeat the same authorized operation against the intended calendar.
1. If the operation still fails, report the issue as described in [If the request still fails](#if-the-request-still-fails). Don't request broader access without justification.

### ResourceNotFound or Calendar not found error

1. Verify the mailbox identity and that the calendar ID belongs to the mailbox addressed by the request.
1. Confirm that the calendar exists and, if the workflow requires acceptance, confirm that the user accepted the sharing invitation.
1. Use the documented calendar endpoint and authorization context. For example, an authorized request can list an owner's calendars:

   ```http
   GET https://graph.microsoft.com/v1.0/users/{owner-id}/calendars
   ```

   A delegated caller must have permission to the operation and calendar. The example doesn't bypass access controls.

1. After you correct the mailbox or calendar identifier, repeat the same authorized operation. If it succeeds, no further identifier change is needed. If the calendar still can't be found, report the issue as described in [If the request still fails](#if-the-request-still-fails).

### The specified object was not found in the store error

Verify the item in the owner's calendar in Outlook on the web. Check for deletion, a different calendar or mailbox, incomplete mailbox provisioning, or a stale identifier. If the identifier is stale, obtain the current identifier through an authorized request and retry the operation. If the owner's item exists but the shared copy is missing, collect that comparison as described in [If the request still fails](#if-the-request-still-fails). The comparison doesn't establish the cause of the missing copy.

Don't switch to a beta API as a general workaround for a not-found error.

### InvalidAuthenticationToken error

Acquire a new token for Microsoft Graph through the application's supported authentication library. Verify the intended resource, tenant, expiration, and system time. Don't post tokens to a public decoder or include authorization headers in a public post.

Repeat the same authorized operation with the new token. If authentication still fails, report the issue as described in [If the request still fails](#if-the-request-still-fails).

### If the request still fails

[Contact Microsoft Support](/microsoft-365/admin/get-help-support) with the sanitized method, URL, response status and body, request ID, timestamp with time zone, application ID, permission type, and intended mailbox and calendar identities. Remove tokens, secrets, and unnecessary event content.
