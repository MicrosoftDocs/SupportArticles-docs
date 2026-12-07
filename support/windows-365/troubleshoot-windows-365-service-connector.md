---
title: Troubleshoot Windows 365 service connector issues
description: Troubleshoot deployment, managed identity, permission, and Azure Key Vault issues for a Windows 365 service connector (preview).
manager: dcscontentpm
ms.date: 12/07/2026
ms.topic: troubleshooting
ms.custom:
- sap:Azure Network Connection\VNET Setup and Config Issues
- pcy:WinComm User Experience
ms.collection:
- M365-identity-device-management
- tier2
ai-usage: ai-assisted
appliesto:
- ✅ <a href=https://learn.microsoft.com/lifecycle/products/windows-365 target=_blank>Supported versions of Windows 365</a>
---

# Troubleshoot Windows 365 service connector issues

> [!IMPORTANT]
> The Windows 365 service connector is in preview. Preview features can change before general availability and might have limited regional or cloud availability.

## Summary

A Windows 365 service connector uses a managed identity to let Windows 365 access supported resources in your Azure subscription. If your service connector isn't working correctly, first make sure that it provisioned successfully and has one supported managed identity.

If deployment, identity, permission, or Azure Key Vault configuration is incomplete, Windows 365 might not be able to attach the connector. It also might not be able to retrieve the domain-join password for a hybrid Microsoft Entra join Azure network connection (ANC). Review the following sections to learn whether your issue is documented.

## Service connector deployment or managed identity update fails

A service connector must provision successfully and have one supported managed identity before Windows 365 can use it. During the preview, configure either a system-assigned managed identity or a user-assigned managed identity, but not both.

If deployment or an identity update fails, make sure that:

- The service connector is in a supported Azure subscription, resource group, and region.
- Exactly one managed identity is enabled.
- A user-assigned identity, if you use one, still exists and is attached to the service connector.
- The Azure deployment completed successfully, and the service connector provisioning state is successful.
- Azure Policy or a resource lock isn't blocking creation or updates of the service connector or its managed identity.

## Service connector can't be attached to a Windows 365 configuration

An administrator might be able to view and select a service connector but still be unable to attach it to a Windows 365 configuration. Selecting the resource doesn't grant permission to attach it.

To resolve this issue, make sure that the signed-in administrator has one of the following permissions on the selected connector:

- Windows 365 Service Connector User
- Windows 365 Service Connector Administrator
- A custom Azure role that includes `Microsoft.Windows365/serviceConnectors/attach/action`

After you assign the role, allow time for Azure role-based access control (RBAC) changes to propagate. Then, try the operation again.

## Windows 365 can't read the domain-join password from Azure Key Vault

For an ANC that uses a customer-managed Azure Key Vault, Windows 365 retrieves the domain-join password by using the managed identity assigned to the service connector. The managed identity must be able to read the selected secret, and the Key Vault network configuration must allow the request.

If Windows 365 can't read the Key Vault secret, make sure that:

- The service connector managed identity has a role that permits reading secret values, such as Key Vault Secrets User, at the required scope.
- The role assignment is applied to the service connector managed identity, not only to the signed-in administrator.
- The Key Vault firewall and networking settings allow Windows 365 service access.
- The selected Key Vault and secret still exist.
- Azure RBAC changes have finished propagating.

## Customer Key Vault accessibility health check fails

The **Customer Key Vault accessibility** health check verifies that Windows 365 can use the selected service connector to access the configured domain-join password secret. If this required check fails, the ANC isn't healthy and new provisioning might be blocked.

If the check fails, make sure that:

- The selected secret exists in the configured Key Vault.
- The latest secret version is enabled.
- The latest secret version hasn't expired.
- The secret value isn't empty.
- The secret contains the current password for the Active Directory domain-join account.
- The service connector exists, provisioned successfully, and has a supported managed identity.

After you correct the configuration, retry the ANC health check.

## Additional help for Windows 365 service connector issues

If the problem continues after you correct the configuration, retry the service connector operation or the ANC health check. If it still fails, contact Microsoft Support and include the following information:

- The service connector name, subscription, resource group, and Azure region.
- The managed identity type: system-assigned or user-assigned.
- The service connector provisioning state and any Azure deployment error.
- The applicable Azure role assignments and their scopes.
- The ANC name and the failed or warning health-check details.
- The correlation ID and approximate time of the failure.

## Next steps

- [Azure network connection health checks](health-checks.md)
- [Troubleshoot Azure network connections](troubleshoot-azure-network-connection.md)
<!-- TODO: Add links to the Windows 365 service connector overview and deployment articles when they're published. -->
