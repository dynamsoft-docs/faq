---
layout: default-layout
title: What are the general troubleshooting steps if I fail to scan barcodes from camera? - Dynamsoft Barcode Reader Web FAQs
keywords: Dynamsoft Barcode Reader, FAQ, Troubleshooting / User Cases, general troubleshooting, decode fails
description: What are the general troubleshooting steps if I fail to scan barcodes from camera?
needAutoGenerateSidebar: false
---

# What are the general troubleshooting steps if I fail to scan barcodes via the camera?

You may sometimes experience issues when trying to scan some barcodes using your device via the camera. There are various factors that could play into this, such as camera resolution, lighting condition(s), damage level of the barcode, or improper scanning settings.

Generally, with some setting changes via our APIs, Dynamsoft Barcode Reader JavaScript SDK is able to adapt to your unique usage scenario and deliver great performance.


## Step 1 - try different scan settings with our standard online demo
1. The first thing is to try the [JavaScript online demo](https://demo.dynamsoft.com/barcode-reader-js/). If the barcode is not being picked up under normal settings, let's try out some different settings in the demo. By default, the demo runs in the Speed First mode, which you can see under "Settings". To potentially improve the performance, we recommend trying out the other available mode in the demo: Read Rate First. This will prioritize read rate over speed, while Speed First will prioritize speed over accuracy or read rate. 

      <img src="{{site.dbr_web_assets}}read-rate.png" alt="Read Rate First selected in the demo settings"  width="50%" height="50%">


2. Enable Full HD resolution in the demo <Br>
      <img src="{{site.dbr_web_assets}}full-hd.jpg" alt="Full HD"  width="50%" height="50%">


## Step 2 - capture image frames and send to Dynamsoft for analysis

1.  Go to [JavaScript online demo debug mode](https://demo.dynamsoft.com/barcode-reader-js?debug=true) -> Click "START SCAN" with any desired option -> Click the "Settings" button -> Place the barcode inside the scan region -> Click the capture button in the top-right corner of the settings panel -> A zip file that contains 8 frames will be downloaded. 

      <img src="{{site.dbr_web_assets}}captured-frame.png" alt="Capture button in the demo settings panel"  width="50%" height="50%">

2. Share the video frames set with [Dynamsoft Support team](https://www.dynamsoft.com/contact/). Our support team will investigate the video frames and get back to you with a solution as soon as possible.

