---
layout: default-layout
title: Can Barcode Reader SDK read PDF files? Do I need to pay for this feature?
keywords: Dynamsoft Barcode Reader, FAQ, DBR Introduction, General, PDF
description: Can Barcode Reader SDK read PDF files? Do I need to pay for this feature?
needAutoGenerateSidebar: false
---

# Can Barcode Reader SDK read PDF files? Do I need to pay for this feature?

Yes — **Dynamsoft Barcode Reader supports reading barcodes from PDF files** (see the official [Features](https://www.dynamsoft.com/barcode-reader/features/#Decode-Barcodes) page).

- **Server and desktop editions:** read PDF files with a file path, a `FileFetcher`, or a `DirectoryFetcher`.
- **Mobile edition (Android and iOS):** read PDF files with a `FileFetcher`, with `captureMultiPages()` on Android, or with `captureMultiPagesFromFile` on iOS.
- **JavaScript edition:** version 11.6.2000 and later read PDF files with [`captureMultiPages()`](https://www.dynamsoft.com/capture-vision/docs/web/programming/javascript/api-reference/capture-vision-router/single-image-processing.html#capturemultipages). Load a WebAssembly build with PDF support first, because the default `auto` setting does not select one:

```javascript
// Set the Wasm type before any call that loads Wasm, such as initLicense() with executeNow.
Dynamsoft.Core.CoreModule.wasmLoadOptions = { wasmType: "ml-simd-with-pdf" };
// Set your license key here.
await Dynamsoft.Core.CoreModule.loadWasm();
const router = await Dynamsoft.CVR.CaptureVisionRouter.createInstance();
// pdfFile is a Blob, for example from an <input type="file"> element.
const results = await router.captureMultiPages(pdfFile, "ReadBarcodes_Default");
```

### Do I need an extra license to read PDF files?
No. **Reading from PDF files does not require any additional license**. It is fully included in the standard SDK license.

### How to scan specific pages of a PDF file?
When processing PDF files, you can use the **[`set_pages()`](https://www.dynamsoft.com/capture-vision/docs/server/programming/python/api-reference/utility/directory-fetcher.html?product=dbr&lang=python#set_pages)** method to specify which pages should be scanned.  
This helps improve performance by avoiding unnecessary page processing.

- DirectoryFetcher

```python
# Example DirectoryFetcher: process only page 1 and page 3
# (page indexes are 0-based)
fetcher = DirectoryFetcher()
fetcher.set_directory("PATH_TO_YOUR_FOLDER")
fetcher.set_pages([0, 2])

cvr.set_input(fetcher)
```

- FileFetcher

```python
# Example FileFetcher: process only page 1 and page 3
# (page indexes are 0-based)
fetcher = FileFetcher()
fetcher.set_file("PATH_TO_YOUR_PDF")
fetcher.set_pages([0, 2])

cvr.set_input(fetcher)
```

### Additional Note: Multithreading Limitation
Please be aware that **PDF decoding does not support multithreading**.  
Even if your application uses multiple threads, PDF files will still be processed **single-threaded** due to the way PDF pages are handled internally.

If you need higher performance, it is recommended to **convert PDF pages into images** and then decode them in parallel.
