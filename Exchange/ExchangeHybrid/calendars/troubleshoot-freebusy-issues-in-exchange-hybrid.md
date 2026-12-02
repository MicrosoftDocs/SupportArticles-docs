---
title: Free/busy information is unavailable between Exchange Online and Exchange Server SE
description: Diagnose mailbox representation, hybrid connectors, dedicated application authentication, and endpoint failures in cross-premises availability lookups.
author: cloud-writer
ms.author: meerak
manager: dcscontentpm
ms.reviewer: shanefe
audience: ITPro
ms.topic: troubleshooting
ms.service: exchange-online
ms.custom:
  - sap:Calendaring
  - Exchange Hybrid
  - CSSTroubleshoot
search.appverid: MET150
appliesto:
  - Exchange Online
  - Exchange Server SE
  - Outlook on the web
ms.date: 12/01/2026
ai-usage: ai-assisted
---

# Free/busy information is unavailable between Exchange Online and Exchange Server SE

## Summary

Use this article when the Scheduling Assistant can't retrieve availability between an Exchange Online mailbox and an Exchange Server Subscription Edition (SE) mailbox in the same hybrid Exchange organization. This article doesn't cover availability between two separate Exchange Online tenants. Microsoft 365 Cross-Tenant Access Policy isn't a replacement for the cross-premises configuration described here.

## Symptoms

You experience one or more of the following symptoms:

- A cloud user can't see an on-premises user's availability.
- An on-premises user can't see a cloud user's availability.
- Availability works within each environment but fails across premises.
- The lookup returns an authentication, recipient, endpoint, or connection error.

## Cause

Possible causes include:

- A mailbox's corresponding recipient object has missing or incorrect routing information.
- An intra-organization connector (the configuration used to find the other environment for availability requests) doesn't cover the target domain or uses an incorrect endpoint.
- The dedicated hybrid application, its certificate, its permissions, or its enabled workflow doesn't meet the deployment requirements.
- A network, proxy, certificate, or endpoint configuration prevents the selected workflow from completing.
- An organization relationship used by the deployment doesn't permit the intended availability access.

Different directions can fail for different reasons. A **token** is an authentication credential the application obtains to call a service. Successfully obtaining a token or completing a lookup in one direction doesn't establish that the other direction works.

## Resolution

In the information in this section, the **requester** is the user checking another mailbox's availability. The **target** is the mailbox for which you're checking the availability, **cloud** indicates Exchange Online and **on-premises** indicates your organization's Exchange Server deployment. The requester and target roles switch when you test the reverse direction.

Identify the failing direction and configured authentication workflow before changing anything. Check mailbox representation, connector routing, the dedicated Exchange hybrid application, and connectivity to the endpoints used by that workflow. Mailbox representation indicates the directory entry in one environment that identifies a mailbox hosted in the other environment. The directory entry is a **recipient object** and an **endpoint** is the service URL to which a request is sent.

### Scope the issue and check prerequisites

1. Record the requester, target, actual mailbox location for each, failing direction, affected date range, exact error, and reproduction time and time zone.
1. Test availability between mailboxes within each environment. If the same-environment lookup fails, investigate that failure before treating it as a cross-premises-only problem.
1. Reproduce the cross-premises lookup in the requester's web client. Add only the affected target in **Scheduling Assistant**, and don't send the meeting invitation.
1. Identify whether the deployment uses classic hybrid or the [Microsoft Hybrid Agent](/exchange/hybrid-deployment/hybrid-agent). Don't replace an agent-specific endpoint with a public endpoint from a classic hybrid example.
1. Review [Deploy the dedicated Exchange hybrid app](/exchange/hybrid-deployment/deploy-dedicated-hybrid-app). Confirm the supported server build, application configuration, required application programming interface (API) permissions, feature enablement, and cloud availability for the workflow in use.

The dedicated application can support an Exchange Web Services (EWS)-based or a Microsoft Graph-based hybrid workflow, depending on the supported configuration. Don't enable a workflow in a cloud or server build where the deployment guide doesn't support it, and don't remove EWS permissions if another required feature still uses them.

### Check how each mailbox is represented

The Exchange Online endpoint in the following test example is for Microsoft 365 Worldwide. For another cloud, use the deployment guide's applicable environment and endpoints instead of substituting the worldwide values.

In the **on-premises Exchange Management Shell**, use [Get-Recipient](/powershell/module/exchangepowershell/get-recipient) and [Get-RemoteMailbox](/powershell/module/exchangepowershell/get-remotemailbox) to inspect the cloud target's on-premises representation:

```powershell
Get-Recipient -Identity "cloud@contoso.com" |
    Format-List PrimarySmtpAddress,RecipientTypeDetails,EmailAddresses
Get-RemoteMailbox -Identity "cloud@contoso.com" |
    Format-List PrimarySmtpAddress,RemoteRoutingAddress,EmailAddresses
```

In **Exchange Online PowerShell**, use [Get-MailUser](/powershell/module/exchangepowershell/get-mailuser) to inspect the on-premises target's cloud representation:

```powershell
Get-Recipient -Identity "onpremises@contoso.com" |
    Format-List PrimarySmtpAddress,RecipientTypeDetails,EmailAddresses
Get-MailUser -Identity "onpremises@contoso.com" |
    Format-List PrimarySmtpAddress,ExternalEmailAddress,EmailAddresses
```

1. Confirm that you're inspecting the object for the affected mailbox, not an unrelated contact or duplicate address.
1. Compare the cloud mailbox's `RemoteRoutingAddress` with the remote routing domain configured for your hybrid deployment.
1. Compare the on-premises mailbox's cloud `ExternalEmailAddress` and Simple Mail Transfer Protocol (SMTP) email addresses with the intended on-premises routing information.
1. Correct a confirmed provisioning or synchronization error through the authoritative management environment for that object. Don't create a second mailbox or change addresses merely to test availability.

### Inspect connectors and relationship settings

Use [Get-IntraOrganizationConnector](/powershell/module/exchangepowershell/get-intraorganizationconnector) in both the on-premises shell and Exchange Online PowerShell:

```powershell
Get-IntraOrganizationConnector |
    Format-List Name,Enabled,TargetAddressDomains,DiscoveryEndpoint,TargetSharingEpr
```

1. Identify the connector for the failing direction.
1. Confirm that it is enabled and that its target domains cover the mailbox's intended routing domain.
1. Compare the discovery and sharing endpoints with the deployed hybrid configuration. Preserve the Hybrid Agent endpoint when the deployment uses the agent.
1. Inspect any applicable organization relationship by using [Get-OrganizationRelationship](/powershell/module/exchangepowershell/get-organizationrelationship):

   ```powershell
   Get-OrganizationRelationship |
       Format-List Name,DomainNames,Enabled,FreeBusyAccessEnabled,FreeBusyAccessLevel,FreeBusyAccessScope,TargetAutodiscoverEpr,TargetSharingEpr
   ```

1. Check domains, enabled access, and any target scope against the intended deployment. Correct only a confirmed mismatch by following the applicable hybrid configuration procedure.

Don't disable an intra-organization connector to force another authentication path as a general troubleshooting step. A blank relationship `TargetSharingEpr` isn't, by itself, proof that the endpoint configuration is wrong.

### Check the dedicated hybrid application's authentication

For the on-premises-to-cloud direction, follow **Verify the configuration** in the [dedicated hybrid app deployment guide](/exchange/hybrid-deployment/deploy-dedicated-hybrid-app#verify-the-configuration).

OAuth is the authorization protocol the application uses to access a service with a token instead of a user's password. 

For the documented EWS OAuth test in Microsoft 365 Worldwide, run [Test-OAuthConnectivity](/powershell/module/exchangepowershell/test-oauthconnectivity) from the **on-premises Exchange Management Shell**, using an on-premises mailbox:

```powershell
Test-OAuthConnectivity -Service EWS `
    -TargetUri "https://outlook.office365.com" `
    -Mailbox "onpremises@contoso.com" -Verbose |
    Format-List
```

1. Inspect the result and diagnostic detail. Confirm successful token acquisition with the dedicated application's ID as described in the deployment guide.
1. If authentication fails, match the exact error with the guidance in the error table below. Confirm the application involved before changing a certificate or permissions.
1. If the deployment uses the Graph-based hybrid workflow, separately verify its supported environment, API permissions, and workflow configuration in the deployment guide.

This EWS test isn't a Graph-specific availability test. It runs from the server hosting the shell session and doesn't validate every mailbox server or prove that the original end-to-end availability lookup succeeds.

A **service principal** is the application's identity in the tenant. Don't restore the retired shared-service-principal workflow or upload the OAuth certificate to that principal as a repair for the dedicated application.

### Check the endpoint used by the failing request

For an EWS-based request to an on-premises server, use [Get-WebServicesVirtualDirectory](/powershell/module/exchangepowershell/get-webservicesvirtualdirectory) in the **on-premises Exchange Management Shell** to inspect the configuration:

```powershell
Get-WebServicesVirtualDirectory -ADPropertiesOnly |
    Format-List Identity,InternalUrl,ExternalUrl,ExternalAuthenticationMethods
```

An **EWS virtual directory** holds the server's web service URLs and authentication settings.

1. Compare the actual request endpoint with the connector, relationship, virtual directory, and deployed hybrid configuration. Don't assume that a URL copied from another environment is correct.
1. For Classic hybrid, verify the required Domain Name System (DNS), certificate, firewall, and reverse-proxy configuration for the published endpoint. A reverse proxy forwards incoming requests to the Exchange server.
1. For Modern hybrid, follow the [Hybrid Agent requirements and troubleshooting guidance](/exchange/hybrid-deployment/hybrid-agent). A direct browser test of a different public endpoint doesn't validate the agent path.
1. For outbound failures, check the required connectivity for the configured EWS-based or Graph-based workflow in the dedicated application guide and [Microsoft 365 URLs and IP address ranges](/microsoft-365/enterprise/urls-and-ip-address-ranges).
1. Correlate the failure time with the applicable on-premises server, proxy, or firewall logs. Don't disable authentication, certificate validation, or network protections as a generic test.

### Follow guidance for the exact error

**Autodiscover** is the Exchange service used to find connection settings.

| Error or failed stage | Troubleshooting guidance |
| --- | --- |
| Client assertion signature is invalid or the key isn't found | [Hybrid free/busy client assertion or key error](hybrid-free-busy-client-assertion-key-not-found.md). |
| The user specified by the user-context in the token doesn't exist | [Hybrid free/busy token user not found](hybrid-free-busy-token-user-not-found.md). |
| Autodiscover returns `InvalidUser` | [Hybrid free/busy Autodiscover InvalidUser error](hybrid-free-busy-discovery-invalid-user.md). |
| The request times out | [Hybrid free/busy request timeout](hybrid-free-busy-request-timeout.md). |
| The connection is forcibly closed | [Hybrid free/busy connection forcibly closed](hybrid-free-busy-connection-forcibly-closed.md). |
| Another error | [Resolve free/busy errors in Outlook](/troubleshoot/outlook/calendaring/resolve-free-busy-errors). Confirm that the selected procedure applies to the failing direction and workflow before making changes. |

### Verify the resolution

1. Repeat the original lookup with the same requester, target, and date range.
1. Confirm that Scheduling Assistant returns the intended availability and that the original error is gone.
1. Test the reverse direction independently.
1. Confirm that the correction preserves required hybrid features and security settings. A successful authentication test alone isn't the completion criterion.

If the issue persists, [contact Microsoft Support](/microsoft-365/admin/get-help-support). Provide the failing direction, mailbox representations, hybrid configuration, configured workflow, server version, exact error, and reproduction time and time zone. If a cloud-side browser trace is requested, follow [Collect a browser trace for free/busy lookups](../../ExchangeOnline/calendars/collect-free-busy-browser-trace.md). Review traces and logs for sensitive information and share them only through the support request.
