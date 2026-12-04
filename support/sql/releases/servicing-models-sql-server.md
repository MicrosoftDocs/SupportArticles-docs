---
title: Servicing Models for SQL Server
description: Learn how SQL Server delivers fixes through CUs, ODs, GDRs, and SPs, and how support phases affect the updates you receive.
ms.date: 12/03/2026
ai-usage: ai-assisted
ms.reviewer: jopilov
ms.topic: concept-article
ms.custom: sap:Installation, Patching, Upgrade, Uninstall
---

# Servicing models for SQL Server

_Original product version:_ &nbsp; SQL Server (all supported versions)  
_Original KB number:_ &nbsp; 935897

## Summary

This article describes the servicing models that Microsoft SQL Server uses to deliver fixes and updates: cumulative updates (CUs), on-demand fixes (ODs), and general distribution releases (GDRs). It explains what each update type contains, how often it's released, and who can request it. It also explains how security fixes and security updates are delivered, and which update types are available in each support phase. Use this information to decide which update to install for your SQL Server instance and to plan patching around the product lifecycle.

The criteria for fixes include workaround availability, customer effect, reproducibility, the complexity of the code that must be changed, and so on.

## Find your SQL Server version and support status

To determine the version and edition of your SQL Server instance, and the latest updates available for that version, review:

- [Find the version and edition of your SQL Server Database Engine](find-my-sql-version.md).
- [Latest updates and version history for SQL Server](https://support.microsoft.com/help/321185).
- [Latest updates and version history for SQL Server on Linux](https://support.microsoft.com/help/5122767).

For details about the support cycle for each product, check the [mainstream lifecycle](/lifecycle/products/?products=sql-server) pages. To understand the options that are available for SQL Server products that reached the end of support, review [SQL Server end of support options](/sql/sql-server/end-of-support/sql-server-end-of-support-overview).

## Delivery mechanisms for SQL Server updates

The SQL Server team uses a scheduled delivery model for releasing fixes and product updates (also called patches or hotfixes). In the scheduled delivery model, a customer can receive a fix:

- to address their most critical situations in a reasonable time.
- that underwent rigorous testing and that is released on a scheduled basis.

The SQL Server team has the following delivery mechanisms: cumulative updates (CUs), on-demand fixes (ODs), and general distribution releases (GDRs). The following sections describe what each mechanism contains, how often it's released, and who can request it.

For SQL Server on Linux, updates are delivered through the cumulative update (CU) servicing channel, which includes both CU and GDR fixes. Unlike SQL Server on Windows, SQL Server on Linux doesn't have a separate GDR servicing channel. Microsoft releases Linux updates through supported Linux package repositories and publishes updated container images for supported container deployments.

### Cumulative update (CU)

A cumulative update is the primary scheduled update for SQL Server. Use a CU to get all fixes, improvements, and feature enhancements released since the product's release (RTM) or its baseline service pack.

Any customer can request a cumulative update, regardless of their support offering.

> [!NOTE]
> We no longer ship CUs for SQL Server 2016 and earlier versions. Only on-demand fixes and security updates will be shipped. For products that reached the Extended Support end date, such as SQL Server 2016, you need an [Extended Security Updates (ESU) subscription](/sql/sql-server/end-of-support/sql-server-extended-security-updates) to receive security updates.

|Description|SQL Server 2017 and later versions (both Windows and Linux platforms) |
|-|-|
|**Contains**|All the fixes, improvements, and feature enhancements since the release version of the product.|
|**Release frequency**|Every month for the first year after a SQL Server release, and every two months for the remaining four years of the full 5-year [mainstream lifecycle](/lifecycle/products/?products=sql-server).|
|**Localized content**|Will accommodate localized content, allowing new feature completeness and supportability enhancements to be delivered faster.|
|**Example**|[KB5048038 - Cumulative Update 17 for SQL Server 2022](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5048038-cu17)|
|**Notes**|CU31 for 2017 is the last CU for SQL Server 2017. We ship only on-demand fixes and security updates for SQL Server 2017.|

### On-demand fixes (OD)

An on-demand fix is a hotfix that you request when a critical problem can't wait for the next scheduled CU. An OD has the following characteristics:

- Contains critical fix requests that satisfy all these conditions:

  - You can't wait for the scheduled Cumulative Update release.
  - There's no reasonable mitigation or workaround.
  - The problem causes significant impact to product or application functionality.

- Any customer can request the hotfix, regardless of their support offering.

- The hotfix is released on or before a mutually agreed-upon date based on the customer's need. The hotfix targets a specific baseline, such as a cumulative update or a service pack.

- This hotfix build can contain one or more fixes.

- There's no defined frequency.

- Example: [KB4510083 - On-demand hotfix update package 2 for SQL Server 2017 CU15](https://support.microsoft.com/topic/kb4510083-on-demand-hotfix-update-package-2-for-sql-server-2017-cu15-5a04ceb8-b93d-43d7-c767-e96e307744e4)

### General distribution release (GDR)

A general distribution release delivers security updates and other broadly impactful fixes. Microsoft decides when to issue a GDR. A GDR has the following characteristics:

- A GDR addresses an issue that has a broad customer impact, security implications, or both. Microsoft determines and issues a GDR as appropriate. The number of GDRs is kept to a minimum.

- Customers can't request a GDR. Microsoft internally determines whether a reported hotfix is classified as and delivered as a GDR.

- Microsoft releases a GDR through the download center, Microsoft Update, and Windows Update.

- For fixes to SQL Server versions that are out of extended support, review [What are Extended Security Updates for SQL Server?](/sql/sql-server/end-of-support/sql-server-extended-security-updates)

- Example: [KB5014356 - Description of the security update for SQL Server 2019 GDR: June 14, 2022](https://support.microsoft.com/topic/kb5014356-description-of-the-security-update-for-sql-server-2019-gdr-june-14-2022-568fdeaa-f05a-4f2e-8be5-b0a15d99fd8a)

> [!NOTE]
> By default, hotfixes are serviced through GDR, CU, and OD releases. When a product's hotfix request volume gets low, the SQL Server team stops CU releases and delivers hotfixes through GDR and OD releases. The SQL Server team makes the decision based on support trends and customer demand.

A GDR can have either an RTM baseline or a CU baseline. The latest GDR version for each baseline is cumulative and includes fixes from all the previous GDRs for the corresponding baseline.

#### Examples

The following examples show how to find the latest GDR for your servicing baseline by using the SQL Server builds spreadsheet. For current builds, see [Latest updates and version history for SQL Server](https://support.microsoft.com/help/321185).

**Determine the latest GDR for RTM baseline:**

1. Open the [SQL Server builds spreadsheet](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fdownload.microsoft.com%2Fdownload%2Fd%2F3%2Fe%2Fd3e28f3d-6a4f-47ce-aaa5-9d74c5590ed6%2FSQLServerBuilds.xlsx&wdOrigin=BROWSELINK) and go to the sheet for your SQL Server version.
1. Filter the **Cumulative Update or Security ID** column on **RTM-GDR**.
1. Find the row with the latest **Release Date**. The **Build number** in that row is the latest GDR build for your RTM baseline.

If you installed only GDR updates on the RTM version and no CUs, that build is the latest GDR for your instance. Because GDRs are cumulative, the latest RTM-GDR build includes fixes from all earlier RTM-GDR builds.

**Determine the latest GDRs for a CU baseline:**

If you use CUs for your SQL Server instance, you can check whether a GDR is available for your installed CU:

1. In the builds spreadsheet, go to the sheet for your SQL Server version.
1. Filter the **Cumulative Update or Security ID** column on **CU\<nn>-GDR**, where `nn` is the number of the CU that's installed on your instance.
1. If a row is returned, the **Build number** in that row is the latest GDR for your CU baseline. If no row is returned, no GDR is available for that CU.

> [!NOTE]
> If a CU has a later build number than a CU\<nn>-GDR build, the later CU includes the GDR fixes. Microsoft recommends that you install the latest CU that's available for your SQL Server version.

### Extended security updates (ESU)

When SQL Server reaches the end of its support lifecycle, you can subscribe to Extended Security Updates. The subscription protects your servers for up to three years after the support lifecycle ends. Keep the subscription until you're ready to [migrate to Azure SQL](/azure/azure-sql/migration-guides) or upgrade to a newer version of SQL Server.

Microsoft makes ESUs available if needed once a security vulnerability is discovered and rated as **Critical** by the [Microsoft Security Response Center (MSRC)](https://msrc.microsoft.com/update-guide). Therefore, there's no regular release cadence for SQL Server ESUs.

For more information, see [What are Extended Security Updates for SQL Server](/sql/sql-server/end-of-support/sql-server-extended-security-updates)?

### Service pack (SP)

A service pack is a cumulative update package that Microsoft used to release for SQL Server 2016 and earlier versions. Microsoft no longer releases service packs for SQL Server 2017 and later versions.

## Security fixes and security updates

SQL Server distinguishes between security fixes and security updates. Both help you keep an instance secure, but they're identified and delivered differently.

### Security fixes

Security fixes are fixes that Microsoft generally ships in a CU for which components in a fix list table for the corresponding CU are set to **SQL Security**. For more information, see [Explanation of Fix areas column in the Fix list KB articles for cumulative updates and service packs](naming-schema-and-fix-area.md#explanation-of-fix-areas-column-in-the-fix-list-kb-articles-for-cumulative-updates-and-service-packs).

A fix is also a security fix if a component for the corresponding fix is set to Security Infrastructure in the detailed fix list table in the [builds spreadsheet](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fdownload.microsoft.com%2Fdownload%2Fd%2F3%2Fe%2Fd3e28f3d-6a4f-47ce-aaa5-9d74c5590ed6%2FSQLServerBuilds.xlsx&wdOrigin=BROWSELINK). These fixes address the security components of a SQL Server database engine.

### Security updates

A security update is a security fix that addresses vulnerabilities in your SQL Server installation. Microsoft releases these updates through a GDR (either an RTM-GDR or a CU-GDR). Subsequent CUs or GDRs include these security updates.

To stay secure, install the latest product releases, security updates, service packs, and cumulative updates. For more information, see [Fixed Lifecycle Policy](/lifecycle/policies/fixed).

### Check whether a GDR is a security update

To check whether a GDR is a security update, review the release documentation for the corresponding GDR. Security updates always have an associated Common Vulnerability and Exposure (CVE) note.

For example, the documentation for CU29-GDR ("[KB5014553 - Description of the security update for SQL Server 2017 CU29: June 14, 2022](https://support.microsoft.com/topic/024a90f1-1173-4ade-9c18-816ee7150458)") includes a link to [CVE-2022-29143](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2022-29143) that opens in the Security Update Guide on the Microsoft - MSRC website.

> [!NOTE]
> GDRs don't necessarily have to be security updates. For example, "[KB4517790 - Servicing Update for SQL Server 2019 RTM](https://support.microsoft.com/topic/kb4517790-servicing-update-for-sql-server-2019-rtm-7faa2daf-df06-276d-40c2-9d33961de5f6)" is a non-security GDR release.

## Support phase and release vehicle matrix

The available release vehicles for a SQL Server version depend on its support phase: mainstream support, extended support, or Extended Security Updates (ESU).

|Support phase |Mainstream support |Extended support |Extended security updates |
|-|-|-|-|
|**Available release vehicles** |CU, OD, GDR, SP (SQL Server 2016 and earlier versions only) |GDR/Security updates |GDR/Security updates with agreement |

### SQL Server 2017 and later versions

The following figure shows an overview of the support cycle for a typical product. This kind of timeline also applies to all future releases of a product.

:::image type="content" source="media/servicing-models-sql-server/overview-support-cycle-2017.png" alt-text="Screenshot shows an overview of the support cycle for a typical product of SQL Server 2017 and later versions.":::

### SQL Server 2016 and earlier versions

The following figure shows an overview of the support cycle for a typical product. It shows both the original release version support cycle and the first service pack support cycle.

:::image type="content" source="media/servicing-models-sql-server/overview-support-cycle-2016.png" alt-text="Screenshot shows an overview of the support cycle for a typical product of SQL Server 2016 and earlier versions.":::

## Related content

- [Updates to the Microsoft Update detection logic](new-mu-servicing-model.md)
- [Frequently asked questions, used terms and acronyms](faq-acronyms.md)
- [SQL Server Extended Security Updates enabled by Azure Arc](/sql/sql-server/azure-arc/extended-security-updates)
