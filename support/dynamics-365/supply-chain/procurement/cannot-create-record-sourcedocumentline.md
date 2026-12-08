---
title: Source Document Line Error During Puchase Order Confirmation
description: Troubleshoot the "Cannot create a record in Source document line" error when you confirm purchase orders in Dynamics 365 Supply Chain Management.
ms.reviewer: shubhamshr
ms.date: 12/07/2026
ms.custom: sap:Purchase order procurement and sourcing\Issues with purchase orders
ai-usage: ai-assisted
---

# Purchase order confirmation fails with "Cannot create a record in Source document line"

## Summary

In Microsoft Dynamics 365 Supply Chain Management, confirming a purchase order (PO) can fail with the error "Cannot create a record in Source document line (SourceDocumentLineTmpJournalize). The record already exists." This error occurs when the PO's accounting distributions are inconsistent, so the system tries to create the same temporary source document line more than once. It can also cause recurring PO confirmation batch jobs to run slowly or fail repeatedly. To resolve the issue, run the **Purchase order accounting distributions** consistency check in **Fix error** mode, and then confirm the PO again.

## Symptoms

When you confirm a PO, the following error appears:

> Cannot create a record in Source document line (SourceDocumentLineTmpJournalize). Reference table ID: 0, None. The record already exists.

A recurring PO confirmation job might repeatedly select the same affected POs. As a result, the job can run much longer than expected or fail on every recurrence even though other POs can be confirmed.

> [!NOTE]
> The **Object reference not set** error during PO confirmation is a separate symptom. If you receive that error instead, see [Error "Object reference not set" occurs during purchase order confirmation](object-reference-not-set.md).

## Cause

The accounting distributions for the PO are inconsistent. More than one eligible accounting date can exist for the same source document line, so journalization tries to insert duplicate temporary records.

This distribution state can occur in scenarios that involve line charges, quantity or accounting date changes, reversals, or POs that originate from purchase requisitions. Dynamics 365 Supply Chain Management versions 10.0.48 and later include a product fix for a known scenario. If the error continues after you apply the latest quality update, complete the resolution steps in this article.

## Resolution

> [!IMPORTANT]
> The consistency check can correct or remove inconsistent accounting distribution records. Test the procedure in a sandbox environment first when possible. Don't modify source document or accounting distribution records by using direct SQL or unvalidated data scripts.

To correct the distributions and validate the result, follow these steps:

1. Go to **System administration** > **Periodic tasks** > **Consistency check**.
1. Set the following values.

   | Field | Value |
   | --- | --- |
   | **Module** | **Purchase order** |
   | **Check/Fix** | **Fix error** |
   | **From date** | A date before the affected PO was created |

1. Under **Purchase order**, select **Purchase order accounting distributions**.
1. Select **OK**.
1. Wait for the consistency check to finish, and review its output for corrected records.
1. Manually confirm one affected PO.
1. Verify that the confirmation completes and that the duplicate source document line error no longer occurs.
1. If the POs are normally confirmed by a recurring batch job, restart or resume the job. Review the next batch history entry to confirm that the same POs aren't repeatedly failing.

## If the error continues

Collect the following information and contact Microsoft Support:

- The exact error message. Distinguish the duplicate-record error from **Object reference not set**, fiscal-year validation errors, and charge-allocation errors.
- The activity ID and UTC timestamp from a fresh failed confirmation attempt.
- Whether the failure occurs during manual confirmation, batch confirmation, or both.
- The consistency check output and the result of the confirmation attempt after the check.
- The application version and installed quality update.
- Relevant PO history, including whether the PO originated from a purchase requisition and whether users changed line charges, quantity, accounting date, or document status.

If the error changes to **Object reference not set** and a distribution reset doesn't resolve it, mention that result in the support request. Distributions can sometimes reference missing source document lines, which requires separate investigation and an engineering-approved repair.
