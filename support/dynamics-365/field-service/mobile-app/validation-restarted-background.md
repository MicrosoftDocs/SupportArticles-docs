---
title: Validations have been restarted in the background because of inconsistent validation data error
description: Provides a resolution for an issue where synchronous save event limitation causes an error message in Dynamics 365 Field Service forms.
ms.reviewer: jobaker, v-wendysmith, v-shaywood
ms.date: 12/16/2026
ms.custom: sap:Mobile application\Can't save data
---
# "Validations have been restarted in the background because of inconsistent validation data" error

## Summary

This article helps you resolve an issue where a synchronous save event limitation causes an error message in Microsoft Dynamics 365 Field Service forms.

## Symptoms

When you change certain fields on a form, Dynamics 365 Field Service uses the `AsyncJobTracker` pattern to retrieve and cache related records. The form uses the cached records for validation during the `OnSave` event. Because of a synchronous save event limitation, the system doesn't wait for asynchronous calls. The Dynamics 365 Field Service form shows the following error message:

> Validations have been restarted in the background because of inconsistent validation data. Please try again shortly.

## Cause

Dynamics 365 Field Service has validations that require retrieving data from related entities. However, due to the limitation, it can't block the save to wait for all the asynchronous calls to complete.

The `AsyncJobTracker` pattern is only enabled in offline mode to ensure the changed offline records are validated and can be synced back to the server.

If the cached records don't match the current lookup fields, you see the error message.

## Solution

Multiple scenarios can cause this issue. The resolutions vary depending on the scenario.

- Scenario 1: You don't have access to the record. For example, the offline profile doesn't include the entity or you don't have permission to access the record.

  To solve this issue, ensure the entity is added to the offline profile filters and you're granted a security role with the privileges to access the record.

- Scenario 2: Customizations introduce JavaScript logic to update fields, but these updates don't trigger `OnChange` events.

  To solve this issue, use the [fireOnChange](/powerapps/developer/model-driven-apps/clientapi/reference/attributes/fireonchange) attribute when updating lookup fields by using custom JavaScript.

  Optionally, use the `setTimeout` function to delay the call and allow time for validations to complete.

- Scenario 3: In scenarios where the mobile app isn't offline by default, you might open a form in online mode. Then, you go offline while the form is still open. The `AsyncJobTracker` doesn't run and doesn't cache any records when the form is in online mode.

  To solve this issue, go online to save the record.
