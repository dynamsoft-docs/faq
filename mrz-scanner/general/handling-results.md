---
layout: default-layout
title: Handling Scanned Results - MRZ Scanner JS FAQs
keywords: Dynamsoft MRZ Scanner, FAQ, handle result, launch, MRZResult, promise
description: How do I handle the scanned results in my application? - MRZ Scanner JS FAQs.
needAutoGenerateSidebar: true
---

# How do I handle the scanned results in my application?

To handle scanned results, await [`launch()`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#launch). It returns a promise that resolves with an [`MRZResult`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzresult) object, which includes the scan status, the parsed data, and the captured images. Your application can then process the fields as needed, such as logging or submitting data.

For example, to log the first name and status:

```js
const mrzScanner = new Dynamsoft.MRZScanner({
    license: "YOUR_LICENSE_KEY"
});

(async () => {
    const result = await mrzScanner.launch();
    // result: MRZResult
    console.log("Status:", result.status);
    if (result.data) {
        console.log("First name:", result.data.firstName);
    }
})();
```

---

| **Method** | **Returns**          | **Description**                                              |
| ---------- | -------------------- | ------------------------------------------------------------ |
| `launch()` | `Promise<MRZResult>` | Opens the scanner; resolves with MRZResult when it closes    |

---

> 💡 **Note**:
> The `MRZResult` object provides the decoded fields, the scan status, and the captured images. You can implement custom workflows or validation based on these values.
