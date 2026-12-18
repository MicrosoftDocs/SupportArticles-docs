---
title: Script Errors on Dynamics 365 Field Service Forms
description: Resolve script errors when you open or save Dynamics 365 Field Service forms caused by missing libraries, customized web resources, or custom scripts.
ms.reviewer: jasonshotts, puneetsingh
ms.date: 12/17/2026
ms.custom: sap:Customizations and Integrations
ai-usage: ai-assisted
---
# Fix script errors on Dynamics 365 Field Service forms

## Summary

This article helps administrators and customizers resolve script errors that appear when users open or save forms in [Microsoft Dynamics 365 Field Service](/dynamics365/field-service/overview). Follow the steps to identify the cause, such as missing libraries, event handler settings, customized or deleted web resources, or failing custom scripts, and restore form functionality.

## Symptoms

When you open or save a Field Service form, such as a work order, booking, account, or contact form, you experience one or more of the following problems:

- A script error dialog appears. The error details or the downloaded log file include a message such as:

  > Web resource method does not exist: FS.Contact.Library.Load

- Fields, buttons, or calculations that Field Service normally handles on the form don't work.
- Solution Health Hub reports one of the following messages:

  > There are forms where the Field Service Libraries are missing. This condition causes functional errors when using the form. Ensure the Field Service libraries are present on these forms.

  > There are forms where the Field Service event handlers are missing some properties. This condition causes functional errors when using the form. Ensure the Field Service event handlers on these forms have the `Pass Execution Context` property enabled.

## Before you start

1. Open the form in a private browser window and reproduce the error. If the error doesn't occur, clear your browser cache, turn off browser extensions, and then try again.
1. [Run the Field Service rules in Solution Health Hub](/dynamics365/field-service/troubleshoot-field-service-solution-health#run-a-health-check), and then use the results to find the matching cause in the following sections.

## Cause 1: Field Service libraries were removed from the form

Field Service forms depend on Field Service JavaScript libraries. If a library is removed from a form, the event handlers that call it fail.

### Solution

1. In Solution Health Hub, review the results of the [Check for removed form libraries](/dynamics365/field-service/troubleshoot-field-service-solution-health#check-for-removed-form-libraries) rule to find the affected forms.
1. In [Power Apps](https://make.powerapps.com), open each affected form, and then add the missing Field Service libraries in the **Form libraries** pane. To find which libraries are missing, compare the form with the same form in an environment where it works.

   Alternatively, remove the form's unmanaged (active) layer to restore the Field Service version. This step also removes all other customizations on the form.

1. Save and publish the form.

This rule checks only the forms that Field Service provides. If the error occurs on a copied or custom form, compare its libraries with the original Field Service form.

## Cause 2: Field Service event handlers don't pass the execution context

Field Service **On Load** event handlers require the execution context to be passed to them. This problem commonly occurs on copies of out-of-the-box forms that were created in earlier versions of Field Service, because the copies don't receive updates.

### Solution

1. In Solution Health Hub, review the results of the [Forms missing execution context](/dynamics365/field-service/troubleshoot-field-service-solution-health#forms-missing-execution-context) rule to find the affected forms.
1. In Power Apps, open each affected form. On the **Events** tab, select the Field Service **On Load** event handler.
1. Select **Pass execution context as first parameter**.
1. Save and publish the form.

If the form is a copy of an out-of-the-box form, consider recreating it from the current Field Service form.

## Cause 3: Field Service web resources are customized or deleted

Customized Field Service web resources don't update with Field Service. Deleted web resources cause script calls to fail.

### Solution

1. In Solution Health Hub, review the results of the [Customized web resources](/dynamics365/field-service/troubleshoot-field-service-solution-health#customized-web-resources) and [Deleted web resources](/dynamics365/field-service/troubleshoot-field-service-solution-health#deleted-web-resources) rules.
1. For customized web resources, [view the solution layers](/power-apps/maker/data-platform/solution-layers) and remove the unmanaged (active) layer.
1. For deleted web resources, [create a support request](/power-platform/admin/get-help-support).

## Cause 4: A custom script fails

If all Solution Health Hub rules pass, a custom script on the form might cause the error.

### Solution

1. In Power Apps, open the form, and then review the custom libraries and event handlers.
1. Temporarily remove custom event handlers one at a time to find the one that causes the error.
1. Fix the custom script. Use only [supported Client API methods](/power-apps/developer/model-driven-apps/clientapi/reference), and don't call functions in Field Service libraries directly.
1. [Run Solution Checker](/power-apps/maker/data-platform/use-powerapps-checker) to find other issues in your scripts.

## Related content

- [Troubleshoot issues with Solution Health Hub](/dynamics365/field-service/troubleshoot-field-service-solution-health)
- [Best practices for customizing Dynamics 365 Field Service](/dynamics365/guidance/resources/field-service-customize-best-practices)
- [Dynamics 365 Field Service update or solution import fails](../administration/field-service-update-fails.md)
