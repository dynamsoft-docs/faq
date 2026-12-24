---
layout: default-layout
title: How do Barcode Reader and Capture Vision versions relate? - Dynamsoft Barcode Reader FAQs
keywords: Dynamsoft Barcode Reader, FAQ, version, version number, Dynamsoft Capture Vision, DBR, DCV
description: Dynamsoft Barcode Reader and Dynamsoft Capture Vision have separate version numbers. See which versions belong together.
needAutoGenerateSidebar: false
---

# How do the versions of Dynamsoft Barcode Reader and Dynamsoft Capture Vision relate?

Dynamsoft Barcode Reader (DBR) and Dynamsoft Capture Vision (DCV) have separate version numbers, although DBR is part of the DCV architecture. The major versions belong together as follows:

| Dynamsoft Barcode Reader | Dynamsoft Capture Vision |
|---|---|
| 11.x | 3.x |
| 10.x | 2.x |

In DBR 11 and DCV 3, matching releases usually have the same numbers after the major version. For example, DBR 11.6.6000 and DCV 3.6.6000 belong together. Some releases exist for only one of the two products. For example, DCV 3.2.5000 for JavaScript does not have a matching DBR release.

In DBR 10 and DCV 2, these numbers differ more often. For example, the JavaScript packages of DBR 10.4.2000 and DCV 2.4.2000 contain the same version of the barcode reader module, but so do the packages of DBR 10.4.3100 and DCV 2.6.1000.

The two numbers are not interchangeable. A DBR package, such as `dynamsoft-barcode-reader-bundle`, has a DBR version. A DCV package, such as `dynamsoft-capture-vision-bundle`, has a DCV version. Many pages of the Capture Vision documentation apply to both products and give both versions, such as "Introduced in Dynamsoft Barcode Reader SDK version 11.2.1000 and Dynamsoft Capture Vision version 3.2.1000".
