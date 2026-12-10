---
title: Troubleshoot Application Insights JavaScript SDK for webpages
description: Troubleshoot Application Insights JavaScript SDK issues on webpages, such as 0 page view values, correlation header errors, and duplicate telemetry. Learn how to fix them.
ms.date: 12/10/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.service: azure-monitor
ms.devlang: javascript
ms.custom: sap:Missing or Incorrect data after enabling Application Insights in Azure Portal, devx-track-js
ms.reviewer: mmcc, toddfous, aaronmax
ai-usage: ai-assisted
---
# Troubleshoot Application Insights JavaScript SDK for webpages

This article helps you troubleshoot [Application Insights JavaScript SDK for webpages](/azure/azure-monitor/app/javascript) issues, such as zero page view values, correlation header errors, duplicate telemetry, and long dependency durations, and offers strategies to fix them.

[!INCLUDE [Azure Help Support](../../../../includes/azure/application-insights-sdk-support.md)]

## I see a "0" value recorded for page views in Application Insights

This value is by design when you instrument Single Page Applications (SPA). See the following [GitHub issue](https://github.com/microsoft/ApplicationInsights-JS/issues/1139). 

Use any of the following workarounds, as appropriate: 

- Manually calculate the duration between different route changes in the app, and feed that duration value into the `trackPageView()` method. See details [here](https://github.com/microsoft/ApplicationInsights-JS/issues/1139#issuecomment-566169033).
- Use the `startTrackPageView()` and `stopTrackPageView()` methods as timers to calculate page load durations. See details [here](https://microsoft.github.io/ApplicationInsights-JS/webSdk/applicationinsights-web/classes/ApplicationInsights.html#startTrackPage).
- Use sample app duration measuring for the SPA app. See details [here](https://github.com/microsoft/applicationinsights-react-js?tab=readme-ov-file#example-of-measuring-page-duration-in-an-spa).
- Manually set an `overridePageViewDuration` value. See details [here](https://github.com/microsoft/ApplicationInsights-JS#:~:text=overridePageViewDuration).

## I get the following error message: "Failed to get Request-Context correlation header as it might not be included in the response or not accessible"

The `correlationHeaderExcludedDomains` configuration property is an exclude list that disables correlation headers for specific domains. This option is useful if you include headers that cause the request to fail or not to be sent because of a third-party server configuration. This property supports wildcards. Therefore, you can specify a value such as `*.queue.core.windows.net`. Avoid adding the application domain to this property because doing this stops the SDK from including the required distributed tracing headers, `Request-Id`, `Request-Context`, and `traceparent`, as part of the request.

## I'm not sure how to update my third-party server configuration

The server side must be able to accept connections that have certain headers. Depending on the `Access-Control-Allow-Headers` configuration on the server side, it's often necessary to extend the server-side list by manually adding the `Request-Id`, `Request-Context`, and `traceparent` (W3C distributed header) headers. For example, the configuration might resemble the following text:

`Access-Control-Allow-Headers: Request-Id, traceparent, Request-Context, <your-header1>, ...`

## I'm receiving duplicate telemetry data from the Application Insights JavaScript SDK

If the SDK reports correlation recursively, enable the configuration setting of `excludeRequestFromAutoTrackingPatterns` to exclude the duplicate data. This scenario might occur if you use connection strings. The syntax for the configuration setting is `excludeRequestFromAutoTrackingPatterns: [<endpointUrl>]`.

## Browser dependencies show unexpectedly long durations

Automatically collected browser dependencies can sometimes report a much longer duration than the corresponding server request.

The Application Insights JavaScript SDK measures a browser dependency from when it observes the request start until it observes completion. If JavaScript execution is delayed, for example because the browser's main thread is busy, the page is frozen, or execution is paused, the SDK can observe completion after the underlying network request finishes.

As a result, a long browser dependency duration doesn't necessarily indicate slow server processing or delayed Azure Monitor ingestion.

To investigate, follow these steps:

1. **Confirm how the dependency was collected.** Determine whether it was automatically collected or whether application code supplied its timestamp or duration.
1. **Compare the correlated server request.** Match the dependency ID with the server request's parent ID and operation ID. Don't rely on operation ID alone because an operation can contain multiple requests.
1. **Compare browser Resource Timing.** If [enableAjaxPerfTracking](/azure/azure-monitor/app/javascript-sdk-configuration?tabs=javascriptwebsdkloaderscript#performance-manager) is enabled and Resource Timing is available, compare its duration with the dependency duration. A much shorter Resource Timing duration suggests a delay between network completion and the SDK observing completion, but doesn't identify the cause.
1. **Distinguish client delay from ingestion delay.** An older dependency timestamp doesn't by itself indicate ingestion delay because the dependency retains its original request-start time.

For example, if the server request takes **300 ms**, browser Resource Timing shows **320 ms**, and the browser dependency reports **8 seconds**, investigate browser execution or scheduling during the additional interval rather than assuming the server or network took 8 seconds.

Choose the measurement that matches what you want to monitor: **server request duration** for server-side processing, **Resource Timing** for browser resource-fetch timing, and **browser dependency duration** for the full interval observed by the JavaScript SDK.
 
If Resource Timing is missing or invalid, don't assume the dependency duration is incorrect or substitute the server duration.

Flushing queued telemetry doesn't complete an outstanding request or recalculate its duration. Starting a new session also doesn't reset an in-progress dependency's timing.

## I'm experiencing connectivity issues between my application host and the ingestion service

Application Insights SDKs and agents send telemetry to the ingestion service as REST calls to ingestion endpoints. To test connectivity from your web server or application host device to the ingestion service endpoints, use raw REST clients from PowerShell or [curl](https://curl.se/docs/manpage.html) commands. For more information, see [Troubleshoot missing application telemetry in Azure Monitor Application Insights](../investigate-missing-telemetry.md).

[!INCLUDE [Third-party disclaimer](../../../../includes/third-party-contact-disclaimer.md)]

 
