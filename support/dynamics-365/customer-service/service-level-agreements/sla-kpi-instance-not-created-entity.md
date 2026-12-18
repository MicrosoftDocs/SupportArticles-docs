---
title: SLA KPI instance isn't created on the entity
description: Troubleshoot scenarios where a service-level agreement (SLA) KPI instance isn't created on the entity or the instance exists but isn't displayed.
ms.reviewer: sdas, v-psuraty, parthparikh
ms.date: 12/18/2026
ai-usage: ai-assisted
ms.custom: sap:Service Level Agreements
---
# An SLA KPI instance isn't created on the entity

## Summary

This article helps you troubleshoot why a service-level agreement (SLA) KPI instance isn't created on an entity in Microsoft Dynamics 365 Customer Service, even though the SLA is enabled for that entity. It explains how to tell a missing SLA KPI instance apart from an instance that exists but doesn't appear on the record's form, and lists the checks you can run to restore SLA KPI instance creation on the record.

## Symptoms of a missing SLA KPI instance

An SLA KPI instance isn't created on the entity on which the SLA is enabled.

## Resolution

First distinguish an instance that doesn't exist from an instance that exists but isn't displayed on the record's form. If the related instance exists, check the KPI lookup field and the timer control on the form. See [Configure service-level agreements](/dynamics365/customer-service/administer/define-service-level-agreements#prerequisites).

### SLA KPI instance isn't created

If an SLA KPI instance isn't created, follow these steps in order:

1. Confirm that the target entity is enabled for SLAs and that an active SLA is applied to the record. See [Enable entities for service-level agreements](/dynamics365/customer-service/administer/enable-entities-service-level-agreements) and [Apply SLAs](/dynamics365/customer-service/administer/apply-slas).

1. Check that the record satisfies the **Applicable When** conditions for at least one item of the applied SLA. If a condition uses a lookup, compare record IDs rather than only the displayed text. A contact with the same name but a different GUID doesn't satisfy a condition referencing the other contact.

1. Confirm that the SLA KPI referenced by the matching item is active. See [Create SLA KPIs](/dynamics365/customer-service/administer/define-service-level-agreements#create-sla-kpis).

1. Check the KPI's **Applicable From** field. The field must be a DateTime field, and its value must be populated on the target record. A field selected in the KPI configuration isn't sufficient if the record's value is empty.

1. If the operation reports **Workflow must be in Published state** or **Modern flow is not valid for ExecuteWorkflow**, investigate the SLA item's action flow. An invalid or inactive action flow can cause the operation that creates or updates the KPI instance to fail. See [SLA workflow must be in Published state error](sla-workflow-published-state-error.md) and [SLA modern flow is not valid](sla-modern-flow-not-valid.md). A disabled or unlicensed flow owner can also cause an SLA flow operation to fail. For **Disabled users cannot access the system**, see [Disabled users cannot access the system error](sla-users-cannot-access-system.md).

1. In the SLA form, review any in-product notifications about disabled out-of-the-box dependencies and activate the disabled components identified by those notifications. Check the role and privilege requirements for the affected user and address any identified permission issue rather than changing unrelated components. See [SLA prerequisites](/dynamics365/customer-service/administer/define-service-level-agreements#prerequisites).

> [!NOTE]
> A disabled **SLAInstanceMonitoringWarningAndExpiryFlow** isn't a cause of missing KPI instance creation. This monitoring flow processes existing instances; the same statement doesn't apply to the SLA item's action flow. If the instance exists but its warning or expiry processing has a flow warning, see [A warning message appears on the SLA KPI instances](warning-slakpiinstances.md).

### SLA KPI instance exists but isn't displayed

Verify that the KPI field is a lookup on the target entity that relates to an SLA KPI instance, and check that the form displays the intended lookup and timer control. A missing lookup on the target entity doesn't by itself prevent the instance from being created. See [Configure target entities](/dynamics365/customer-service/administer/define-service-level-agreements#prerequisites).

## Related content

- [An SLA isn't applied to a case in Dynamics 365 Customer Service](sla-not-getting-applied.md)
- [SLA KPI instance status shows as Canceled](sla-kpi-instance-shows-canceled.md)
- [Service Level Agreements (SLAs) troubleshooting articles](/dynamics365/customer-service/troubleshoot-sla-issues#service-level-agreements-slas)