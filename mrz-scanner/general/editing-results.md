---
layout: default-layout
title: Editing Parsed MRZ Results - MRZ Scanner JS FAQs
keywords: Dynamsoft MRZ Scanner, FAQ, edit MRZ result, allowResultEditing, MRZResultViewConfig, result correction
description: Can users edit the parsed MRZ results? - MRZ Scanner JS FAQs.
needAutoGenerateSidebar: true
---

# Can users edit the parsed MRZ results?

Yes, but in your own UI. Since v4.0.0, the MRZ Scanner does not include a result view, so the `resultViewConfig` option and its `allowResultEditing` property [no longer exist](https://www.dynamsoft.com/mrz-scanner/docs/web/guides/mrz-scanner-upgrade-guide.html#the-built-in-result-view-is-gone). [`launch()`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#launch) resolves with an [`MRZResult`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzresult). Your application shows the parsed fields and lets users correct them.

For example, to fill editable inputs with the result:

```js
const mrzScanner = new Dynamsoft.MRZScanner({
    license: "YOUR_LICENSE_KEY"
});

(async () => {
    const result = await mrzScanner.launch();
    if (result.data) {
        // #first-name and #document-number are inputs on your page
        document.querySelector("#first-name").value = result.data.firstName;
        document.querySelector("#document-number").value = result.data.documentNumber;
    }
})();
```

---

> 💡 **Note**:
> To let users compare the fields with the document, show the image from `result.getDocumentImage(Dynamsoft.EnumDocumentSide.MRZ)` next to the inputs.
