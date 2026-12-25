---
layout: default-layout
title: Debug Mode - Dynamsoft Barcode Reader Mobile FAQs
keywords: Dynamsoft Barcode Reader, FAQ, Mobile, tech basic, debug mode, ios, android
description: How to use Debug Mode in Barcode Scanner X? - DBR Mobile FAQs.
needAutoGenerateSidebar: true
---

# How to use Debug Mode in Barcode Scanner X?

If you are experiencing app crashes in your own application or you’ve come across some barcode(s) that you can’t read and you have exhausted all of the other troubleshooting methods, Debug Mode of the [BarcodeScannerX](https://www.dynamsoft.com/barcode-reader/sdk-mobile/#mobile-demo) demo app can help offer one last effort to resolve these issues.

This next section will explain how to toggle on debug mode on the demo app, and will then dive into how to collect crash logs and/or image samples.

1. From the home screen, go to Any Codes.

    <img src="{{site.dbr_mobile_assets}}any_codes.png" alt="Home screen with Any Codes selected"  width="50%" height="50%">

2. Tap the settings icon at the top-right corner.

    <img src="{{site.dbr_mobile_assets}}any_codes_setting.png" alt="Settings icon at the top-right corner of Any Codes"  width="50%" height="50%">

3. Tap Debug Mode to see the drop-down list.

    <img src="{{site.dbr_mobile_assets}}debug_mode.jpg" alt="Debug mode"  width="50%" height="50%">

### Debug Mode - Crash Logger

If you are encountering an app crash caused by Dynamsoft Barcode Reader or Dynamsoft Camera Enhancer SDK, you need to use the Crash Logger.

1. Toggle on Crash Logger

    <img src="{{site.dbr_mobile_assets}}crash_toggle_on.jpg" alt="Crash toggle on"  width="50%" height="50%">

2. After Crash Logger is toggled on, please go ahead and scan codes until you reproduce the crash issue.

3. After the app crashes, re-open the BarcodeScannerX app and go to Any Codes -> settings. Tap the "Share" button to share the log files with the [Dynamsoft support team](https://www.dynamsoft.com/contact/?ver=latest).

    <img src="{{site.dbr_mobile_assets}}crash_share.jpg" alt="Crash share"  width="50%" height="50%">

### Debug Mode - Image Cropper

If you are having trouble reading barcodes, you should use the Image Cropper to capture some sample image(s) or frame(s) and send them to the Dynamsoft Support Team:

1. Toggle on Image Cropper

    <img src="{{site.dbr_mobile_assets}}image_cropper_toggle.jpg" alt="Image crop toggle on"  width="50%" height="50%">

2. After Image Cropper is toggled on, an image crop icon will show up at the bottom left of Any Codes.

    <img src="{{site.dbr_mobile_assets}}crop.jpg" alt="Image crop icon"  width="50%" height="50%">

3. Tap the image crop icon to crop and share the original frames with the [Dynamsoft support team](https://www.dynamsoft.com/contact/?ver=latest). Our support team will investigate the video frames and get back to you with a solution as soon as possible.

