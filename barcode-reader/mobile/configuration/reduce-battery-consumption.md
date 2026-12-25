---
layout: default-layout
title: Reduce battery consumption - Dynamsoft Barcode Reader Mobile FAQs
keywords: Dynamsoft Barcode Reader, FAQ, Mobile, Android, iOS, battery, consumption
description: Learn how to reduce battery consumption in Android and iOS apps using Dynamsoft Barcode Reader.
needAutoGenerateSidebar: true
---

# How can I reduce battery consumption?

If you're noticing high battery consumption while using Dynamsoft Barcode Reader (DBR) in your mobile application, there are several ways to optimize power usage based on your scanning scenario. The following tips apply to both Android and iOS unless otherwise noted.

---

## 🔋 General Recommendations

### Non-continuous video scanning

If scanning is only needed occasionally, be sure to stop the camera and barcode processing once the task is complete.  
Call `close` on the `CameraEnhancer` instance ([Android](https://www.dynamsoft.com/camera-enhancer/docs/mobile/programming/android/primary-api/camera-enhancer.html#close), [iOS](https://www.dynamsoft.com/camera-enhancer/docs/mobile/programming/ios/primary-api/camera-enhancer.html#close)) to stop the camera. Then call the appropriate method to stop capturing:

- **Android**: [`stopCapturing`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/android/api-reference/capture-vision-router/multiple-file-processing.html?product=dbr&lang=android#stopcapturing)  
- **iOS**: [`stopCapturing`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/ios/api-reference/capture-vision-router/multiple-file-processing.html?product=dbr&lang=objectivec-swift#stopcapturing)

This ensures that system resources like the camera and CPU are properly released, reducing battery drain.

---

### Continuous video scanning

In continuous scanning mode, you can reduce the scanning frequency to conserve energy. Both Android and iOS SDKs provide a setting for this:

- **Property**: `minImageCaptureInterval`  
- **Class**:
  - Android: [`SimplifiedCaptureVisionSettings`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/android/api-reference/capture-vision-router/auxiliary-classes/simplified-capture-vision-settings.html?product=dbr&lang=android)  
  - iOS: [`DSSimplifiedCaptureVisionSettings`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/ios/api-reference/capture-vision-router/auxiliary-classes/simplified-capture-vision-settings.html?product=dbr&lang=objectivec-swift)

Setting a **higher interval** reduces how often frames are fetched and processed, leading to:

- Fewer scans per second  
- Lower CPU/GPU usage  
- Extended battery life

This interval can be adjusted dynamically at runtime to strike the right balance between performance and power efficiency.

---