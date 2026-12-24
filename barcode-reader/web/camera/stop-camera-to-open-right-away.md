---
layout: default-layout
title: How to stop the camera stream from opening right away after Dynamsoft Barcode Reader JS demo is loaded? - Dynamsoft Barcode Reader Web FAQs
keywords: Dynamsoft Barcode Reader, FAQ, tech basic, stop camera stream, start scanning
description: How to stop the camera stream from opening right away after DBR-JS demo is loaded?
needAutoGenerateSidebar: false
---

# How to stop the camera stream from opening right away after DBR-JS demo is loaded?

## Version 10 and above
```javascript
let startScanBtn = document.getElementById("StartScanning"); // double check the ID of the button

startScanBtn.addEventListener("click", async function () {
  const router = await Dynamsoft.CVR.CaptureVisionRouter.createInstance();
  let view = await Dynamsoft.DCE.CameraView.createInstance();
  const cameraEnhancer = await Dynamsoft.DCE.CameraEnhancer.createInstance(view);
  document.body.append(view.getUIElement()); // show the camera view
  router.setInput(cameraEnhancer);
  const resultReceiver = new Dynamsoft.CVR.CapturedResultReceiver();
  resultReceiver.onCapturedResultReceived = (result) => {
    /* Do something with the result */
  };
  router.addResultReceiver(resultReceiver);
  await cameraEnhancer.open();
  await router.startCapturing("ReadSingleBarcode");
})
```

## Version 9

Instead of creating the `BarcodeScanner` instance on page load, trigger the creation on the click of the `Start Scanning` button instead, as shown in the sample code below -

```javascript
let startScanBtn = document.getElementById("StartScanning"); // double check the ID of the button
startScanBtn.addEventListener("click", async function () {
  let scanner = await Dynamsoft.DBR.BarcodeScanner.createInstance();
  scanner.onFrameRead = (results) => {
    console.log(results);
  };
  scanner.onUniqueRead = (txt, result) => {
    alert(txt);
  };
  await scanner.show();
});
```
