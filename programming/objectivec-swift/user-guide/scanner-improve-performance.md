---
layout: default-layout
title: Improve the Performance of BarcodeScanner - Dynamsoft Barcode Reader for iOS
description: Improve the performance of BarcodeScanner on iOS platform.
keywords: BarcodeScanner, scanner, iOS, template file
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Improve the Performance of BarcodeScanner

Using a template file is the quickest way to improve the performance of BarcodeScanner. A template file is a JSON file (or JSON string) that includes a series of algorithm parameter settings. [Contact us](https://www.dynamsoft.com/company/customer-service/#contact) to get a customized template for your scanner.

1. If your project does not have a **DynamsoftResources.bundle**, create a folder with this name, and add it to your app target so that Xcode copies it as a bundle resource. Add a **Templates** folder to the **DynamsoftResources.bundle** of your project. Put your JSON file in the **Templates** folder. Here we use a **ReadQRCodes.json** file as an example.

    <div align="left">
    <p><img src="../../assets/init-settings-from-file-ios.png" alt="ReadQRCodes.json in the Templates folder of DynamsoftResources.bundle in Xcode" width="50%" /></p>
    </div>

2. Specify the template file via property `templateFile`

   <div class="sample-code-prefix"></div>
   >- Objective-C
   >- Swift
   >
   >1. 
   ```objc
   DSBarcodeScannerConfig *config = [[DSBarcodeScannerConfig alloc] init];
   config.templateFile = @"ReadQRCodes.json";
   ```
   2. 
   ```swift
   let config = BarcodeScannerConfig()
   config.templateFile = "ReadQRCodes.json"
   ```

**Related APIs**

- [`templateFile`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html#templatefile)
