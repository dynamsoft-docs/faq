---
layout: default-layout
title: Can Barcode Reader SDK read PDF files? Do I need to pay for this feature?
keywords: Dynamsoft Barcode Reader, FAQ, DBR Introduction, General, PDF
description: Can Barcode Reader SDK read PDF files? Do I need to pay for this feature?
needAutoGenerateSidebar: false
---

# Can Barcode Reader SDK read PDF files? Do I need to pay for this feature?

Yes — **Dynamsoft Barcode Reader supports reading barcodes from PDF files** in most editions (see the official [Features](https://www.dynamsoft.com/barcode-reader/features/#Decode-Barcodes) page).  
The **Android** and **iOS** editions read PDF files with `FileFetcher` ([Android](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/android/api-reference/utility/file-fetcher.html?product=dbr&lang=android), [iOS `DSFileFetcher`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/ios/api-reference/utility/file-fetcher.html?product=dbr&lang=objc,swift)). From version 11.6.1000, they can also use [`captureMultiPages()`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/android/api-reference/capture-vision-router/single-file-processing.html?product=dbr&lang=android#capturemultipagesfilepathtemplatename) on Android or [`captureMultiPagesFromFile`](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/ios/api-reference/capture-vision-router/single-file-processing.html?product=dbr&lang=objc,swift#capturemultipagesfromfile) on iOS.  
The **JavaScript edition** supports PDF files from version 11.6.2000, using the [`captureMultiPages()`](https://www.dynamsoft.com/capture-vision/docs/web/programming/javascript/api-reference/capture-vision-router/single-image-processing.html?product=dbr&lang=javascript#capturemultipages) method.

### Do I need an extra license to read PDF files?
No. **Reading from PDF files does not require any additional license**. It is fully included in the standard SDK license.

### How to scan specific pages of a pdf file?
When processing PDF files, you can use the **[`set_pages()`](https://www.dynamsoft.com/capture-vision/docs/server/programming/python/api-reference/utility/directory-fetcher.html?product=dbr&lang=python#set_pages)** method to specify which pages should be scanned.  
This helps improve performance by avoiding unnecessary page processing.

- DirectoryFetcher

```python
# Example DirectoryFetcher: process only page 1 and page 3
# (page index follows the SDK's page numbering rules)
fetcher = DirectoryFetcher()
fetcher.set_directory("PATH_TO_YOUR_FOLDER")
fetcher.set_pages([1, 3])

cvr.set_input(fetcher)
```

- FileFetcher

```python
# Example FileFetcher: process only page 1 and page 3
# (page index follows the SDK's page numbering rules)
fetcher = FileFetcher()
fetcher.set_file("PATH_TO_YOUR_PDF")
fetcher.set_pages([1, 3])

cvr.set_input(fetcher)
```

### Additional Note: Multithreading Limitation
Please be aware that **PDF decoding does not support multithreading**.  
Even if your application uses multiple threads, PDF files will still be processed **single-threaded** due to the way PDF pages are handled internally.

If you need higher performance, it is recommended to **convert PDF pages into images** and then decode them in parallel.
