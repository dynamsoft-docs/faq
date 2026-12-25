---
layout: default-layout
title: How to Check the Dynamsoft Barcode Reader SDK Version
keywords: Dynamsoft Barcode Reader, FAQ, tech basic, check version, current version
description: Identify the current version of the Dynamsoft Barcode Reader SDK with the version API of each edition, or with npm or the CDN link in web apps.
needAutoGenerateSidebar: false
---

# How to check the version of the SDK I am currently using?

There are multiple ways to check the version currently being used -

- The first way is to use the version API. The code samples below show it for each edition. For web apps, see the [JavaScript version API](https://www.dynamsoft.com/barcode-reader/docs/web/programming/javascript/api-reference/barcode-reader-module-class.html#getversion). Using it in the browser console should print out the version of the library being used by the web app.
- If you are using the library via npm or yarn, then you can check the installed version of the package via `npm list`. Note that the npm package has been renamed across major versions:
    - Version 11 and above: `npm list dynamsoft-barcode-reader-bundle`
    - Version 10: `npm list dynamsoft-barcode-reader-bundle` or, if you installed the separate packages, `npm list dynamsoft-barcode-reader`
    - Version 9: `npm list dynamsoft-javascript-barcode`

- If you are including the library via the CDN link, then the version number should be mentioned in that reference link.

If you use a Dynamsoft Capture Vision package, its version number differs from the version number of Dynamsoft Barcode Reader. See [how the two version numbers relate](barcode-reader-and-capture-vision-versions.html).

<div class="sample-code-prefix template2"></div>
   >- Javascript
   >- Objective-C
   >- Swift
   >- Android
   >- Python
   >- C++
   >- C#
   >
>
```javascript
const version = Dynamsoft.DBR.BarcodeReaderModule.getVersion();
console.log(version);
```
>
```objc
NSString *version = [DSBarcodeReaderModule getVersion];
NSLog(@"Dynamsoft Barcode Reader Version: %@", version);
```
>
```swift
let version = BarcodeReaderModule.getVersion()
print("Dynamsoft Barcode Reader Version: \(version)")
```
>
```java
BarcodeReaderModule reader = new BarcodeReaderModule();
String versionInfo = reader.getVersion();
```
>
```python
reader = BarcodeReaderModule()
print(reader.get_version())
```
>
```c++
const char* version = CBarcodeReaderModule::GetVersion();
```
>
```csharp
string version = BarcodeReaderModule.GetVersion();
```
