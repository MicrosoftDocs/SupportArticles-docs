---
title: Cross-tenant free/busy information is unavailable after a migration to Microsoft 365 Cross-Tenant Access Policy
description: Diagnose trust, availability capabilities, resource scopes, and legacy configuration precedence when cross-tenant free/busy fails after migration.
author: cloud-writer
ms.author: meerak
manager: dcscontentpm
ms.reviewer: shanefe
audience: ITPro
ms.topic: troubleshooting
ms.service: exchange-online
ms.custom:
  - sap:Calendaring
  - Exchange Online
  - CSSTroubleshoot
search.appverid: MET150
appliesto:
  - Exchange Online
  - Outlook on the web
ms.date: 12/07/2026
ai-usage: ai-assisted
---

# Cross-tenant free/busy information is unavailable after a migration to Microsoft 365 Cross-Tenant Access Policy

## Summary

This article helps Exchange Online administrators troubleshoot free/busy lookups that fail or return unexpected details after migration to Microsoft 365 Cross-Tenant Access Policy. It covers Scheduling Assistant in Outlook on the web, not access to shared calendars.

## Symptoms

After you configure Microsoft 365 Cross-Tenant Access Policy, one or more of the following occurs:

- Scheduling Assistant can't display availability for a user in another tenant.
- Availability works from one tenant to the other, but not in reverse.
- Availability is visible for some users in the other tenant, but not for others.
- The results show more or less calendar detail than you intended to share.

## Cause

These issues can occur when:

- Microsoft Entra Cross-Tenant Access Policy doesn't enable the Microsoft 365 Collaboration trust level for the users who request availability.
- Microsoft 365 Cross-Tenant Access Policy doesn't allow the required calendar availability capability for the users whose availability is requested.
- The inbound policies are configured in the wrong tenant or don't identify the tenant whose users request availability.
- An existing organization relationship or availability address space still handles free/busy requests instead of the new policy.

For details about these policy requirements, see the [Microsoft 365 cross-tenant access policy API overview](/graph/api/resources/m365-cross-tenant-access-policy-overview).

These issues can also occur if you migrate before the feature is available in both tenants' environments. For availability in Office 365 GCC High, Office 365 DoD, and Microsoft Sovereign Clouds, see [Cross-tenant Free/Busy, MailTips, and Calendar Sharing are moving to Cross-Tenant Access Policy](https://techcommunity.microsoft.com/blog/exchange/cross-tenant-freebusy-mailtips-and-calendar-sharing-are-moving-to-cross-tenant-a/4545169) on the Exchange Blog.

## Resolution

### Identify the users and tenants

This article uses the following terms:

- Home user: The user checking another user's availability.
- Home tenant: The tenant that hosts the home user's mailbox.
- Resource user: The user whose availability is being checked.
- Resource tenant: The tenant that hosts the resource user's mailbox.

When you test the reverse direction, the home and resource roles switch.

An inbound policy controls requests to the resource tenant from the home tenant. Each tenant needs an inbound policy if users in both tenants need to view the other's availability.

1. Identify the home user, resource user, and tenant that hosts each mailbox.
1. Confirm that both mailboxes are hosted in Exchange Online.
1. Confirm each tenant ID with that tenant's administrator.
1. Record the tenant IDs used in the configuration, both mailboxes, the date range, the reproduction time and time zone, and the exact error.
1. Reproduce the issue in the home user's Outlook on the web. Add only the resource user to **Scheduling Assistant**.
1. Repeat the test in the reverse direction if users in both tenants need to view availability.

### Check collaboration trust and availability capabilities

Trust settings control which home users can participate in Microsoft 365 collaboration. A capability enables a type of sharing, such as calendar availability. User scopes limit which home users can request availability; resource scopes limit whose availability they can view.

Use the Microsoft Graph application programming interface (API) to read the current policy settings. The linked API references list the required permissions. These GET requests don't change the configuration.

These requests use the worldwide (Global) Microsoft Graph endpoint. For another cloud, check the national-cloud availability table in each API reference. Use a different endpoint only if the API is supported in that cloud.

```http
GET https://graph.microsoft.com/v1.0/policies/crossTenantAccessPolicy/partners/{partner-tenant-id}
GET https://graph.microsoft.com/v1.0/policies/crossTenantAccessPolicy/partners/{partner-tenant-id}/m365Capabilities
GET https://graph.microsoft.com/v1.0/policies/crossTenantAccessPolicy/default
GET https://graph.microsoft.com/v1.0/policies/crossTenantAccessPolicy/default/m365Capabilities
```

Authenticate to the resource tenant to run these requests. Replace `{partner-tenant-id}` with the home tenant's ID, not the resource tenant's ID. For example, for a lookup from tenant A to tenant B, authenticate to tenant B and read its partner policy for tenant A.

See the API references for [partner settings](/graph/api/crosstenantaccesspolicyconfigurationpartner-get), [partner capabilities](/graph/api/crosstenantaccesspolicyconfigurationpartner-list-m365capabilities), [default settings](/graph/api/crosstenantaccesspolicyconfigurationdefault-get), and [default capabilities](/graph/api/crosstenantaccesspolicyconfigurationdefault-list-m365capabilities).

Both policy layers must allow access, either through partner-specific settings for the correct tenant or through the applicable defaults. Partner-specific policies take precedence over defaults, so review both rather than relying on a single API response.

| Layer | What to check | Corrective action |
| --- | --- | --- |
| Microsoft Entra Cross-Tenant Access Policy | Microsoft 365 Collaboration trust allows the home users who need access. Check `m365CollaborationInbound` and its user scope. | Correct any trust or user-scope errors. A calendar capability doesn't replace the trust requirement. |
| Microsoft 365 Cross-Tenant Access Policy | The resource tenant allows `crossTenantCalendarAvailabilityBasic` (time only) or `crossTenantCalendarAvailabilityLimitedDetails` (time, subject, and location). `inboundAccess.isAllowed` allows access, and `resourceScopes` include the resource user or intended group without an exclusion that blocks access. | Set the required availability level and correct any access or group-scope errors. Capabilities starting with `CalendarSharing` don't control Scheduling Assistant availability. Keep your organization's sharing restrictions. |

Follow the [migration guide](/exchange/sharing/migrate-to-m365-xtap) to correct the settings. Keep any required user and resource restrictions; don't switch to all users just to test access.

After each change, repeat the lookup in the home user's Outlook on the web and check that it returns the expected details. A successful lookup might still use a legacy configuration, so also check whether one takes precedence.

### Check whether legacy configuration takes precedence

An existing organization relationship or availability address space takes precedence over the new policy for free/busy lookups. Creating Microsoft 365 Cross-Tenant Access Policy doesn't disable or remove these settings. If they still enable sharing with the resource tenant, the lookup doesn't use the new policy. Complete the remaining steps of the original migration for that tenant pair.

An availability address space can't be temporarily disabled. Don't remove it as an exploratory test; use the documented backup and restoration procedure.

1. In each tenant, [connect to Exchange Online PowerShell](/powershell/exchange/connect-to-exchange-online-powershell).
1. Review the existing settings by using [Get-OrganizationRelationship](/powershell/module/exchangepowershell/get-organizationrelationship) and [Get-AvailabilityAddressSpace](/powershell/module/exchangepowershell/get-availabilityaddressspace):

   ```powershell
   Get-OrganizationRelationship |
       Format-List Name,DomainNames,Enabled,FreeBusyAccessEnabled,FreeBusyAccessLevel,FreeBusyAccessScope
   Get-AvailabilityAddressSpace |
       Format-List ForestName,AccessMethod,TargetAutodiscoverEpr,TargetServiceEpr,TargetTenantId
   ```

1. In the home tenant, find the entries for the resource tenant and compare them with your migration inventory. Change only entries for the affected tenant pair. For sharing in both directions, repeat this check in the other tenant with the roles reversed.
1. Coordinate the change with the other tenant's administrator.
1. Back up the affected settings and check whether other features use them. Follow Part 3 - Test functionality in the [migration guide](/exchange/sharing/migrate-to-m365-xtap#part-3--test-functionality) and keep the restoration instructions available.
1. Disable the relevant organization relationship or remove the backed-up availability address space by following that procedure. This allows the lookup to use the policy configured during the original migration.
1. Repeat the availability lookup and confirm that it returns the expected details. A successful legacy relationship test doesn't verify the new policy.

These precedence rules apply to free/busy, not shared-calendar access. Don't disable a sharing policy to troubleshoot Scheduling Assistant. Keep policies needed for sharing with on-premises organizations.

### Verify the resolution

1. Repeat the original lookup with the same home user, resource user, and date range.
1. Confirm that the results show the expected details after the legacy configuration no longer takes precedence.
1. Test a user included in the scope and, if you restrict access, a user outside it. Confirm that access matches your policy.
1. Repeat the test in the reverse direction if needed. Check the other tenant's inbound policy independently.

If the results match your policy in each required direction, no further changes are needed.

If the issue persists, [collect a browser trace for free/busy lookups](collect-free-busy-browser-trace.md) and [contact Microsoft Support](/microsoft-365/admin/get-help-support). Provide the tenant IDs, reproduction details, exact error, policy and scope settings, and any legacy configuration that still applies. Review the trace for sensitive information and share it only through the support request.

## More information

- [Cross-tenant access overview in Microsoft Entra External ID](/entra/external-id/cross-tenant-access-overview).
