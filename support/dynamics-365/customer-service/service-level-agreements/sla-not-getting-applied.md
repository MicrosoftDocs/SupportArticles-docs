---
title: SLA Not Applied to a Case in Dynamics 365 Customer Service
description: Troubleshoot why a service-level agreement (SLA) isn't applied to a case in Dynamics 365 Customer Service. Run these ordered checks and fix configuration issues.
ms.date: 12/09/2026
ai-usage: ai-assisted
ms.reviewer: sdas, souravbihani, parthparikh
ms.custom: sap:Service Level Agreements\Issue with importing or exporting or upgrading SLA
---
# SLA isn't getting applied to a case

## Summary

In Dynamics 365 Customer Service, a service-level agreement (SLA) might not be applied to a case because of an assignment problem, a configuration gap, a migration issue, or a setting that disables SLAs. This article provides an ordered checklist to find the cause quickly. It also describes eight scenarios, including the cause and resolution for each. Use it when a case has no SLA, no SLA timer, or an error when the SLA is applied.

## Start with these checks

Follow the checks in order before you change SLA configuration.

| Check | If the check fails |
|---|---|
| Are SLAs enabled for the organization? | Check **Disable SLAs** as described in [Scenario 6](#scenario-6-the-disable-slas-in-the-service-configuration-settings-isnt-set-to-no). |
| Is an active SLA assigned by the intended method? | Check automatic or manual assignment, the entitlement associated with the case, or default fallback. See [Apply SLAs](/dynamics365/customer-service/administer/apply-slas). Entitlement-based assignment applies to cases, not other SLA-enabled entities. |
| If no other method assigns the SLA, is the intended default active and selected? | Follow [Scenario 1](#scenario-1-default-sla-isnt-set). A default isn't required when another method already assigns the SLA. |
| Does the KPI's **Applicable From** field contain a value on the case? | Follow [Scenario 2](#scenario-2-the-sla-kpi-applicable-from-field-value-is-null). |
| Does the case match the SLA item's **Applicable When** conditions? | Follow [Scenario 3](#scenario-3-the-sla-items-applicable-when-conditions-and-entity-conditions-dont-match). If the SLA was migrated, also check [Scenario 4](#scenario-4-you-cant-update-the-sla-items-applicable-when-condition-during-the-migration-from-legacy-to-unified-interface). |
| Does applying the SLA produce a specific error? | Follow the matching error scenario below rather than resetting unrelated configuration. |

If an SLA is assigned but no KPI instance is created, see [An SLA KPI instance isn't created on the entity](sla-kpi-instance-not-created-entity.md).

For an entity other than Case, first check [Enable entities for service-level agreements](/dynamics365/customer-service/administer/enable-entities-service-level-agreements).

## Scenario 1: Default SLA isn't set

### Cause

When a case relies on default fallback, an SLA won't be applied if no default SLA is set and no other assignment method supplies one. A default SLA isn't mandatory when an SLA is assigned automatically, manually, or through the case's entitlement.

### Resolution

If you want to use the default fallback, set an active SLA as the default by following these steps:

1. In Customer Service admin center, go to **Service Level Agreements**.
2. Select **Service terms** in **Operations**. The Service terms page appears.
3. In the **Service-level agreements (SLAs)** section, select **Manage**.
4. Select the required SLA and then select the **Set As Default** option from the ribbon.

## Scenario 2: The SLA KPI "Applicable From" field value is null

### Cause

Migration tool might fail to set the SLA KPI **Applicable From** field value during the [migration to Unified Interface](/dynamics365/customer-service/migrate-automatic-record-creation-and-sla-agreements#migrate-automatic-record-creation-rules-and-service-level-agreements). Or, the SLA KPI **Applicable From** field is set to a custom field that isn't set to any value.

### Resolution

Make sure that the SLA KPI **Applicable From** field value isn't set to null. It should be set to some values. Learn more in [Create SLA KPIs](/dynamics365/customer-service/administer/define-service-level-agreements#create-sla-kpis).

## Scenario 3: The SLA item's "Applicable when" conditions and entity conditions don't match

### Cause

The SLA item's **Applicable when** conditions and entity conditions don't match due to one of the following issues:

- The string value doesn't match for attributes.
- Different attributes with the same name are used in the SLA items.
- The **Option Set** text value is the same, but the GUID is different.

### Resolution

Check the SLA item's **Applicable when** conditions and entity conditions to ensure the issues mentioned earlier don't occur.

## Scenario 4: You can't update the SLA item's "Applicable when" condition during the migration from legacy to Unified Interface

### Cause

After the migration of SLA from legacy to Unified Interface, it may fail to fill the **Applicable when** condition for an SLA item.

### Resolution

Ensure that the SLA item's **Applicable when** condition isn't empty after you migrate the SLA from legacy to Unified Interface.

## Scenario 5: The "SdkMessageProcessing steps must be in active state" error occurs

### Cause

The `SdkMessageProcessing` steps might be in an inactive state.

### Resolution

Activate the following `SdkMessageProcessing` steps if they're in a draft or inactive state.

- `PreOperationIncidentCreateEntitlement` (6742a23a-7102-e711-8112-00155db32104)
- `PreOperationIncidentUpdateEntitlement` (9e1588ed-62ff-e611-810f-00155db32104)
- `PostOperationIncidentUpdateEntitlement` (a468c44e-c204-e711-80ca-02155dc812c3)
- `PostOperationIncidentCreateEntitlement` (8fbadfbe-c104-e711-80ca-02155dc812c3)

To search for the `SdkMessageProcessing` steps, follow these steps:

1. Go to **Customizations**.
2. Select **Customize the System** > **SDK Message Processing Steps**.
3. Search for the `SdkMessageProcessing` steps mentioned earlier.
4. Select the **Activate** button if the steps are in **Deactivated** state.

## Scenario 6: The "Disable SLAs" in the "Service Configuration Settings" isn't set to "No"

### Cause

The **Disable SLAs** setting in the **Service Configuration Settings** might be set to **Yes**.

### Resolution

Check the **Disable SLAs** setting in the **Service Configuration Settings**. If it's set to **Yes**, change it to **No**. For more information, see [Service Configuration Settings](/power-platform/admin/system-settings-dialog-box-service-tab).

## Scenario 7: The "Workflow must be in Published state" or "Action must be in published State" error occurs

### Cause

The workflow might be in a draft or inactive state.

### Resolution

Activate the flow for the SLA item if it's in an inactive state. For more information about how to activate a flow, see ["Modern flow is not valid for ExecuteWorkflow" error](sla-modern-flow-not-valid.md).

## Scenario 8: The "Empty Calendar schedule. Check if Working Hours are set properly" error occurs

### Cause

This issue occurs because the SLA item's working hours are associated with a calendar that's configured to use a legacy web client calendar interface. As a result, the SLA isn't applied to the backdated **Applicable From** condition in Unified Interface. Check if the SLA item's working hours are configured with a legacy web client calendar.

### Resolution

Create a calendar in Unified Interface and change it in the SLA item. Or, open the legacy calendar in Unified Interface and then select **Save and Close**. For more information, see [Setting up Calendar](/dynamics365/customer-service/create-customer-service-schedule-define-work-hours).

## Related content

- [Apply SLAs](/dynamics365/customer-service/administer/apply-slas)
- [Configure service-level agreements in Dynamics 365 Customer Service](/dynamics365/customer-service/administer/define-service-level-agreements)
- [Enable entities for service-level agreements](/dynamics365/customer-service/administer/enable-entities-service-level-agreements)
- [An SLA KPI instance isn't created on the entity](sla-kpi-instance-not-created-entity.md)
