---
layout: default-layout
title: How to resolve error failed to read or write license buffer? - Dynamsoft Barcode Reader Server FAQs
keywords: Dynamsoft Barcode Reader, FAQ, offline, license type
description: How to resolve error failed to read or write license buffer?
needAutoGenerateSidebar: false
---

# How to resolve error failed to read or write license buffer?

When initializing the license for cloud hosted services, it is common to come across the following error message:

`Error Code - EC_LICENSE_BUFFER_FAILED. Value - -20002. Description - Failed to read or write license buffer.`

Older versions report this error as `DM_LICENSE_BUFFER_FAILED`.

This error occurs when the Dynamsoft SDK attempts to write the license file to the local usr/home directory or Home directory, but is unable to do so due to lack of permission to read or write the license file in that directory.

To resolve this issue, please set the license file cache path to a directory that your program has read and write permissions for.


Code snippet in C++
```C++
// Call this before InitLicense.
CLicenseManager::SetLicenseCachePath("/path/to/writable/directory");
```