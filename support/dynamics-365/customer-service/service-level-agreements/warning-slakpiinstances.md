---
title: SLA Instances May Be Incorrect Warning Occurs on SLA KPI Instances
description: Learn how to fix the SLA KPI instance workflow warning in Dynamics 365 Customer Service by turning on SLAInstanceMonitoringWarningAndExpiryFlow today.
ms.reviewer: sdas, souravbihani, parthparikh
ms.date: 12/09/2026
ai-usage: ai-assisted
ms.custom: sap:Service Level Agreements\SLA timer is running  even if the case is resolved
---
# A warning message appears on the SLA KPI instances

## Summary

In Dynamics 365 Customer Service, a warning message might appear on records that have service-level agreement (SLA) key performance indicator (KPI) instances, stating that a workflow is turned off. The cause is that the **SLAInstanceMonitoringWarningAndExpiryFlow** cloud flow isn't turned on. This article explains how to turn on the flow in Power Automate, and how to verify that the warning is resolved and the flow runs correctly.

## Symptoms

The following warning message is displayed on entity records:

> The SLA instances may be incorrect because workflow <*workflow ID*> is turned off. Please contact your admin to turn the workflow on.

The *workflow ID* varies from system to system.

This message is a configuration warning about the monitoring flow. Keep the following points in mind:

- The warning isn't the **Nearing Noncompliance** status of an SLA KPI instance.
- The warning doesn't explain why an SLA KPI instance isn't created. The monitoring flow processes an instance after the instance is created. If an instance isn't created, see [An SLA KPI instance isn't created on the entity](sla-kpi-instance-not-created-entity.md).

## Cause

The **SLAInstanceMonitoringWarningAndExpiryFlow** isn't enabled.

## Resolution

If none of the Unified Interface SLAs are activated, activate one to activate the **SLAInstanceMonitoringWarningAndExpiryFlow**. Only a user who has the SLA KPI privileges at a global level for `prvReadSLAKPIInstance` and `prvWriteSLAKPIInstance` can turn the flow off and on.

However, if all the SLAs are active, but the flow is still deactivated, take the following steps:

1. In [Power Automate](https://powerautomate.microsoft.com), go to **My flows** > **Cloud flows**.
2. In **Cloud flows**, select **SLAInstanceMonitoringWarningAndExpiryFlow**.
3. Select **Turn on**.

### Verify recovery

1. Confirm that you're checking **SLAInstanceMonitoringWarningAndExpiryFlow** in the affected environment, and verify that it's turned on. The user who manages it must have the global read and write privileges described earlier.
1. If activation fails, review the displayed error and any connection errors. Don't assume that the flow is enabled.
1. Refresh the affected record and check whether the workflow-turned-off warning still appears.
1. For an existing KPI instance that reaches a warning or failure time in a controlled test, review the monitoring flow's run history and any failed actions. If the flow is enabled but an action fails, investigate the action's error separately.

This recovery doesn't require you to delete or recreate KPI instances or generated SLA flows.

For broader SLA configuration and flow prerequisites, see [Configure service-level agreements](/dynamics365/customer-service/administer/define-service-level-agreements).

## Related content

- [Troubleshoot issues in SLAs](/dynamics365/customer-service/troubleshoot-sla-issues)
- [An SLA KPI instance isn't created on the entity](sla-kpi-instance-not-created-entity.md)
