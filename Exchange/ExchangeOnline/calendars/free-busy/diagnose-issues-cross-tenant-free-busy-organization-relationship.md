---
title: Cross-tenant free/busy information is unavailable through an organization relationship
description: Diagnose an existing EWS-based organization relationship when users in separate Exchange Online tenants can't view each other's availability.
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
ms.date: 12/01/2026
ai-usage: ai-assisted
---

# Cross-tenant free/busy information is unavailable through an organization relationship

## Summary

This article provides information to diagnose free/busy lookup issues in an existing Exchange Web Services (EWS)-based organization relationship between two Exchange Online tenants. An organization relationship controls the calendar availability information that your organization shares with another organization. This article doesn't troubleshoot a lookup that uses Microsoft 365 Cross-Tenant Access Policy.

## Symptoms

Users in one Exchange Online tenant can't view the availability for users in another tenant. The reverse direction might work, or the issue might affect only some requesters or targets.

The failed lookup or a relationship test can report an access, federation, or Autodiscover error. **Federation** is an authentication relationship that supports sharing between Exchange organizations. **Autodiscover** helps Exchange locate an EWS service endpoint (the URL used to connect to the service). 

## Cause

To diagnose the issue, record the complete error message rather than inferring the cause from hash marks in Scheduling Assistant alone.

For an EWS organization-relationship lookup issue, possible causes include:

- A relationship is disabled, doesn't include the required domain, or doesn't allow the intended free/busy access.
- A configured access scope (which limits the mailboxes whose availability can be shared) excludes the target mailbox.
- The relationship points to an incorrect endpoint for the target organization.
- The requesting mailbox's addresses don't match the organization's federation configuration.
- The target calendar doesn't allow the intended access.

The organization's federation configuration is directional. An administrator in each organization controls their side of the relationship, and the settings don't have to grant the same level of detail in both directions.

## Resolution

In the information in this section, the **requester** is the user checking another mailbox's availability. The **target** is the mailbox for which you're checking availability. The **requesting tenant** hosts the requester's mailbox, and the **target tenant** hosts the target mailbox. These roles switch when you test the reverse direction.

Before repairing a legacy relationship, review [Migrate to Microsoft 365 Cross-Tenant Access Policy](/exchange/sharing/migrate-to-m365-xtap) and confirm the configuration that the affected lookup uses. Repairing an organization relationship isn't a substitute for migrating a supported cloud-to-cloud scenario.

### Confirm the scenario and failure direction

1. Identify the requester and target, and confirm that their mailboxes are hosted in different Exchange Online tenants.
1. Record the email domains (the part after `@` in each address), which are the Simple Mail Transfer Protocol (SMTP) domains that the configuration references. Also record the affected mailbox pair, date range, reproduction time and time zone, and exact error.
1. Reproduce the lookup in the requester's Outlook on the web client with only the target in **Scheduling Assistant**. Test the reverse direction separately if sharing in both directions is intended.
1. Ask the administrators of both tenants to confirm whether the lookup still uses an EWS organization relationship. If a Microsoft 365 Cross-Tenant access policy is in use, follow its [configuration and testing guidance](/exchange/sharing/migrate-to-m365-xtap) instead. A legacy relationship test doesn't validate that policy.

### Inspect the relationships in both tenants

In each tenant, [connect to Exchange Online PowerShell](/powershell/exchange/connect-to-exchange-online-powershell). Then run the [Get-OrganizationRelationship](/powershell/module/exchangepowershell/get-organizationrelationship) cmdlet to inspect the existing configuration:

```powershell
$FormatEnumerationLimit = -1
Get-OrganizationRelationship |
    Format-List Name,DomainNames,Enabled,FreeBusyAccessEnabled,FreeBusyAccessLevel,FreeBusyAccessScope,TargetApplicationUri,TargetAutodiscoverEpr,TargetSharingEpr
```

1. In the requesting tenant, identify the relationship for the target organization's domain. Select it by its actual `Name` or identity; don't assume that the relationship name equals an SMTP domain.
1. Confirm that the `Enabled` and `FreeBusyAccessEnabled` settings permit the intended use.
1. In the target tenant, check the relationship for the requesting organization. Confirm the domains, and the intended `FreeBusyAccessLevel` and `FreeBusyAccessScope` setting.
1. If a scope group is configured, ask the target administrator to verify that the affected mailbox is in the intended scope. Don't remove the scope simply to make the test pass.
1. Compare a failing mailbox pair with a working pair before changing a setting that affects the entire partner organization.

For information about the configuration model and access levels, see [Organization relationships in Exchange Online](/exchange/sharing/organization-relationships/organization-relationships).

### Check federation and endpoint information

1. In the requesting tenant, run the [Get-FederatedOrganizationIdentifier](/powershell/module/exchangepowershell/get-federatedorganizationidentifier) and [Get-Mailbox](/powershell/module/exchangepowershell/get-mailbox) cmdlets to inspect the federation configuration and requester addresses:

   ```powershell
   Get-FederatedOrganizationIdentifier |
       Format-List DefaultDomain,Domains,AccountNamespace
   Get-Mailbox -Identity "requester@contoso.com" |
       Format-List PrimarySmtpAddress,EmailAddresses
   ```

1. Compare the requester's SMTP addresses with the domains listed in the federation configuration. If `DefaultDomain` is configured, verify that the requesting mailbox and the target-side relationship are consistent with that domain. Don't change an organization-wide default or add mailbox addresses as a trial-and-error repair.
1. Run the [Get-FederationInformation](/powershell/module/exchangepowershell/get-federationinformation) cmdlet to get information about the actual target domain:

   ```powershell
   Get-FederationInformation -DomainName "fabrikam.com" |
       Format-List DomainNames,TargetApplicationUri,TargetAutodiscoverEpr
   ```

1. Compare the returned information with the requesting tenant's relationship. Use the endpoint for the target organization's cloud for the comparison. Don't copy a worldwide endpoint into another cloud's relationship.
1. If the failure reports that Autodiscover failed, follow the instructions in [Cross-tenant free/busy fails with an Autodiscover call failed error](cross-tenant-free-busy-discovery-call-failed.md) to resolve the issue.

A blank `TargetSharingEpr` doesn't indicate a configuration error automatically. Exchange can use Autodiscover when no direct EWS endpoint is configured. Populate or replace an endpoint only after you confirm that the current configuration causes the failure.

### Test and correct a confirmed configuration error

1. In the requesting tenant, run the [Test-OrganizationRelationship](/powershell/module/exchangepowershell/test-organizationrelationship) cmdlet with the actual relationship name and requesting mailbox:

   ```powershell
   Test-OrganizationRelationship -Identity "Contoso to Fabrikam" `
       -UserIdentity "requester@contoso.com" -Verbose
   ```

1. Match the failed stage and complete error with the relationship, endpoint, and federation information you collected. An Autodiscover error doesn't, by itself, establish a Domain Name System (DNS) failure.
1. To correct a confirmed relationship error, run the [Set-OrganizationRelationship](/powershell/module/exchangepowershell/set-organizationrelationship) cmdlet. Preserve existing domain entries, access restrictions, and other features that use the relationship.
1. If the failure is an access error, ask the target administrator to inspect the affected calendar by using the [Get-MailboxFolderPermission](/powershell/module/exchangepowershell/get-mailboxfolderpermission) cmdlet:

   ```powershell
   Get-MailboxFolderPermission -Identity "target@fabrikam.com:\Calendar" |
       Format-Table User,AccessRights
   ```

   Use the actual calendar folder name if the mailbox uses a different language. Correct only a permission that conflicts with the approved sharing requirement.

Don't create another relationship, replace the entire domain list, or broaden calendar access merely because a test fails. Don't disable or remove an existing relationship as a migration test without reviewing the other features it supports.

### Verify the resolution

1. Repeat the relationship test with the same requesting mailbox and relationship.
1. In Scheduling Assistant, query the same target and date range. Confirm that the original error is gone and the returned detail matches the intended access.
1. Test the reverse direction separately if both organizations require sharing. Success in one direction doesn't validate the other organization's configuration.
1. Confirm that the correction preserves intended access restrictions and any other features that use the relationship.

If the issue persists, [collect a browser trace for free/busy lookups](collect-free-busy-browser-trace.md) and then [contact Microsoft Support](/microsoft-365/admin/get-help-support). Provide information about the failing direction, exact error, reproduction details, and relevant configuration for both the tenants. Review any trace for sensitive information and share it only through the support request.
