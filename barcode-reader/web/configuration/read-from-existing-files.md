---
layout: default-layout
title: Can I read barcodes from existing files? - Dynamsoft Barcode Reader Web FAQs
keywords: Dynamsoft Barcode Reader, FAQ, tech basic, existing file
description: Can I read barcodes from existing files?
needAutoGenerateSidebar: false
---

# Can I read barcodes from existing files?

Yes, the JavaScript SDK supports reading from a file in local memory. 

## Version 10 and above
```javascript
let router = await Dynamsoft.CVR.CaptureVisionRouter.createInstance();
// Use the router to perform a job.
// imageFile is a Blob, for example from an <input type="file"> element. An image URL works too.
let results = await router.capture(imageFile, "ReadSingleBarcode");
// ...
// Release the resources after the job is finished.
router.dispose();
```
> [This article](https://www.dynamsoft.com/barcode-reader/docs/web/programming/javascript/samples-demos/index.html) shows more details.

## Version 9.x
```javascript
let reader = await Dynamsoft.DBR.BarcodeReader.createInstance();
let results = await reader.decode(imageSource);
```


