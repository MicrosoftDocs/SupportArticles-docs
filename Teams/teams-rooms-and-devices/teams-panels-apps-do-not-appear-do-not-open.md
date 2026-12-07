---
title: Teams Panels apps don't appear or don't open
description: Describes why apps assigned through an app setup policy don't appear on Teams Panels or appear but don't open, and provides a resolution.
ms.topic: troubleshooting
audience: Admin
ai-usage: ai-assisted
applies to: Microsoft Teams
author: Cloud-Writer
ms.author: meerak
ms.reviewer: shupadh, joshj, iztoth, taherr, gurug, migferreira
ms.date: 12/07/2026
---

# Teams Panels apps don't appear or don't open

## Summary

This article helps you diagnose issues with extensibility apps on Teams Panels when an app doesn't appear after you assign it through an app setup policy, or when the app appears on the panel but doesn't open.

## Symptoms

You experience one of the following issues on a Teams Panel:

- An app that you add to an app setup policy in the Microsoft Teams admin center doesn't appear on the device.
- An app appears on the panel, but it doesn't open.

## Cause

This issue can occur for one of the following reasons:

- Teams Panels support only static tabs with the **personal** scope. If the app uses another app type or scope, the app doesn't appear on the device.
- The app setup policy isn't configured correctly.
- The app manifest is missing required information or doesn't match the Microsoft Teams manifest schema. In this case, the app might appear on the panel but not open.

## Resolution

Use the resolution that's appropriate for your scenario.

### If the app doesn't appear on the panel

1. Confirm that the app is supported on Teams Panels. Open the app manifest and verify that the `staticTabs` section includes the `scopes` property with the value `personal`.
1. If the app doesn't use a static tab with the `personal` scope, update the app design or manifest so that it meets the Teams Panels requirements.
1. Review the app setup policy configuration in the Microsoft Teams admin center and make sure that the correct app is assigned through the intended policy.

For setup requirements and supported app behavior on Teams Panels, see the public documentation for extensibility apps on Teams Panels.

### If the app appears but doesn't open

1. Open the app manifest, and verify that it conforms to the Microsoft Teams manifest schema.
1. Make sure that all required manifest fields contain valid values, including fields such as `id`, `name`, and the `contentUrl` property in `staticTabs`.
1. Update the manifest if any required value is missing or invalid.

For manifest requirements, see the public documentation for the Microsoft Teams manifest schema.

## More information

For related guidance, see these public articles:

- Extensibility apps on Teams Panels
- Build tabs for Microsoft Teams
- Manifest schema for Microsoft Teams
