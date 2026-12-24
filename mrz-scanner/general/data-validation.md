---
layout: default-layout
title: Data Validation of Decoded Results - MRZ Scanner JS FAQs
keywords: Dynamsoft MRZ Scanner, FAQ, MRZ, validation, check digit, client-side, decoded results
description: Does the MRZ Scanner perform any data validation on the decoded results? - MRZ Scanner JS FAQs.
needAutoGenerateSidebar: true
---

# Does the MRZ Scanner perform any data validation on the decoded results?

Yes. The Dynamsoft MRZ Scanner performs image capture, enhancement, and MRZ parsing entirely on the client device, and it validates the parsed fields, for example against their check digits. The keys of the fields that fail validation are listed in [`result.data.invalidFields`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzdata). The result still contains the data, so your application decides how to handle these fields.

If your workflow requires additional validation, such as business rules or document integrity checks, your application must implement these checks after obtaining the parsed MRZ data.

---

> 💡 **Note**:  
> Check `invalidFields` before you rely on a value.
