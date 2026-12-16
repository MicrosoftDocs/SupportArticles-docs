---
title: Troubleshoot Recurrence trigger schedules in Azure Logic Apps
description: Troubleshoot Recurrence trigger schedules in Azure Logic Apps. Resolve missed runs, unexpected start times, and daylight saving shifts with these steps.
ms.service: azure-logic-apps
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: shakrish, xuehongg
ms.topic: troubleshooting
ms.date: 12/15/2026
ai-usage: ai-assisted
---
# Troubleshoot Recurrence trigger schedules in Azure Logic Apps

## Summary

This article helps you troubleshoot Recurrence trigger schedules in Azure Logic Apps. Learn why a trigger might not fire as expected, and follow steps to diagnose and resolve scheduling issues in *Consumption* and *Standard* stateful workflows.

The built-in Recurrence trigger starts a workflow according to a configured schedule. When a run is missing or starts at an unexpected time, the cause might be workflow enablement, the first start time, an interval or calendar setting, or the way the schedule handles time zones.

> [!NOTE]
> The built-in Recurrence trigger isn't supported in Standard stateless workflows. Other trigger types and failures after a workflow starts are outside this article.

## Before you troubleshoot

Record the affected workflow, the expected firing time, the actual observation, and the time zone used by the business schedule. Keep the Coordinated Universal Time (UTC) equivalent of each incident time so that you can compare it with history records.

In the [Azure portal](https://portal.azure.com), do the following:

1. Open the correct subscription and logic app resource. For Standard, open **Workflows** and select the affected stateful workflow.
1. Open the workflow designer and select the **Recurrence** trigger. Inspect its frequency, interval, start time, time zone, and advanced scheduling options. Available labels depend on the selected frequency.
1. Review the workflow's trigger history for the incident window. Where available, record the scheduled time, check status, actual start time, and associated run ID.
1. Review the resource's **Activity log** and your deployment records for enablement, disablement, restarts, or schedule changes near the incident. Activity Log records aren't a substitute for trigger history.

You need permission to view the workflow and its history, and appropriate edit permission to change its schedule. An access error doesn't establish a Recurrence failure. Use an authorized operator rather than granting broad permissions as a speculative repair.

> [!IMPORTANT]
> A schedule change can start real business processing. Confirm the intended calendar and get the appropriate operational approval before saving changes or enabling a workflow. Keep the previous approved configuration. For deployment-managed workflows, update the source configuration through the existing release process so a later deployment doesn't overwrite the correction.

Don't use a manual trigger run or a resubmission as proof that the automatic schedule works. These actions can repeat business processing without testing the scheduled firing.

## No run appears at the expected scheduled time

### Symptoms

The workflow doesn't have a run at the time you expected based on its configured schedule. This condition can occur even if the Recurrence trigger is correctly configured and the workflow is enabled.

### Cause

A missing run doesn't necessarily mean that the Recurrence service failed. The workflow might be disabled, a Standard app might be stopped, or the deployed calendar might not include the expected time. A future start time can also mean that the first firing isn't due yet.

In Standard, the app and the individual workflow have separate execution controls. A running app doesn't prove that the selected workflow is enabled. Missing or expired history also doesn't prove that no firing occurred.

### Solution

Follow these steps:

1. Confirm that the Consumption logic app is enabled. For Standard, confirm that the app is running and that the selected workflow is enabled. If a workflow-specific FlowState setting explicitly disables the workflow, have the configuration owner correct it through the approved configuration process.
1. If execution was stopped intentionally, confirm that it's safe to resume. Starting a Standard app can affect every workflow hosted in that app.
1. Inspect the Recurrence frequency and interval. For example, an interval of two with a frequency of **Day** means every two days, not every day.
1. Compare the configured start time and calendar with the disputed slot. Check the date as well as the hour, minute, and any selected weekdays.
1. Review trigger history for that exact slot. A successful firing associated with a run ID establishes that the trigger fired. Later workflow failures need separate troubleshooting.
1. If the definition is correct and the workflow was enabled, but a due slot still has an unexplained failed or missing check, use the guidance in [Collect evidence for an unresolved Recurrence issue](#collect-evidence-for-an-unresolved-recurrence-issue).

Observe the next eligible scheduled slot without manually invoking the trigger. Confirm that trigger history shows the expected firing and its associated run. Don't repeatedly restart or enable the workflow to try to generate a successful scheduled run.

## The workflow runs immediately after saving or enabling it

### Symptoms

The workflow appears to run immediately after you save or enable it, even if you set the schedule for a later time. This behavior can create confusion, as it can seem like an extra or unexpected run occurred.

### Cause

Without an explicit start time, the first recurrence can run immediately when you save or deploy the workflow. Enabling a Consumption workflow with no start time can also cause an immediate firing. Don't treat an advanced daily or weekly calendar as a replacement for an explicit future start when delayed activation is required.

This behavior can look like an extra scheduled run, especially when deployment takes place shortly before the next intended calendar slot.

### Solution

Follow these steps:

1. Compare the first firing with the workflow's deployment and enablement times.
1. Inspect the Recurrence **Start time**. If it's absent and immediate activation explains the observation, determine whether that behavior is acceptable.
1. If the workflow must not start immediately, set an explicit future start time consistent with the intended schedule and time zone.
1. Allow the scheduling lead time as described in [The first future recurrence is skipped](#the-first-future-recurrence-is-skipped).
1. Save the approved configuration or release it through the workflow's normal deployment process. Don't disable and re-enable the workflow as a substitute for correcting its start time.

Confirm that the deployed start time is the approved future value, then observe the first eligible slot. Verify that the change didn't introduce unintended immediate firing.

## The first future recurrence is skipped

### Symptoms

The workflow doesn't trigger at the first scheduled recurrence after a future start time, even though the schedule appears to be correctly configured.

### Cause

For a recurrence with a future start, scheduling too close to the first intended slot can cause that first recurrence to be skipped. Microsoft documents setup lead times of at least 24 hours for **Day**, seven days for **Week**, and one month for **Month**.

Insufficient lead time is a possible explanation only when deployment or change records establish when the current schedule was configured. A resource's last-modified timestamp alone doesn't prove when a particular recurrence became active.

### Solution

Follow these steps:

1. Identify the frequency, configured future start, and time at which the current schedule was saved or deployed.
1. Compare that interval with the documented setup lead time.
1. If the schedule was configured too late, observe the next eligible recurrence rather than assuming a platform outage from the first missed slot alone.
1. If a replacement future start is required, choose one that allows the full lead time after the configuration change completes. Preserve the intended frequency and calendar.
1. If records show that the full lead time was met, continue investigating enablement, calendar selection, and trigger history instead of treating lead time as a confirmed cause.

After the next eligible slot, confirm the firing in trigger history. Changing a start time only verifies configuration. It doesn't demonstrate that a future firing has occurred.

## A daily run shifts by one hour when daylight saving time changes

### Symptoms

The workflow runs at a consistent UTC time, but the local time shifts by one hour when daylight saving time starts or ends.

### Cause

A fixed UTC time and a fixed local time are different requirements. If a workflow runs at the same UTC hour throughout the year, its displayed local time can move when the local region enters or leaves daylight saving time.

To keep a fixed local time, the Recurrence must use the intended named time zone and calendar. A time-zone name such as **Pacific Standard Time** includes that zone's daylight saving rules despite the "Standard" notation. A start time ending in `Z` is UTC and takes precedence over a selected time zone.

### Solution

Follow these steps:

1. Confirm whether the business requirement is a fixed local time or a fixed UTC time.
1. For exactly one daily local time, set **Frequency** to **Day** and **Interval** to **1**.
1. Select the intended Windows time zone in **Time zone**.
1. Explicitly select the required hour and minute in the advanced schedule options.
1. If setting a future start, specify a local date and time without a trailing `Z` or numeric offset, together with the selected time zone. Allow the required setup lead time.
1. For a weekly schedule, retain **Week** and the intended weekdays rather than converting it to a daily schedule.
1. If fixed UTC is intentional, keep the UTC schedule and document that local display times can change seasonally. Don't change a correct UTC schedule merely to keep its local display unchanged.

Compare scheduled times with the intended local hour using the UTC offset applicable on each incident date. For a fixed local schedule, the UTC hour can change while the local hour remains constant. A successful run today doesn't prove behavior at a future clock transition.

## Runs drift or occur on unexpected days or at unexpected times

### Symptoms

The workflow runs at unexpected times or on unexpected days, not following the intended calendar schedule.

### Cause

Frequency and interval define the spacing of a recurrence, while advanced scheduling options constrain its calendar times. An interval-only recurrence isn't equivalent to a fixed local calendar schedule. If explicit hours or minutes are omitted, future runs can inherit the corresponding component from the first run, and interval-based schedules can drift.

Multiple selected hours and minutes also create more slots than expected if they are mistaken for paired values. Selecting hours 09 and 17 and minutes 00 and 30 creates slots at 09:00, 09:30, 17:00, and 17:30, not just 09:00 and 17:30.

### Resolution

Follow these steps:

1. Write down the intended calendar in plain language, including weekends, weekdays, time zone, and every daily firing time.
1. Check that the selected frequency and interval express that requirement.
1. For a fixed daily calendar, explicitly select the intended hours and minutes. For a weekly calendar, also select the intended weekdays.
1. Review every combination of selected hours and minutes. If the requirement can't be expressed by those combinations, have the workflow owner design an appropriate schedule rather than adding unintended slots.
1. Retain the intended schedule type. Don't convert a weekly, monthly, multiple-time, or interval-based requirement into one daily time as a generic repair.
1. Save the approved settings and make the same correction in the deployment source, where applicable.

Compare the next scheduled slots with the written calendar. Check actual history after an eligible slot. An apparently correct designer configuration alone doesn't prove execution.

## Missed runs don't reappear after the workflow is enabled

### Symptoms

The workflow doesn't automatically execute missed scheduled slots after being re-enabled. Users might notice gaps in the run history that correspond to the period when the workflow was disabled.

### Cause

The built-in Recurrence trigger doesn't replay every scheduled slot missed while a workflow was disabled or stopped. Resuming the workflow doesn't automatically recover business work associated with those past slots.

Moving the start time backward doesn't turn Recurrence into a historical-work replay mechanism.

### Solution

Follow these steps:

1. Confirm the disabled or stopped interval from operational and deployment records.
1. Compare the missing slots with that interval.
1. If they fall entirely within it, treat them as missed historical work rather than an unexplained current schedule failure.
1. Resume the workflow only after approval and confirm its future calendar.
1. If historical work must be recovered, arrange a separate, approved recovery process with the workflow owner. Assess whether it could repeat work already processed. Don't use repeated manual trigger runs as a substitute.

Confirm a successful firing at the next eligible future slot. Don't expect new history entries for every slot that elapsed while execution was disabled.

## Two runs appear to belong to the same scheduled time

### Symptoms

Users might notice two workflow runs with start timestamps that are very close together, leading to the impression that the same scheduled slot fired twice.

### Cause

Nearby run start timestamps don't prove that the same Recurrence slot fired twice. Two distinct scheduled slots can have execution times that are close together, and run timestamps aren't necessarily identical to the scheduled time.

Triggered run timestamps can vary by up to one minute. A missing scheduled-time field also limits what can be concluded from history.

### Solution

Follow these steps:

1. Open the relevant trigger-history entries rather than comparing only workflow run start times.
1. Compare the trigger-check IDs, scheduled times where available, and associated run IDs.
1. If the entries correspond to different slots selected by the approved calendar, leave the schedule unchanged unless that calendar itself is wrong.
1. If two different checks appear to claim the same scheduled slot, preserve both entries and the workflow configuration, then [collect evidence for support](#collect-evidence-for-an-unresolved-recurrence-issue).
1. If scheduled times aren't available, don't infer duplicate scheduled firings from timestamps alone. Don't disable the trigger or alter a valid calendar without establishing the cause.

For a corrected calendar, observe subsequent eligible slots and compare each with its trigger-history entry. If the calendar was already correct, retain the evidence for investigation instead of making a speculative schedule change.

## A recurrence falls in a skipped or repeated daylight saving hour

### Symptoms

Users might notice that a recurrence expected at a specific local time either doesn't occur or occurs twice around the daylight saving transition.

### Cause

At a seasonal clock change, some local times don't exist, while others occur twice. A requirement such as "run once at 02:30 local time every day" therefore needs an explicit policy for dates on which that time is skipped or repeated.

Don't assume a universal number of firings during an ambiguous local hour or treat an ordinary UTC-offset conversion as proof of the trigger's behavior.

### Solution

Follow these steps:

1. Identify the named time zone and the clock-change rule that apply on the incident date.
1. Confirm whether the disputed local time is nonexistent or repeated.
1. If the business requirement permits it, choose a local scheduling time outside that zone's transition window.
1. If you must retain the transition-hour schedule, agree on the required behavior with the workflow owner and consult the Recurrence documentation or Azure support before changing production.
1. Preserve the intended time zone. Replacing it with UTC changes the scheduling contract and isn't an equivalent fix for a fixed-local-time requirement.

Confirm that the revised time is outside the affected transition window or that the required transition behavior is established. Retain scheduled-time evidence when the relevant transition occurs. An ordinary day's run doesn't validate it.

## The intended Recurrence trigger is missing or its definition won't load

### Symptoms

Users might notice that the expected Recurrence trigger is absent from the workflow or that the workflow fails to load its definition.

### Cause

You might have selected the wrong workflow, not deployed the intended schedule, or encountered a definition-validation error that prevents the runtime from loading it. Adjusting the clock or repeatedly enabling the resource doesn't resolve these problems.

For Standard, confirm that the selected workflow is stateful. Built-in Recurrence isn't supported in a stateless workflow.

### Solution

1. Confirm the resource, workflow name, and workflow kind.
1. Compare the deployed workflow with its last approved version. Verify that the starting trigger is the built-in **Recurrence**, not a different polling or event trigger.
1. Record any definition-validation error exactly. Have the workflow owner correct that error or restore the last approved working definition through the normal configuration process.
1. Before restoring, review the intended frequency, interval, start time, time zone, and calendar. Preserve unrelated workflow settings.
1. For Standard, use the app's established deployment process and account for other workflows hosted in the same app.
1. If no approved working version is available, escalate with the evidence instead of replacing production with a sample workflow.

Confirm that the intended Recurrence trigger is visible and the workflow no longer reports the definition error. Check its schedule, then verify the next eligible firing in trigger history.

## Collect evidence for an unresolved Recurrence issue

Collect evidence when the calendar matches the requirement but a due slot remains unexplained, history shows a failed or skipped check without an established cause, or evidence is insufficient to identify a safe change.

Collect the following information for the workflow owner or an Azure support request:

- Resource ID, region, hosting model, workflow name, and trigger name.
- Expected and observed times in both UTC and local time, including the named time zone.
- Recurrence frequency, interval, start time, time zone, and all advanced schedule selections.
- Trigger-check IDs, scheduled and actual times where available, status, error code, and associated run IDs.
- Deployment, enablement, disablement, restart, and relevant configuration-change times.
- Whether retained history covers the incident window. An absence outside the available history isn't proof that no firing occurred.
- For a repeated-slot concern, both check IDs and their associated run IDs.

Keep the current calendar unchanged while the cause is uncertain. Don't restart the app repeatedly, remove access controls, or invoke the trigger manually to manufacture schedule evidence. Share only the information needed for investigation; exclude credentials, callback URLs, authorization headers, signed content links, and business payloads.

## References

- [Schedules for recurring triggers in Azure Logic Apps](/azure/logic-apps/concepts-schedule-automated-recurring-tasks-workflows)
- [Create recurring workflows with the Recurrence trigger](/azure/connectors/connectors-native-recurrence)
- [Troubleshoot and diagnose workflow failures](/azure/logic-apps/logic-apps-diagnosing-failures)
- [Edit app and host settings for Standard logic apps](/azure/logic-apps/edit-app-settings-host-settings)
