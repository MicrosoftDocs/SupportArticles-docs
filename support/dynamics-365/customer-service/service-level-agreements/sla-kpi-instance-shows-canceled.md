---
title: SLA KPI instance status shows as Canceled
description: Fix a Canceled SLA KPI instance status in Dynamics 365. Learn why matching Applicable when and Success condition attributes cause cancellation.
ms.reviewer: sdas, souravbihani, parthparikh
ms.date: 12/09/2026
ai-usage: ai-assisted
ms.custom: sap:Service Level Agreements
---
# The SLA KPI instance status shows as Canceled

## Summary

In Dynamics 365 Customer Service, a service-level agreement (SLA) key performance indicator (KPI) instance can show a status of **Canceled**. This article explains the common cause, defining the **Applicable when/from changes** condition and the **Success condition** on the same attribute. It also helps you decide whether a canceled instance is a configuration problem or expected behavior, such as an instance replaced after pause and resume, a changed **Applicable from** value, or a recalculation.

## Symptoms

When you update the target record, so that the **Applicable when/from changes** condition is no longer applicable, the SLA KPI status moves from one of the existing states of **In progress**, **Succeeded**, **Nearing Non-compliance**, or **Expired** to the **Canceled** state. The SLA KPI instance is canceled on the second evaluation because the **Applicable when** condition is no longer met.

Consider the following scenario. You create an SLA with the following conditions and set it as the default SLA:

- **Applicable when/from changes**: The case status equals active.
- **Success condition**: The case status equals resolved.

1. Create a case. The case status is set to **Active** by default, the SLA is applied and the SLA timer starts.
2. Resolve the case. The case status is set to **Resolved**, and the SLA is reevaluated for the **Applicable when/from changes** condition. The SLA KPI instance status will be set to **Canceled**.

## Cause

When you define the **Applicable when/from changes** and **Success condition** on the same attribute, such as **case status**, one of the criteria might not be met, and the SLA KPI instance status will be set to **Canceled**.

> [!NOTE]
> When you define the conditions on the same attribute, a recommendation message is displayed that suggests you don't use the same attribute.

## Resolution

In such scenarios, don't define the **Applicable when/from changes** and **Success condition** on the same attribute.

## Distinguish cancellation from expected instance replacement

For SLAs created in Unified Interface, a **Canceled** instance doesn't always indicate a failure. To decide whether a canceled instance is expected, review what changed on the target record, and then check whether a replacement instance was created.

| What changed | Expected behavior or check | Next step |
|---|---|---|
| The target record no longer meets the SLA item's **Applicable When** condition. | The existing instance can be canceled because the item no longer applies. | Review the condition and the changed field values. For the case-status scenario in this article, avoid using the same attribute for applicability and success. |
| The value of the KPI's **Applicable From** field changes on the target record. | The old instance is canceled and a new instance is created when the SLA is reevaluated for the changed value. | Compare the previous and current **Applicable From** values and check the replacement instance before treating the canceled record as an error. |
| The KPI's **Applicable From** value is null or empty on the target record. | The related KPI instances are canceled. | Populate the intended DateTime value on the target record and verify the resulting SLA evaluation rather than manually recreating KPI instances. |
| A paused KPI instance is resumed. | The old instance is canceled and a new instance is created. | Check the replacement instance rather than treating the old canceled record as an error. See [Configure pause conditions](/dynamics365/customer-service/administer/define-service-level-agreements#create-sla-kpis). |
| A different SLA is applied to the target record. | Only one SLA applies to a record; the previously applied SLA is canceled. | Confirm which SLA should apply. See [Apply SLAs](/dynamics365/customer-service/administer/apply-slas). |
| Explicit recalculation is requested for an active instance. | The documented custom recalculation replaces **In Progress** or **Nearing Noncompliance** instances. It doesn't affect paused or terminal instances. | Check the recalculation path and the replacement instance. See [Enable custom recalculation of SLA KPIs](/dynamics365/customer-service/administer/enable-sla-force-recalculation). |

### Understand how terminal-state recalculation differs from custom recalculation

The terminal states for SLA KPI instances are **Succeeded**, **Canceled**, and **Noncompliant**. By default, the system doesn't reevaluate an instance after it reaches a terminal state. Reevaluation of terminal instances is a separate setting from the explicit recalculation of active instances. Review **Recalculate SLA on terminal status** and the applicable conditions before expecting a terminal instance to be reevaluated. A noncompliant instance doesn't become succeeded merely because its success condition changes, even when the setting is enabled. For more information, see [Recalculate service-level agreements](/dynamics365/customer-service/administer/enable-sla-recalculation).

Don't manually recreate SLA KPI instance records to work around cancellation. Instead, correct the SLA configuration or use the documented lifecycle and recalculation behavior.

## Related content

- [Configure service-level agreements in Dynamics 365 Customer Service](/dynamics365/customer-service/administer/define-service-level-agreements)
- [Apply SLAs](/dynamics365/customer-service/administer/apply-slas)
