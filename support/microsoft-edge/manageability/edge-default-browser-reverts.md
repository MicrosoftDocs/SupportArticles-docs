---
title: Microsoft Edge Default Browser Associations Don't Persist
description: If Microsoft Edge doesn't stay the default browser, check Windows app associations for HTTP, HTTPS, and .html files, including those set by Group Policy.
ms.date: 11/30/2026
ms.reviewer: yejxu, luden, wshao
ms.custom: 'sap:Manageability and Deployment\Group Policy: ADM template and MDM'
ai-usage: ai-assisted
---

# Microsoft Edge doesn't stay set as the default browser

## Summary

You set Microsoft Edge as the default browser, but links or `.html` files later open in another browser. Default associations that administrators deploy through Group Policy or mobile device management (MDM) might not take effect. Windows, not Microsoft Edge, stores these associations, so start by checking the default app settings in Windows.

## Symptoms

You might see one or more of these symptoms:

- You set Microsoft Edge as the default browser, but another browser becomes the default again after you sign out or restart.
- Windows shows the notification "An app default was reset."
- Some links or files open in Microsoft Edge, but others open in another browser. Affected associations can include `http`, `https`, `.htm`, `.html`, or `.pdf`.
- A default associations file that administrators deploy through Group Policy or MDM doesn't take effect.

## Cause

Windows stores a separate default app for each protocol and file type. Changing one association doesn't change the others. Common reasons that an association changes back include:

- A default associations configuration file that Group Policy or MDM deploys resets the associations each time you sign in.
- Another browser or app asks you to make it the default, and you accept.
- A Windows update or a profile reset resets associations, and Windows shows "An app default was reset."
- The deployed associations file doesn't match the installed Microsoft Edge channel, or Microsoft Edge isn't installed when Windows processes the file.

The [`DefaultBrowserSettingEnabled`](/deployedge/microsoft-edge-policies/defaultbrowsersettingenabled) policy applies only to Windows 7 and macOS. On Windows 10 and Windows 11, use a default associations configuration file.

## Set the defaults for each protocol and file type

1. In **Settings**, select **Apps** > **Default apps** > **Microsoft Edge**.
1. If Windows shows **Set default** at the top, select it.
1. Check each type in the list, especially **HTTP**, **HTTPS**, **.htm**, and **.html**. For each type that isn't set to Microsoft Edge, select the type and change it to **Microsoft Edge**.
1. Sign out and sign back in. Check whether the associations stay set.

## Find what resets Windows default app associations

- If the associations change back every time you sign in, a policy is likely applying a configuration file. In Command Prompt, run `gpresult /h "%TEMP%\gpresult.html"`. Open the report and look for **Set a default associations configuration file**.
- If your organization manages your device through MDM, ask your administrator whether it deployed the [`DefaultAssociationsConfiguration`](/windows/client-management/mdm/policy-csp-applicationdefaults#defaultassociationsconfiguration) setting.
- If the associations change after you use another browser, check that browser's settings for a prompt or option to make it the default browser.
- To capture the current associations, run the following command from an elevated Command Prompt.

  ```console
  Dism /Online /Export-DefaultAppAssociations:"%TEMP%\DefaultAssoc.xml"
  ```

  Review the `.html`, `.htm`, `http`, and `https` entries.

## Check the default associations file deployed by Group Policy or MDM

If you administer devices that use a default associations configuration file, check the following:

- Confirm that the device can reach the file when the user signs in. Group Policy processes the file at the next sign-in, not immediately.
- Confirm that the `ApplicationName` and `ProgId` values match the installed channel. For Microsoft Edge Stable, use `Microsoft Edge` with `MSEdgeHTM` for web types and `MSEdgePDF` for `.pdf`. Beta and Dev use different values.
- Confirm that Microsoft Edge is on the device before Windows processes the file. Windows doesn't apply associations for an app that isn't installed.
- Confirm that only one policy sets the configuration file. If both Group Policy and MDM set it, the result can differ from what you expect.

For the supported file format and deployment steps, see [Set Microsoft Edge as the default browser](/deployedge/edge-default-browser).

## Collect data before contacting Microsoft Support

If you contact Microsoft Support, collect the following information and include it with your support request:

- **Microsoft Edge version and channel**. Go to `edge://settings/help` and note the full version number.
- **Current associations**. Include the XML file that the `Dism /Online /Export-DefaultAppAssociations` command creates.
- **Group Policy report**. Include the `gpresult` HTML report from an affected user's session.
- **Deployed file**. Include the default associations configuration file if your organization deploys one.
- **Timing**. Note when the associations change, such as at sign-in, after an update, or after another browser runs.

## Related content

- [Export or Import Default Application Associations](/windows-hardware/manufacture/desktop/export-or-import-default-application-associations)
- [Policy CSP - ApplicationDefaults](/windows/client-management/mdm/policy-csp-applicationdefaults)
