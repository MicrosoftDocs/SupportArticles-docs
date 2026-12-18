---
title: SLA Modern Flow is Not Valid for ExecuteWorkflow Error
description: Fix the "Modern flow is not valid for ExecuteWorkflow" error when an SLA flow runs in Dynamics 365 Customer Service. Turn the flow off and on to restore it.
ms.reviewer: sdas, souravbihani, parthparikh
ms.date: 12/18/2026
ai-usage: ai-assisted
ms.custom: sap:Service Level Agreements\Issue related to SLA flow
---
# "Modern flow is not valid for ExecuteWorkflow" error in an SLA flow

## Summary

The "Modern flow is not valid for ExecuteWorkflow" error occurs when an SLA modern flow in Dynamics 365 Customer Service fails because the callback registrations are missing from the flow. This article explains how to identify the affected flow by using the flow ID in the error message, turn the flow off and then on in Power Automate, and verify that the error no longer occurs. It also helps you distinguish this error from related SLA flow errors so that you don't make unnecessary changes to your SLA configuration.

## Symptoms

An SLA modern flow fails with the following error:

> Modern Flow [flow ID] is not valid for ExecuteWorkflow.

## Cause

This issue occurs because the callback registrations are missing from the flow.

## Resolution

To solve this issue, turn off and then turn on the SLA modern flow.

### Before you turn the flow off and on

Complete the following checks before you change the flow:

- Confirm that you're in the environment where the error occurred.
- Identify the flow by the ID in the error message. Apply the following recovery only to that flow.
- If the affected flow is an SLA action flow or **SLAInstanceMonitoringWarningAndExpiryFlow**, ensure the user who turns the flow off and on has SLA KPI privileges at a global level for `prvReadSLAKPIInstance` and `prvWriteSLAKPIInstance`.

### Check related SLA flow errors

A disabled **SLAInstanceMonitoringWarningAndExpiryFlow** doesn't prevent KPI instance creation. However, an invalid or inactive action flow on the SLA item can cause the operation that creates or updates the instance to fail. If no instance is created, review the action-flow error rather than assuming that the monitoring flow caused the failure. To check for missing-instances, see [An SLA KPI instance isn't created on the entity](sla-kpi-instance-not-created-entity.md).

For **Workflow must be in Published state**, see [SLA workflow must be in Published state error](sla-workflow-published-state-error.md).

A disabled or unlicensed flow owner can also cause an SLA flow operation to fail. For **Disabled users cannot access the system**, see [Disabled users cannot access the system error](sla-users-cannot-access-system.md).

### Turn off and turn on the flow

Follow these steps to turn off or turn on a flow:

1. Sign in to [Power Automate](https://make.powerautomate.com/) as a user who has the permissions to edit a flow.

2. Select the right environment from **Environments** in the upper-right corner.

    :::image type="content" source="media/sla-modern-flow-not-valid/environment.png" alt-text="Screenshot shows the environment selection." border="false":::

3. Select **Solutions** from the left menu.

    :::image type="content" source="media/sla-modern-flow-not-valid/solutions.png" alt-text="Screenshot shows the Solutions option in the left menu.":::

4. Select **Default Solution** from the solutions list.

    :::image type="content" source="media/sla-modern-flow-not-valid/default-solution.png" alt-text="Screenshot shows the Default Solution in the solutions list.":::

5. Select **Cloud flows** from the left menu.

    :::image type="content" source="media/sla-modern-flow-not-valid/cloud-flows.png" alt-text="Screenshot shows the Cloud flows option in the left menu." border="false":::

6. To get the affected flow name, initiate an Open Data Protocol (OData) call by using the affected flow ID from the error, and then search the flow name in Power Automate.

   `<organization_url>/api/data/v9.1/workflows(<modern_flow_id_visible_in_error>)`

    For example:

   `"name": "Set default CDS entity workstream rule",`

   :::image type="content" source="media/sla-modern-flow-not-valid/flow-name.png" alt-text="Screenshot shows how to identify the flow name through an OData call." border="false":::

7. Select the respective flow, and then select **Turn off** and then **Turn on** from the top menu.

    If you aren't sure about the flow name, select any one of the listed flows, replace the flow ID (you can get it from the error message) in the URL from the browser's address bar, and press <kbd>Enter</kbd>. Then, select **Turn off** and then **Turn on** from the top menu.

    Here's a sample URL where you need to replace the flow ID, which is immediately after "flows" in the address:

    `https://make.powerautomate.com/environments/Default-00000000-0000-0000-0000-000000000000/solutions/00000000-0000-0000-0000-000000000000/flows/[flow ID]/details?utm_source=solution_explorer`

    :::image type="content" source="media/sla-modern-flow-not-valid/turn-on-turn-off-cloud-flow.png" alt-text="Screenshot shows how to turn off or turn on a flow." border="false":::

### Verify recovery

1. Confirm that the affected flow is turned on. If turning it on fails, record the activation error and review any connection errors shown in Power Automate.
1. Reproduce the operation that originally failed by using a test record, and confirm that the **Modern flow is not valid for ExecuteWorkflow** error no longer occurs.
1. Review the affected flow's run history to determine whether the operation completed. If the flow runs but an action fails, investigate that action's error separately from the callback-registration error.

### Don't delete or recreate generated SLA flows

Don't delete or recreate generated SLA flows as a generic recovery step. The SLA configuration guidance recommends preserving the predefined flow structure. For more information, see [Configure actions for the SLA item](/dynamics365/customer-service/administer/define-service-level-agreements#configure-actions-for-the-sla-item).

If this resolution doesn't work, contact [Microsoft Support](https://dynamics.microsoft.com/support/) for further assistance. Include the environment, affected flow ID, exact error, and the result of the recovery steps.

## Related content

- [Troubleshoot Dynamics 365 Customer Service issues](/dynamics365/customer-service/troubleshoot-sla-issues#service-level-agreements-slas)
- [An SLA isn't applied to a case in Dynamics 365 Customer Service](sla-not-getting-applied.md)