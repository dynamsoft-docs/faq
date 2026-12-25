---
layout: default-layout
title: How to create custom settings template? - Dynamsoft Barcode Reader Server FAQs
keywords: Dynamsoft Barcode Reader, FAQ, DBR Introduction, General, runtime settings, template
description: How to create custom settings template?
needAutoGenerateSidebar: false
---

# How to create custom settings template?

One of the strengths of the Dynamsoft Barcode Reader is its wide range of customizable options that can optimize the performance of the SDK. Whether your priority is read rate or speed, these settings can be tailored to suit various use cases.

If you are looking to create your own custom settings template for use with the [InitSettingsFromFile](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/api-reference/capture-vision-router/settings.html?product=dbr&repoType=server#initsettingsfromfile) method, please follow these steps:

1. Visit the main [online demo](https://demo.dynamsoft.com/barcode-reader/).

2. Locate the **Settings** panel. Click on the **Advanced** tab to access the full range of options.

3. Modify the settings as needed.

4. To obtain the template, click on the **Template** tab, where you can find the full settings as JSON under **Current Settings (JSON)**.

5. Copy the JSON code from the **Template** tab and paste it into your own JSON file, or click on the **Download template** icon to get the JSON file directly from the demo.

6. The downloaded template corresponds to the specific version of Dynamsoft Barcode Reader, specified in the page header (e.g. "ver. 11.4.20"). Please make sure to use the template with the same version. Otherwise, it may have conflicts.

With these steps, you will have your own template ready for use with the [InitSettingsFromFile](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/api-reference/capture-vision-router/settings.html?product=dbr&repoType=server#initsettingsfromfile) method!

For more information on using `InitSettingsFromFile` method, please refer to [Use SimplifiedCaptureVisionSettings or JSON Template](https://www.dynamsoft.com/barcode-reader/docs/core/programming/features/use-runtimesettings-or-templates.html).