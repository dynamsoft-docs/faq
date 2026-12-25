---
layout: default-layout
title: How to check the camera permissions programmatically in Dynamsoft Barcode Reader JavaScript SDK? - Dynamsoft Barcode Reader Web FAQs
keywords: JavaScript, JS, camera, permission
description: How to check the camera permissions programmatically in Dynamsoft Barcode Reader JavaScript SDK?
needAutoGenerateSidebar: false
---

# How to check the camera permissions programmatically in Dynamsoft Barcode Reader JavaScript SDK?

## Version 10 and above
In version 10, use the `dynamsoft camera enhancer` to utilize the [testCameraAccess](https://www.dynamsoft.com/camera-enhancer/docs/web/programming/javascript/api-reference/camera-control.html#testcameraaccess) method to check the camera status programmatically.


## Version 9.6.42 and earlier
You can check the status using a try-catch block as shown below:

```javascript
try {
  await scanner.open(); // or 'await scanner.show()'
} catch(e) {
  if(e.name === "NotAllowedError") {
    // it means the user denied permission  
    // add your code here to guide users to grant permission
  }
}
```

In case permission is denied, you can prompt the user (using an alert or something similar) to manually grant permission for your website to access the camera via the site settings.
