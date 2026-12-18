---
title: Incorrect Warning and Failure Duration Times for SLA
description: Troubleshoot incorrect SLA warning and failure times in Dynamics 365 Customer Service. Verify schedules, holidays, and time zones by using a worked UTC example.
ms.reviewer: sdas, souravbihani, parthparikh
ms.date: 12/18/2026
ai-usage: ai-assisted
ms.custom: sap:Service Level Agreements\SLA time calculation not behaving as expected
---
# Warning and failure duration times are incorrect for the SLA

## Summary

In Dynamics 365 Customer Service, a service-level agreement (SLA) key performance indicator (KPI) instance can show warning or failure times that differ from what you expect. Compare the configured durations and customer service schedule with the stored deadlines before investigating a late or failed flow action. Differences can also result from the calendar time zone, the user's display time zone, or legacy daylight saving time behavior. This article provides a working-hours example and guidance for investigating these scenarios.

## Identify calculation differences before troubleshooting flow execution

For a specific KPI instance, record the following inputs:

- The value of the KPI's **Applicable From** field on the target record.
- The SLA item's warning and failure durations.
- The customer service schedule, its time zone, working hours, and breaks.
- The associated holiday schedule.
- The time zone used to display the deadline to the affected user.
- Whether pause/resume, recalculation, or custom time calculation applies to this instance.

Compare the stored **Warning Time** and **Failure Time** with those inputs. A deadline that appears incorrect is a calculation or display question. An action that runs late or fails after the deadline is an execution question; review the associated flow's run history separately.

The **SLAInstanceMonitoringWarningAndExpiryFlow** processes existing KPI instances; disabling this monitoring flow doesn't prevent instance creation. This distinction doesn't apply to every SLA flow: an invalid or inactive action flow on an SLA item can cause the operation that creates or updates the instance to fail. 

For **Workflow must be in Published state**, see [SLA workflow must be in Published state error](sla-workflow-published-state-error.md).
For **Modern flow is not valid for ExecuteWorkflow**, see [SLA modern flow is not valid](sla-modern-flow-not-valid.md).
For **Disabled users cannot access the system**, see [Disabled users cannot access the system error](sla-users-cannot-access-system.md). A disabled or unlicensed flow owner can also cause an SLA flow operation to fail.

For calculation inputs and pause/resume behavior, see [Understand time calculation of SLA KPIs](/dynamics365/customer-service/administer/change-schedules#understand-time-calculation-of-sla-kpis) and [Enable custom time calculation of SLA KPIs](/dynamics365/customer-service/administer/enable-sla-custom-time-calculation).

### Worked example: working hours, a weekend, and a holiday

This example uses the following explicit assumptions:

| Input | Value |
|---|---|
| Calendar and user display time zones | UTC |
| Working hours | Monday through Friday, 09:00-17:00, with no breaks |
| Holiday | Monday, November 23, 2026, is a full-day holiday |
| **Applicable From** value | Friday, November 20, 2026, at 10:00 UTC |
| Warning duration | 8 working hours |
| Failure duration | 12 working hours |
| Pause/resume and custom time calculation | Neither applies |

Seven working hours remain on Friday, from 10:00 to 17:00. Saturday and Sunday aren't working days, and Monday is a holiday. Counting resumes on Tuesday, November 24, at 09:00 UTC:

- One more working hour reaches the warning duration, so the expected **Warning Time** is Tuesday at 10:00 UTC.
- Five more working hours reach the failure duration, so the expected **Failure Time** is Tuesday at 14:00 UTC.

The elapsed calendar time is longer than the configured working duration because nonworking periods aren't counted. This UTC example doesn't illustrate a daylight-saving transition. For the published calculation example and schedule guidance, see [Understand time calculation of SLA KPIs](/dynamics365/customer-service/administer/change-schedules#understand-time-calculation-of-sla-kpis).

## Scenario 1: Some SLAs don't take into account daylight saving time for the warning and failure duration

This issue might occur when warning and failure duration times don't consider daylight saving time for the service-level agreement (SLA) in Omnichannel for Customer Service.

### Cause

If your SLA was created in the web client that's now deprecated, the business schedule calendar doesn't support daylight saving time.

### Resolution

To use the daylight saving time functionality and many other new features, migrate your SLAs created in the web client to Unified Interface. For more information, see [Migrate automatic record creation rules and service-level agreements](/dynamics365/customer-service/migrate-automatic-record-creation-and-sla-agreements).

## Scenario 2: An SLA KPI instance shows a difference in Failure Time and Warning Time

By default, SLAs in the **Succeeded** and **Non-compliance** terminal statuses aren't reevaluated when the success condition changes, and they can't be paused or resumed.

### Cause

The **Failure Time** and **Warning Time** of the `slakpiinstance` are calculated based on the time zone used in the SLA calendar.

If the calendar time zone differs from the end user's time zone, the calculation is made based on the calendar time zone, and the user might see a difference.

:::image type="content" source="media/warning-failure-times-incorrect-sla/sla-kpi-instance-different-ft-wt.png" alt-text="Screenshot that shows the Set local time zone option in Set Personal Options.":::

:::image type="content" source="media/warning-failure-times-incorrect-sla/sla-customer-service-schedule.png" alt-text="Screenshot that shows an SLA customer service schedule.":::

### Resolution

Compare the calculated deadline and the user's displayed value in the same time zone before concluding that the calculation is incorrect. Different local-time representations don't by themselves indicate an incorrect deadline. If users should see times in the calendar's working-hours time zone, set their time zone to match. For more information, see [Understand time calculation of SLA KPIs](/dynamics365/customer-service/change-schedules#understand-time-calculation-of-sla-kpis).
