---
layout: default-layout
title: Initialize Customized Templates - Dynamsoft Barcode Reader iOS User Guide
description: Learn how to initialize customized templates in the Dynamsoft Barcode Reader iOS SDK.
keywords: customized templates, iOS, objective-c, swift
noTitleIndex: true
needGenerateH3Content: true
needAutoGenerateSidebar: true
---

# How to Initialize Customized Templates

Using a template file is one of the quickest ways to improve BarcodeScanner performance. A template file is a JSON file (or JSON string) that contains a set of algorithm parameter settings. [Contact us](https://www.dynamsoft.com/company/customer-service/#contact) to get a customized template for your scanner.

## Preparation

If your project does not have a **DynamsoftResources.bundle**, create a folder with this name, and add it to your app target so that Xcode copies it as a bundle resource. Add a **Templates** folder to the **DynamsoftResources.bundle** of your project. Put your JSON file in the **Templates** folder. Here, we use **ReadQRCodes.json** as an example.

<div align="left">
   <p><img src="../../../assets/init-settings-from-file-ios.png" alt="ReadQRCodes.json in the Templates folder of DynamsoftResources.bundle in Xcode" width="50%" /></p>
    <p>init settings</p>
</div>

## Initialize with Foundational APIs

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
NSError *error = nil;
[self.cvr initSettingsFromFile:@"ReadQRCodes.json" error:&error];
```
2. 
```swift
do {
   try cvr.initSettingsFromFile("ReadQRCodes.json")
} catch {
   print("initSettingsFromFile error:\(error.localizedDescription)")
}
```

> [!Note]
> The template file replaces the preset templates. When you trigger the `startCapturing` or `capture` methods, specify a template name that your file defines, or an empty string to use the first template of the file.

## Initialize with BarcodeScanner APIs

Specify the template file with the `templateFile` property.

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
- [`initSettingsFromFile`]({{ site.dcvb_ios_api }}capture-vision-router/settings.html#initsettingsfromfile)
