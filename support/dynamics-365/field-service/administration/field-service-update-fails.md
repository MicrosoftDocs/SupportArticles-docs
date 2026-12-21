---
title: Dynamics 365 Field Service Update and Solution Import Failures
description: Resolve Dynamics 365 Field Service update and solution import failures caused by disabled users, inactive processes, custom web resources, or missing dependencies.
ms.reviewer: jasonshotts, puneetsingh
ms.date: 12/17/2026
ms.custom: sap:Administration
ai-usage: ai-assisted
---
# Dynamics 365 Field Service update or solution import fails

## Summary

This article helps administrators resolve Dynamics 365 Field Service update and solution import failures so that the update finishes successfully. Common causes include Field Service processes that are deactivated or owned by disabled users, disabled plug-in steps, customized web resources, and missing solution dependencies.

> [!CAUTION]
> Don't uninstall Field Service to fix a failed update or a missing dependency error. Uninstalling permanently removes Field Service data and customizations, and you can't recover them.

## Symptoms

You experience one or more of the following problems:

- In the Power Platform admin center, the Dynamics 365 Field Service app shows that the update failed or didn't finish.
- The solution history in Power Apps shows a failed import or upgrade for a Field Service solution.
- A missing dependency error appears when you import, update, or remove a Field Service solution.
- Solution Health Hub reports the following message:

  > The most recent Field Service upgrade did not complete successfully. Retry the upgrade. Contact support if unsuccessful.

- Plug-ins and system jobs fail after the update with the error "The last Field Service solution upgrade did not successfully complete." Learn more in [Troubleshoot Dynamics 365 Field Service settings issues](settings-troubleshooting.md#fix-the-last-field-service-solution-upgrade-did-not-successfully-complete-error).

## Find the error details

Before you fix the problem, find the error that caused the failure.

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), select your environment, and then select **Resources** > **Dynamics 365 apps**. Find **Dynamics 365 Field Service**, select the three dots (**...**), and then select **Details**. Check the package status, and note the version.
1. In [Power Apps](https://make.powerapps.com), select your environment, and then select **Solutions**. Select a Field Service solution, and then select **See history**. Open the failed operation, and review the **Exception message** in the **More details** area. Learn more in [View the history of a solution](/power-apps/maker/data-platform/solution-history).
1. In Power Apps, select **Tables** > **All**, and open the **Upgrade Run** table. Find the most recent row that has a **Run Status** of **Failure**, and review its **Error** column. This error can include details that the admin center and the solution history don't show. Note the **Starting Version** and **Target Version** for a support request.
1. [Run the Field Service rules in Solution Health Hub](/dynamics365/field-service/troubleshoot-field-service-solution-health#run-a-health-check). Fix failed rules that have a **Critical** or **High** severity first.

Use the error details and the Solution Health Hub results to find the matching cause in the following sections.

## Cause 1: Field Service processes are owned by disabled users

Field Service processes that are assigned to disabled users can cause upgrades to fail.

### Solution

1. In Solution Health Hub, review the results of the [Process definitions owned by disabled users](/dynamics365/field-service/troubleshoot-field-service-solution-health#process-definitions-owned-by-disabled-users) rule.
1. Assign each listed process to an active user.
1. [Retry the update](#retry-the-update).

## Cause 2: Field Service processes are deactivated

The update fails with the following error:

> There are some processes in a deactivated state. Please reactivate all processes associated with the FieldService and MicrosoftDynamicsScheduling solutions.

Solution Health Hub might also report the following message:

> Some Field Service processes are deactivated. Field Service will not work correctly when processes are not active. Please reactivate them all.

### Solution

1. In Solution Health Hub, review the results of the [Process definitions in draft status](/dynamics365/field-service/troubleshoot-field-service-solution-health#process-definitions-in-draft-status) rule.
1. Activate each listed process. If a process is owned by a disabled user, first assign it to an active user as described in [Cause 1](#cause-1-field-service-processes-are-owned-by-disabled-users).
1. [Retry the update](#retry-the-update).

## Cause 3: Field Service plug-in steps are disabled

Disabled Field Service plug-in steps can cause errors during or after the update. Solution Health Hub reports the following message:

> Some Field Service Sdk Message Processing Steps are deactivated. Field Service will not work correctly when Sdk Message Processing Steps are not active. Please reactivate them all.

### Solution

1. In Solution Health Hub, review the results of the [Disabled SDK message processing steps](/dynamics365/field-service/troubleshoot-field-service-solution-health#disabled-sdk-message-processing-steps) rule.
1. Enable each listed SDK message processing step.
1. [Retry the update](#retry-the-update).

## Cause 4: Field Service web resources are customized

An update doesn't replace unmanaged customizations on Field Service web resources. Customized web resources don't get the updated version, which can cause errors after the update.

### Solution

1. In Solution Health Hub, review the results of the [Customized web resources](/dynamics365/field-service/troubleshoot-field-service-solution-health#customized-web-resources) rule.
1. In Power Apps, open each listed web resource and [view its solution layers](/power-apps/maker/data-platform/solution-layers).
1. Remove the unmanaged (active) layer so that the update can replace the web resource.
1. [Retry the update](#retry-the-update).

## Cause 5: A solution dependency is missing

A missing dependency error means that a component requires another component that isn't in the environment, or that you're removing a component that another component still uses.

### Solution

1. In the error details, note the name of the missing or required component and the solution that it belongs to.
1. In [Power Apps](https://make.powerapps.com), select **Solutions**, open the solution that contains the component, select the component, and then select **Advanced** > **Show dependencies**. Learn more in [View dependencies for a component](/power-apps/maker/data-platform/view-component-dependencies).
1. Fix the dependency based on its source:

   - **A required Microsoft solution is missing or out of date**, such as Universal Resource Scheduling: Update Field Service from the Power Platform admin center so that all related solutions update together. Don't import individual Field Service solution files.
   - **A custom component references a Field Service component**: Update or remove the reference in your custom solution, and then retry the import.
   - **Another Dynamics 365 app depends on a shared solution**: Don't remove the shared solution. Learn more in [Uninstall Dynamics 365 Field Service](/dynamics365/field-service/uninstall-field-service).

1. [Retry the update](#retry-the-update).

## Cause 6: Installed solution versions aren't compatible

Solution Health Hub warns that an installed solution, such as Universal Resource Scheduling or Project Service Automation, isn't compatible with the installed version of Field Service.

### Solution

1. In Solution Health Hub, review the results of the [Universal Resource Scheduling version compatibility check](/dynamics365/field-service/troubleshoot-field-service-solution-health#universal-resource-scheduling-version-compatibility-check) and [Verify Field Service and Project Service Automation solutions are compatible](/dynamics365/field-service/troubleshoot-field-service-solution-health#verify-field-service-and-project-service-automation-solutions-are-compatible) rules.
1. Update the solution that's named in the rule message. If the message names Field Service, update Field Service from the Power Platform admin center.
1. [Retry the update](#retry-the-update).

## Retry the update

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), select your environment, and then select **Resources** > **Dynamics 365 apps**.
1. Select **Dynamics 365 Field Service**, and then select **Update**.
1. When the update finishes, run Solution Health Hub again. The [Incomplete Field Service upgrade](/dynamics365/field-service/troubleshoot-field-service-solution-health#incomplete-field-service-upgrade) rule passes after the update succeeds.

## Contact support

If the update still fails, [create a support request](/power-platform/admin/get-help-support). Include the following information:

- The environment URL and environment ID.
- The **Error**, **Starting Version**, and **Target Version** values from the most recent failed **Upgrade Run** record.
- The **Exception message** and **Activity Id** from the failed solution history operation.
- The Solution Health Hub analysis job results.
- Any recent customizations or solution imports in the environment.

## Related content

- [Update Field Service apps and solutions](/dynamics365/field-service/update-field-service)
- [Troubleshoot issues with Solution Health Hub](/dynamics365/field-service/troubleshoot-field-service-solution-health)
- [Can't install Dynamics 365 Field Service](cant-install-field-service.md)
- [Fix script errors on Dynamics 365 Field Service forms](../customization/form-script-errors.md)
