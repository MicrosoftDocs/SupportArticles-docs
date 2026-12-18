---
title: Dynamics 365 Field Service Settings Errors and Issues
description: Resolve Dynamics 365 Field Service settings problems, including incomplete upgrade errors, auto-numbering issues, missing settings, and save errors.
ms.reviewer: jasonshotts, v-wesmith, puneetsingh
ms.date: 12/17/2026
ms.custom: sap:Administration\Issues with Field Service settings
ai-usage: ai-assisted
---
# Troubleshoot Dynamics 365 Field Service settings issues

## Summary

This article helps administrators fix common problems with Field Service settings in Microsoft Dynamics 365 Field Service. It covers errors after an incomplete Field Service upgrade, settings that don't seem to take effect, auto-numbering and prefix problems, a Field Service Settings record that you can't change or delete, tax differences between environments, settings that are missing or read-only, and errors when you save specific settings.

## Symptoms

You experience one or more of the following issues when you work with Field Service settings:

- Plug-ins and system jobs fail after a solution update, and you see the following error:

  > The last Field Service solution upgrade didn't successfully complete. Retry the upgrade. If the upgrade isn't successful, contact Microsoft Support.

- You change a value on the [**Field Service Settings** page](/dynamics365/field-service/configure-default-settings), but the new value doesn't apply.

- Work orders, agreements, inventory adjustments, inventory transfers, purchase orders, return merchandise authorizations (RMAs), or return to vendor (RTVs) aren't getting the number format or prefix that you configured.

- You can't turn off the [auto-numbering option](/dynamics365/field-service/configure-default-settings#auto-numbering-settings) after you turn it on.

- You can't delete the Field Service Settings record.

- Tax is calculated differently between two environments even though the configuration looks the same.

- A setting that's described in the documentation is missing, or it's read-only.

- You can't save the **Travel Charge Item** setting.

- An error appears when you change **Time Entry** settings.

## Fix the "last Field Service solution upgrade did not successfully complete" error

This error means that the last Field Service upgrade didn't finish. Until the upgrade finishes, Field Service blocks most operations.

### Finish the Field Service upgrade

1. In [Solution Health Hub](/dynamics365/field-service/troubleshoot-field-service-solution-health), run the Field Service rule set, and check the **Incomplete Field Service upgrade** rule.

1. To find out why the upgrade failed, follow the steps in [Find the error details](field-service-update-fails.md#find-the-error-details).

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), select your environment, go to **Resources** > **Dynamics 365 apps**, and apply the Field Service update again.

1. Run the **Incomplete Field Service upgrade** rule again to confirm that it passes. If the upgrade keeps failing, contact Microsoft Support.

## Field Service settings changes don't take effect

A saved setting applies to the next server-side operation. However, forms might keep showing the earlier behavior until you refresh the browser. Some changes, such as changes to **Calculate Price**, also take a few moments to finish after you save.

### Confirm where the behavior is controlled

1. In the Dynamics 365 Field Service app, select **Settings** > **Field Service Settings** and confirm the value you changed is saved.

1. Refresh the browser, and then retest. If the behavior still doesn't change, it isn't controlled by that setting.

1. If you customized the sitemap or an app module (for example, to show or hide an area), publish your customizations, and then refresh the app.

## Fix Field Service auto-numbering and prefix issues

Field Service auto-numbering applies to work orders, agreements, inventory adjustments, inventory transfers, purchase orders, RMAs, and RTVs. Bookings aren't auto-numbered.

How you set the number format depends on whether your environment is opted in to auto-numbering. New environments are typically opted in automatically. Upgraded environments might still use the earlier numbering until an administrator opts in.

### Set up auto-numbering correctly

1. In the Dynamics 365 Field Service app, select **Settings** > **Field Service Settings**.

1. If the command bar shows **Opt-In to Auto-Numbering**, your environment isn't opted in. Follow the steps in [Opt in to auto-numbering safely](#opt-in-to-auto-numbering-safely).

1. Select **Auto-Numbering** on the command bar.

1. In the **Configure Auto-Numbering** dialog, select the **Entity**, set the **Prefix**, **Number Length**, and **Starting Number**, and then select **Apply**.

1. Create and save a test record to confirm the new format.

The dialog supports only simple number formats. Learn more in [Configure auto-numbering](/dynamics365/field-service/configure-default-settings#configure-auto-numbering).

## Can't turn off the auto-numbering option

Opting in to auto-numbering is permanent. After an environment is opted in, you can't turn it off. You can still change each entity's number format at any time in the **Configure Auto-Numbering** dialog.

After you opt in, the next number for each entity might skip ahead, which leaves a gap in numbering.

### Opt in to auto-numbering safely

1. Test the opt-in in a non-production environment first.

1. Schedule the opt-in for a time with little or no user activity. Records that you create while the opt-in runs might fail to save.

1. In **Field Service Settings**, select **Opt-In to Auto-Numbering** on the command bar, and then follow the prompts.

1. After the form reloads, select **Auto-Numbering** to review each entity's format.

## Can't edit or delete the Field Service Settings record

To edit Field Service settings, users need organization-level read and write privileges on the Field Service Settings table. Each environment has a single settings record, and you can't delete it.

### Grant the correct privileges

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), select your environment, and go to **Settings** > **Users + permissions** > **Security roles**.

1. Ensure the user's role grants organization-level read and write privileges on the Field Service Settings table. The **Field Service - Administrator** role includes these privileges.

1. Edit the existing settings record instead of trying to delete or re-create it.

## Tax is calculated differently between environments

Tax calculation depends on several settings across Field Service Settings, work orders, and tax codes. If any of these settings differ, the results differ.

### Compare tax configuration between environments

1. In **Field Service Settings** in each environment, compare **Calculate Tax** and **Calculate Price** on the **Work Order / Booking** tab. Explicitly set both values, and then save, even if they appear correct. If Finance and Operations integration is enabled, Field Service doesn't calculate tax.

1. On the affected work orders, compare the **Taxable** and **Tax Code** values.

1. Compare the [tax codes](/dynamics365/field-service/set-up-tax-codes), including which products and services they apply to and their tax rates.

## Field Service setting is missing or read-only

A setting might not appear because of your security role, a related setting, a form customization, or your Field Service version and release channel.

### Find why the setting doesn't appear

1. Verify that you have the **Field Service - Administrator** security role, or a custom role with read and write privileges on the Field Service Settings table. Learn more in [Grant the correct privileges](#grant-the-correct-privileges).

1. Check whether a related setting hides the field. For example, **Time Cost Actuals Source** is hidden when **Generate Actuals** is set to *No*, and some tax and invoice settings are hidden when Finance and Operations integration is enabled. Settings such as **Calculate Tax** and **Calculate Price** also hide fields on work order forms, not on the settings form.

1. In [Power Apps](https://make.powerapps.com), verify that the field isn't removed from or set to read-only on the **Field Service Settings** form.

1. Check whether the feature is available in your environment. Some features appear first in the monthly release channel or only after a specific Field Service version. Compare your release channel and Field Service version with the [Field Service version history](/dynamics365/field-service/version-history), and [update Field Service](/dynamics365/field-service/update-field-service) if a newer version is available.

## Can't save the Travel Charge Item setting

The product that you select for **Travel Charge Item** must have a Field Service product type of *Inventory* or *Non-Inventory*. If the selected product's type changes later, you can't save any changes to Field Service Settings until you select a supported product.

### Select a supported product

1. Open the product that's selected for **Travel Charge Item**, or the product that you want to use, and check its **Field Service Product Type** value.

1. If the product has a different type, select another product, or [create a product](/dynamics365/field-service/create-product-or-service) with a supported type.

1. On the **Work Order / Booking** tab of **Field Service Settings**, select the product for **Travel Charge Item**, and then save.

## Fix errors when you change Time Entry settings

Field Service time entries require a compatible version of Project Service Automation. If the installed version isn't compatible, you can't change the **Time Entry** settings, and you get an error that says to upgrade Project Service Automation.

### Upgrade Project Service Automation

1. Run the [Verify Field Service and Project Service Automation solutions are compatible](/dynamics365/field-service/troubleshoot-field-service-solution-health#verify-field-service-and-project-service-automation-solutions-are-compatible) rule in Solution Health Hub.

1. If the rule fails, or the error continues, upgrade Project Service Automation to a version that's compatible with your Field Service version.

1. Change the **Time Entry** settings again.

## Related content

- [Configure default settings in Field Service](/dynamics365/field-service/configure-default-settings)
- [Configure Field Service settings for common scenarios](/dynamics365/field-service/configure-settings-common-scenarios)
- [Field Service settings table reference](/dynamics365/field-service/developer/reference/entities/msdyn_fieldservicesetting)
