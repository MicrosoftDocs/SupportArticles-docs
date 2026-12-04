---
title: WebView2 Blank or White Page Diagnostics
description: If a WebView2 control shows a blank or white page, check the control layout, initialization order, navigation results, DevTools, and process failures.
ms.date: 11/30/2026
ms.reviewer: yejxu, luden, wshao
ms.custom: 'sap:Web Platform and Development\WebBrowser and WebView2 controls'
ai-usage: ai-assisted
---

# WebView2 control shows a blank or white page

## Summary

If a Microsoft Edge WebView2 control in your app shows a blank, white, or transparent area instead of web content, log the WebView2 events in the order they fire to narrow down the cause. WebView2 might not have initialized, navigation might have failed, the page might have loaded without rendering content, or a WebView2 process might have stopped.

## Symptoms

You might see one or more of these symptoms:

- The WebView2 control is white, transparent, or empty.
- The `NavigationCompleted` event fires, but no content is visible.
- DevTools shows that the page's HTML loaded, but the control still looks blank.
- The same URL displays correctly in Microsoft Edge.

## Cause

A blank WebView2 control usually has one of these causes:

- The control is hidden, has zero size, or is covered by another element.
- The app navigates or calls `CoreWebView2` APIs before initialization finishes.
- Navigation fails because of an issue such as a network, proxy, or certificate error.
- The page loads, but a script error, a blocked resource, or a Content Security Policy (CSP) rule stops it from rendering.
- A renderer or graphics processing unit (GPU) process stops, or security software blocks a WebView2 process.

## Check the control layout and initialization

1. Make sure that the control and each parent element are visible, have a nonzero width and height, and aren't covered by another element.
1. Wait for initialization before you navigate. In Windows Forms and Windows Presentation Foundation, `await` the `EnsureCoreWebView2Async` method before you call `CoreWebView2` APIs. In WinUI 3, wait for initialization or set the `Source` property and let the control initialize itself.
1. Log the following events in the order they fire: `CoreWebView2InitializationCompleted`, `NavigationStarting`, `ContentLoading`, `DOMContentLoaded`, `NavigationCompleted`, and `ProcessFailed`. Use the last event to identify where the process stopped.

## Check WebView2 navigation results and errors

1. In the `NavigationCompleted` event handler, log `IsSuccess` and `WebErrorStatus`.
1. If `IsSuccess` is `false`, use `WebErrorStatus` to find the reason, such as a certificate, DNS, or connection error.
1. To check only whether the URL is reachable, open it in Microsoft Edge on the same device. WebView2 and Microsoft Edge can use different proxy settings, policies, and user data, so a page that opens in the browser might still be unreachable in WebView2.

## Inspect the page in DevTools

1. To open DevTools, select and hold (or right-click) the control, and then select **Inspect**. Alternatively, call `CoreWebView2.OpenDevToolsWindow()`.
1. In the **Console** tool, look for script errors. Also look for messages that start with "Refused to load" or "Refused to execute" because they point to CSP rules.
1. In the **Network** tool, make sure that scripts, style sheets, and data requests succeed.
1. In the **Elements** tool, check whether the page contains content that's hidden by CSS.

If a CSP rule blocks resources that belong to the page, correct the CSP on the server or in the packaged content. Don't remove CSP headers in the `WebResourceRequested` event as a workaround.

## Check for WebView2 process failures

1. Handle the `ProcessFailed` event and log `ProcessFailedKind`, `Reason`, and `ExitCode`.
1. In Task Manager, check whether the WebView2 renderer and GPU processes are running under the app.
1. Check Event Viewer and security software logs for blocked `msedgewebview2.exe` processes. For recovery steps, see [Handling process-related events in WebView2](/microsoft-edge/webview2/concepts/process-related-events).

## Collect data before contacting Microsoft Support

If you contact Microsoft Support, collect the following information and include it with your support request:

- **App details**. Include the framework, packaging model, WebView2 SDK version, and runtime version.
- **Event log**. Include the WebView2 events in the order they fired, along with the `NavigationCompleted` and `ProcessFailed` arguments.
- **DevTools output**. Include the **Console** and **Network** output from the blank page. Remove sensitive data.
- **Screenshot**. Capture the app so that the blank control and its position are visible.

## Related content

- [Navigation events for WebView2 apps](/microsoft-edge/webview2/concepts/navigation-events)
- [Develop secure WebView2 apps](/microsoft-edge/webview2/concepts/security)
- [Prevent security tools from blocking WebView2 apps](/deployedge/webview2-security-tools)
