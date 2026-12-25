---
layout: default-layout
title: How can I sort the barcodes of my image in reading order? - Dynamsoft Barcode Reader Server FAQs
keywords: Dynamsoft Barcode Reader, FAQ, DBR Introduction, General, sorting, reading order
description: How can I sort the barcodes of my image in reading order?
needAutoGenerateSidebar: false
---

# How can I sort the barcodes of my image in reading order?

When decoding a large image that contains a large number of barcodes (like a large batch of test vials in a medical lab), you will probably find that the order in which you get the results is not in a natural reading order.

This is mainly due to the localization algorithms that the SDK utilizes in order to achieve a 100% read rate on the entire image and pick up all the barcodes. However, getting the barcodes back in reading order can be greatly helpful to your users and can be used to offer a nice visual representation of the recognized barcodes and help easily identify which barcode(s) did not get read.

To sort the results from top to bottom and from left to right, set the `TextResultOrderModes` parameter to `TROM_POSITION` in your template. See [How to Filter and Sort Barcode Results](https://www.dynamsoft.com/barcode-reader/docs/core/programming/features/filter-and-sort.html#sort-results-with-textresultordermodes) for a template that uses this mode.
