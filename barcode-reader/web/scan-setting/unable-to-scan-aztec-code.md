---
layout: default-layout
title: Why am I unable to scan an Aztec code in the helloworld sample? - Dynamsoft Barcode Reader Web FAQs
keywords: Dynamsoft Barcode Reader, FAQ, tech basic, hello world sample, aztec code
description: Why am I unable to scan an Aztec code in the helloworld sample?
needAutoGenerateSidebar: false
---

# Why am I unable to scan an Aztec code in the helloworld sample?

## For version 10 and above
```javascript
let settings = await router.getSimplifiedSettings("ReadSingleBarcode");
settings.barcodeSettings.barcodeFormatIds =
  Dynamsoft.DBR.EnumBarcodeFormat.BF_AZTEC;
await router.updateSettings("ReadSingleBarcode", settings);
await router.startCapturing("ReadSingleBarcode");
```

## For versions earlier than 8.6

The reason for this is that these versions of the JavaScript edition default to the `compact engine`, rather than the `full engine`. From version 8.6, the full engine is the default. The compact engine currently only supports `1D`, `QR`, `PDF417`, and `DataMatrix` codes.

To switch to the full engine, please call the following before creating the `BarcodeReader/BarcodeScanner` instance:

```javascript
Dynamsoft.DBR.BarcodeScanner._bUseFullFeature = true;
```
