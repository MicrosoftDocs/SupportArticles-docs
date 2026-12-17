---
title: Camera pictures are blurry or not focused
description: Improves camera quality in the Dynamics 365 Field Service mobile app on iOS devices by switching to the native iOS camera app.
ms.reviewer: jobaker, v-wendysmith, v-shaywood
ms.date: 12/16/2026
ms.custom: sap:Mobile application\Issues with performance
---
# Camera pictures are blurry or not focused in the Field Service mobile app

## Summary

The Microsoft Dynamics 365 Field Service [mobile app](/dynamics365/field-service/mobile-powerapp-windows) uses a custom camera implementation that's activated by default. The custom camera implementation help prevent the app from reloading due to high memory usage.

## Symptoms

When you take a picture with the camera in the Field Service mobile app on iOS devices, the pictures might be blurry and don't meet the quality standard.

## Solution

The preview image quality in the camera is lower by design. To get higher quality pictures, use the native iOS camera app instead. Go to the app settings of the Field Service mobile app on your iOS device and turn off the **Use in-app camera** setting.

Because the camera consumes some resources along with the Field Service application, it might lead to memory issues that cause the application to crash. In that case, switch back to the Field Service camera.
