---
layout: default-layout
title: How to get rid of the delay when opening the camera? - Dynamsoft Barcode Reader Web FAQs
keywords: Dynamsoft Barcode Reader, FAQ, delay,camera,loadwasm
description: How to get rid of the delay when opening the camera?
needAutoGenerateSidebar: false
---

# How to get rid of the delay when opening the camera?

## Version 10 and above
### 1. Invoke loadWasm
Preload `BarcodeReader` or other specified module proactively to save time on the initial decoding by skipping the module loading at the time of instance creation.

```javascript
// Version 11 and above
await Dynamsoft.Core.CoreModule.loadWasm();
// Version 10
await Dynamsoft.Core.CoreModule.loadWasm(["DBR"]);
```

Use only the line for your version.
### 2. Skip camera inspection
You can bypass camera selection using [ifSkipCameraInspection](https://www.dynamsoft.com/camera-enhancer/docs/web/programming/javascript/api-reference/camera-control.html#ifskipcamerainspection).
```javascript
	cameraEnhancer.ifSkipCameraInspection = true;
```

### 3. Pre-open camera in advance
Run the following code before calling `createInstance`.
```
navigator.mediaDevices.getUserMedia({video: true}).then(mediaStream=>{
  mediaStream.getTracks().forEach((track) => {
    track.stop();
  });
}, err=>{});
```

## Version 9
### 1. Invoke loadWasm in advance

```javascript
Dynamsoft.DBR.BarcodeReader.loadWasm();
```

### 2. Pre-open the camera in advance

Run the following code before calling `createInstance`.
```
navigator.mediaDevices.getUserMedia({video: true}).then(mediaStream=>{
  mediaStream.getTracks().forEach((track) => {
    track.stop();
  });
}, err=>{});
```

### 3. Skip Camera inspection(use default camera)

```javascript
scanner.ifSkipCameraInspection = true;
```
