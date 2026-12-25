---
layout: default-layout
title: Restricting Scanning to Specific Document Types - MRZ Scanner JS FAQs
keywords: Dynamsoft MRZ Scanner, FAQ, restrict document type, passport only, MRZScannerConfig, mrzFormatType
description: How do I restrict scanning to specific document types (e.g., only passports)? - MRZ Scanner JS FAQs.
needAutoGenerateSidebar: true
---

# How do I restrict scanning to specific document types (e.g., only passports)?

You can restrict the Dynamsoft MRZ Scanner to only scan specific document types by setting the `mrzFormatType` property of [`MRZScannerConfig`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzscannerconfig). Specify an array of formats to limit scanning. For example, to allow only passports (TD3) and TD1 ID cards:

```js
const mrzScanner = new Dynamsoft.MRZScanner({
    license: "YOUR_LICENSE_KEY",
    mrzFormatType: ["td3_passport", "td1_id"]
});
````

The format selector is hidden by default. If you set `scannerViewConfig.showFormatSelector` to `true`, it shows a button for each category (passport, ID, visa) that `mrzFormatType` enables. If more than one category is enabled, it also shows a button for all of them. If all the enabled formats belong to one category, leave `showFormatSelector` at `false`.

---

| **Format**     | **Value**      |
| -------------- | -------------- |
| Passport (TD3) | "td3_passport" |
| ID Card (TD1)  | "td1_id"       |
| ID Card (TD2)  | "td2_id"       |
| Visa (MRV-A)   | "mrva_visa"    |
| Visa (MRV-B)   | "mrvb_visa"    |

---

> 💡 **Note**:
> Limiting the formats to the documents that you expect enhances user experience and accuracy.

