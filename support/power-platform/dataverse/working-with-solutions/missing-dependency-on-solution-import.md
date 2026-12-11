---
title: Missing Dependencies During Solution Import in Power Apps
description: Resolve missing dependency errors during solution import in Power Apps. Learn how to identify causes, apply workarounds, and prevent future issues.
ms.reviewer: 
  - swatim
  - matp
  - v-shaywood
  - rkothaari
  - cdietric
ms.date: 12/04/2026
ms.custom: sap:Working with Solutions\Dependencies prevent a solution import
ai-usage: ai-assisted
---
# Missing dependencies error during solution import in Power Apps

_Applies to:_ &nbsp; Power Platform, Solutions

## Summary

A missing dependencies error during solution import in Microsoft Power Apps occurs when the solution that you [import](/power-apps/maker/data-platform/import-update-export-solutions) requires components that are missing or outdated in the target environment. This article helps you identify the cause of the error and provides solutions, whether the missing component comes from a Dynamics 365 application, a managed solution, or unmanaged customizations. It also includes best practices to prevent missing dependency errors in future solution imports.

> [!NOTE]
> If the missing dependency error references Sales components or apps, such as `msdyn_SalesAgents`, `msdyn_DataQualityAgent`, or `msdyn_SalesOpportunityResearch`, see [Missing Sales dependencies during solution import](missing-sales-dependency-on-solution-import.md).

## Symptoms of missing dependency errors when you import a solution

When you try to import a solution in Power Apps, you receive an error message that resembles the following message:

> Import failed due to missing dependencies.

In this situation, you can't continue the solution import until you resolve the missing dependencies. Power Apps also displays the **Missing dependencies** page, which lists each missing component and groups it by dependency type.

## Cause of missing dependency errors during solution import

Missing dependency errors occur when a solution references apps or components that exist in the source environment but not in the target environment. These components can include tables, columns, forms, or other solution elements.

A solution can contain a component and still produce this error if that component depends on another component that isn't in the solution and isn't in the target environment. To resolve this situation, make sure the required component exists in the target environment, as described in the following workarounds.

This issue can also occur if applications are upgraded to their latest version (through Microsoft scheduled maintenance) in the source environment but not in the target environment.

## Workaround 1: Resolve missing dependency errors

To work around this issue, follow these steps:

1. Navigate to the **Missing dependencies** page by selecting the **Show dependencies** button. This page lists all missing components, and sorts them into the following categories:

    - **Applications**
    - **Managed Solutions**
    - **Unmanaged Components**
    - **Deprecated Applications**

    > [!TIP]
    > Another method to find dependencies of components is to open the solution file, expand it, and then open the *solution.xml* file. In this file, look for the `<MissingDependencies>` element that lists all missing dependencies. Each `<MissingDependency>` entry has a `<Required>` element for the missing component and a `<Dependent>` element for the component that needs it. Match each entry against the component that the error message names. The `type` attribute is a component type code, such as `62` for a site map, `300` for a canvas app, or `380` for an environment variable definition. For the full list of codes, see the **ComponentType** choices in the [Solution Component table reference](/power-apps/developer/data-platform/reference/entities/solutioncomponent#componenttype-choicesoptions). For an example of an entry, see [Error calculating dependencies for this component](an-error-calculating-dependencies.md).

2. Expand each section of dependencies, and mitigate the issue based on the type of dependencies that are described in the following sections. After the missing dependencies are restored or updated, retry the import.

> [!NOTE]
> In the source environment, you can inspect how components depend on each other. For more information, see [View dependencies for a component in Power Apps](/power-apps/maker/data-platform/view-component-dependencies).

The following table summarizes what each section of the **Missing dependencies** page means and how to resolve it.

| Section on the **Missing dependencies** page | What it means | How to resolve it |
|---|---|---|
| **Applications** | The solution needs a Dynamics 365 application that is missing or outdated in the target environment. | Install or update the application, or select **Deploy Dependencies** for first-party applications. |
| **Managed Solutions** | The solution needs another managed solution that isn't in the target environment. | Import the same version of that solution that's in the source environment. |
| **Unmanaged Components** | The solution needs unmanaged customizations from the source environment's Active solution. | Add the components to the solution, or remove the dependency, and then export again. |
| **Deprecated Applications** | The solution depends on an application that's no longer available. | Remove the dependency before you import. |

The following sections describe each resolution in detail.

### Missing dependencies coming from a Dynamics 365 application

This issue occurs if the solution relies on components from Dynamics 365 applications that are missing or outdated in the target environment. You can find these dependencies in the **Applications** section of the **Missing dependencies** page. Each entry provides details about the missing application in the following format:

_<solution_name> (<solution_version>) from <application_name>_

Next to the application name is an **Install** or **Update** button that redirects you to the Power Platform admin center.

:::image type="content" source="media/missing-dependency-on-solution-import/missing-dependencies-applications-section.png" alt-text="The Applications section of the Missing dependencies page lists applications that are missing or outdated." lightbox="media/missing-dependency-on-solution-import/missing-dependencies-applications-section.png":::

To work around this issue, use one of the following methods:

- If the application isn't installed in the target environment:

  - System administrators can use the **Install** button to be redirected to the [application installation](/power-platform/admin/manage-apps#install-an-app) page in the Power Platform admin center. Alternatively, a system administrator can directly go to the [application installation](/power-platform/admin/manage-apps#install-an-app) page to install the application in the Power Platform admin center.
  - Non-system administrators can use the **Copy Install Link** button to copy the application installation link and ask their system administrator to install the application. 

- If the application is installed but outdated in the target environment:

  - System administrators can use the **Update** button to open the application update page in the Power Platform admin center.
  - Non-system administrators can use the **Copy Update Link** button to copy the application update link and ask their system administrator to update the application.

### Missing dependencies coming from a first-party Dynamics 365 application

A solution might depend only on components from first-party Dynamics 365 applications that are missing or outdated in the target environment. In this situation, the system might be able to automatically update or install these components, and no manual action is required from the user.

The **Missing dependencies** page displays the **Deploy Dependencies** option. If you select this option, and then select the **Import** button, the system first installs or updates the required dependencies, and then imports the solution. If the update or installation of a dependent application fails, the solution import also fails. You can track the status of these updates or installations on the solution history page.

:::image type="content" source="media/missing-dependency-on-solution-import/missing-dependencies-first-party-application.png" alt-text="The Applications section of the Missing dependencies page showing a first-party application that can be auto installed or updated from the system." lightbox="media/missing-dependency-on-solution-import/missing-dependencies-first-party-application.png":::

### Missing dependencies from another managed solution

This issue occurs when the solution relies on components from another managed solution that's missing in the target environment. You can find these dependencies in the **Managed Solutions** section of the **Missing dependencies** page. Expand the section to see additional details.

:::image type="content" source="media/missing-dependency-on-solution-import/missing-dependencies-managed-solutions-section.png" alt-text="The Managed Solutions section of the Missing dependencies page shows solution dependencies." lightbox="media/missing-dependency-on-solution-import/missing-dependencies-managed-solutions-section.png":::

To work around this issue, import the same version of the solution that's installed in the source environment into the target environment.

### Missing dependencies on unmanaged components in the Active solution

This issue occurs when the solution relies on unmanaged customizations from the source environment that aren't included in the solution and are missing in the target environment. The **Active** solution represents the unmanaged layer of an environment, where unmanaged customizations reside. For more information, see [Solution layers](/power-platform/alm/solution-layers-alm).

You can find these dependencies in the **Unmanaged Components** section of the **Missing dependencies** page. Expanding the section provides additional details.

:::image type="content" source="media/missing-dependency-on-solution-import/missing-dependencies-unmanaged-components.png" alt-text="The Unmanaged Components section of the Missing dependencies page shows solutions that rely on unmanaged components." lightbox="media/missing-dependency-on-solution-import/missing-dependencies-unmanaged-components.png":::

To work around this issue, use one of the following methods:

- Return to the source environment, add the missing components to the solution, export the solution again, and then import it into the target environment.
- If the target environment doesn't need the missing component, remove the dependency on it in the source environment, export the solution again, and then import it into the target environment.

## Workaround 2: Best practices to prevent missing dependency errors

When you create a solution in Power Platform, you often reuse existing components for improved consistency and development speed. There are some key considerations for reusing existing objects across environments.

### Component availability in target environments

If your solution has dependencies on components (such as tables, flows, or apps) in the source environment, those components must also exist in the target environment when you deploy the solution. This requirement applies to both pipeline deployments and manual importing. If components are missing in the target environment, a missing dependency error occurs during import.

### Select only necessary components

To avoid dependency problems, don't include entire tables or components if you need only a subset of their elements (for example, specific columns, views, or forms). Adding unnecessary elements can cause:

- Increased solution complexity
- Multiple managed layers that are applied to components
- Potential conflicts during updates

Instead, include only the parts of the component that your solution actively uses.

### Avoid modifying components in managed solutions

Don't make changes directly to components that are part of a managed solution. Such changes create an unmanaged layer on top of the managed component. This unmanaged layer can:

- Override updates from the source managed solution
- Cause inconsistencies across environments
- Prevent changes (such as updates to Power Automate flows or table configurations) from being reflected correctly after deployment

Always apply changes within an unmanaged solution or extend functionality by using solution layering. For more information about solution layering, see [Solution layers](/power-platform/alm/solution-layers-alm).

### Avoid dependencies on deprecated applications

Avoid taking dependencies on deprecated applications. Deprecated applications are no longer available for installation or update. You can find these dependencies in the **Deprecated Applications** section of the **Missing dependencies** page. Expanding the section provides additional details.

:::image type="content" source="media/missing-dependency-on-solution-import/deprecated-applications.png" alt-text="Screenshot that shows the Deprecated Applications section of the Missing dependencies page.":::

Remove any dependencies between solution components and deprecated applications before importing your solution.

### Keep environments aligned

To minimize version-related dependency errors, follow these best practices:

- Keep all environments (such as development, test, and production) aligned to the same Dataverse and app versions.
- Install standard first-party solutions in every target environment before you import a dependent solution.

## What to do if the error persists after you resolve the dependencies

If the import still fails after you apply the workarounds, try the following steps:

1. Confirm that the source and target environments run the same Dataverse and application versions. For more information, see [Environment version mismatch warning during solution import](version-mismatch-on-solution-import.md).
1. Export the solution again from the source environment after you add all the required components, and then retry the import.

## Related content

- [Organize your solutions](/power-platform/alm/organize-solutions)
- [Solution checker enforcement](/power-platform/admin/managed-environment-solution-checker)
