---
layout: default-layout
title: Migrate from v10 to v11 - Dynamsoft Barcode Reader for iOS
description: Follow this page to learn to upgrade Barcode Reader SDK iOS edition from v10 to v11.
keywords: updates guide, iOS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
redirect_from:
  - /programming/objectivec-swift/migrate-from-v10/
  - /programming/objectivec-swift/migrate-from-v10.html
---

# Migrate from v10 to v11

> [!IMPORTANT]
> **We strongly recommend upgrading to v11.x.** All future algorithm improvements, performance optimizations, and new features will be developed exclusively for v11 and later versions. Version 10.x and earlier will only receive critical bug fixes and will not benefit from ongoing innovation.

## Why Upgrade to v11?

- **Latest Barcode Recognition Algorithms**: Access to cutting-edge decoding algorithms and accuracy improvements
- **Ongoing Performance Enhancements**: Faster processing speeds and better resource optimization
- **New Features & Capabilities**: Future functionality will only be available in v11+
- **Active Development**: Version 11 is the actively maintained branch receiving continuous updates
- **Long-term Support**: Ensure your application stays current with industry standards

**⚠️ Version 10.x is in maintenance mode only** - no new features or algorithm updates will be backported.

## Update the Libraries

Use Swift Package Manager (SPM) to upgrade to the `DynamsoftBarcodeReaderBundle` library. You can also update local XCFrameworks manually.

<div class="blockquote-note"></div>
> **Note:** CocoaPods is officially in maintenance mode. The [Trunk repository](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) became permanently read-only on December 2, 2026, and no longer accepts new Podspec submissions. Existing projects can still build with published pods, but cannot receive new SDK versions through Trunk.

### Add the SDK via Swift Package Manager (Recommended)

Before switching to SPM, remove the old Dynamsoft SDK from your app target. If you installed it through a `Podfile`, remove the Dynamsoft entries and run `pod install` to update the workspace. Keep any unrelated pods.

Follow the [SPM installation steps](../user-guide.md#add-the-sdk-via-swift-package-manager-recommended). If `barcode-reader-spm` is already listed under **Package Dependencies** in Xcode, update its version requirement instead of adding it again.

### Add Local XCFrameworks

1. Download the SDK package from the <a href="https://www.dynamsoft.com/barcode-reader/downloads/?utm_source=docs#mobile" target="_blank">Dynamsoft Website</a>. After unzipping, you will find a collection of **xcframework** files under the **Dynamsoft\Frameworks** directory.

   - 📄 **DynamsoftBarcodeReaderBundle.xcframework**
   - 📄 **DynamsoftCaptureVisionBundle.xcframework**

2. Drag and drop the above **.xcframework** files into your Xcode project. Make sure to check `Copy items if needed` and `Create groups` to copy the framework into your project's folder.

3. Click on the project settings then go to **General –> Frameworks, Libraries, and Embedded Content**. Set the **Embed** field to **Embed & Sign** for all above **xcframeworks**.

## Update Your Code

Version 11 requires iOS 13 or higher. Set the deployment target of your project accordingly.

Version 11 merges the separate frameworks of version 10 into `DynamsoftCaptureVisionBundle`. Replace the import statements for `DynamsoftCore`, `DynamsoftLicense`, `DynamsoftImageProcessing`, `DynamsoftUtility`, `DynamsoftCaptureVisionRouter`, `DynamsoftCameraEnhancer`, and `DynamsoftBarcodeReader` with the following one:

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
#import <DynamsoftCaptureVisionBundle/DynamsoftCaptureVisionBundle.h>
```
2. 
```swift
import DynamsoftCaptureVisionBundle
```

The import of `DynamsoftBarcodeReaderBundle` for the `BarcodeScanner` APIs does not change.

If your code uses one of the following APIs, replace it:

| Version 10.x | Version 11.x |
| :----------- | :----------- |
| `DSCaptureVisionRouter.outputSettings:error:` | `DSCaptureVisionRouter.outputSettings:includeDefaultValues:error:` |
| `DSCaptureVisionRouter.outputSettingsToFile:file:error:` | `DSCaptureVisionRouter.outputSettingsToFile:filePath:includeDefaultValues:error:` |
| `DSSimplifiedCaptureVisionSettings.capturedResultItemTypes` | **Not available**. Use `outputOriginalImage` to output the original image. |
| `DSImageManager.saveToFile` | `DSImageIO.saveToFile` |
| `DSImageManager.drawOnImage` | `DSImageDrawer.drawOnImage` |
| `DSIntermediateResultReceiver.onScaledDownColourImageUnitReceived:info:` | `DSIntermediateResultReceiver.onScaledColourImageUnitReceived:info:` |
| `DSIntermediateResultReceiver.onScaledUpBarcodeImageUnitReceived:info:` | `DSIntermediateResultReceiver.onScaledBarcodeImageUnitReceived:info:` |
| `DSCapturedResultReceiver.onDetectedQuadsReceived:` | `DSCapturedResultReceiver.onProcessedDocumentResultReceived:` |
| `DSCapturedResultReceiver.onNormalizedImagesReceived:` | `DSCapturedResultReceiver.onProcessedDocumentResultReceived:` |
| `DSLineSegment.initWithStartPoint:endPoint:` | `DSLineSegment.initWithStartPoint:endPoint:lineId:` |
| `DSVideoFrameTag.initWithImageId:quality:isCropped:cropRegion:originalWidth:originalHeight:` | `DSVideoFrameTag.initWithImageId:quality:isCropped:cropRegion:originalWidth:originalHeight:clarity:` |

## Update the Template File

If you are using a template file, please use the [online template converter](https://www.dynamsoft.com/tools/template-upgrade/) to convert it to the latest version. 
