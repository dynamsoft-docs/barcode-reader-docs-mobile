---
layout: default-layout
title: Migrate from v9 to v11 - Dynamsoft Barcode Reader for iOS
description: Follow this page to learn to upgrade Barcode Reader SDK iOS edition from v9 to v11.
keywords: updates guide, iOS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
redirect_from:
  - /programming/objectivec-swift/migrate-from-v9/
  - /programming/objectivec-swift/migrate-from-v9.html
---

# Migrate from v9 to v11

> [!IMPORTANT]
> **We strongly recommend upgrading to v11.x.** All future algorithm improvements, performance optimizations, and new features will be developed exclusively for v11 and later versions.
> **Critical: Version 9.x and earlier are on a legacy architecture.** All new algorithm development, performance improvements, and features are built exclusively on the DynamsoftCaptureVision (DCV) architecture introduced in v10+. 
> 
> **Staying on v9.x or earlier means:**
> - ❌ No access to new barcode recognition algorithms
> - ❌ No future performance optimizations
> - ❌ Missing out on new symbology support
> - ❌ Limited to critical security patches only
>
> **Upgrading to v11 provides:**
> - ✅ Access to all future algorithm enhancements
> - ✅ Continuous performance improvements
> - ✅ New features and capabilities as they're released
> - ✅ Full technical support and active maintenance

Dynamsoft Barcode Reader SDK has been refactored to integrate with DynamsoftCaptureVision (DCV) architecture since version 10. To upgrade from version 9.x or earlier to 11.x, we recommend you to follow the [User Guide](../user-guide.md) and re-write your codes. This section highlights only the key changes and necessary actions for upgrading the SDK.

**⚠️ Version 9.x is in maintenance mode only** - no new features or algorithm updates will be backported.

## Update the Libraries

Use Swift Package Manager (SPM) to upgrade to the `DynamsoftBarcodeReaderBundle` library. You can also update local XCFrameworks manually.

<div class="blockquote-note"></div>
> **Note:** CocoaPods is officially in maintenance mode. The [Trunk repository](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) became permanently read-only on December 2, 2026, and no longer accepts new Podspec submissions. Existing projects can still build with published pods, but cannot receive new SDK versions through Trunk.

### Add the SDK via Swift Package Manager (Recommended)

Before switching to SPM, remove the old Dynamsoft SDK from your app target. If you installed it through a `Podfile`, remove the Dynamsoft entries and run `pod install` to update the workspace. Keep any unrelated pods.

Follow the [SPM installation steps](../user-guide.md#add-the-sdk-via-swift-package-manager-recommended).

### Add Local XCFrameworks

1. Download the SDK package from the <a href="https://www.dynamsoft.com/barcode-reader/downloads/?utm_source=docs#mobile" target="_blank">Dynamsoft Website</a>. After unzipping, you will find a collection of **xcframework** files under the **Dynamsoft\Frameworks** directory.

   - 📄 **DynamsoftBarcodeReaderBundle.xcframework**
   - 📄 **DynamsoftCaptureVisionBundle.xcframework**

2. Drag and drop the above **.xcframework** files into your Xcode project. Make sure to check `Copy items if needed` and `Create groups` to copy the framework into your project's folder.

3. Click on the project settings then go to **General –> Frameworks, Libraries, and Embedded Content**. Set the **Embed** field to **Embed & Sign** for all above **xcframeworks**.

### Update the Template File

If you are using a template file, please use the [online template converter](https://www.dynamsoft.com/tools/template-upgrade/) to convert it to the latest version. 

### API Change Reference List

License activation:

| Old APIs | New APIs |
| :------- | :------- |
| `BarcodeReader.initLicense` | `DSLicenseManager.initLicense` |

Process Single Image:

| Old APIs | New APIs |
| :------- | :------- |
| `BarcodeReader.decodeFile` | `DSCaptureVisionRouter.captureFromFile` |
| `BarcodeReader.decodeFileInMemory` | `DSCaptureVisionRouter.captureFromFileBytes` |
| `BarcodeReader.decodeBuffer` | `DSCaptureVisionRouter.captureFromBuffer` |
| `BarcodeReader.decodeBufferedImage` | `DSCaptureVisionRouter.captureFromImage` |
| `class TextResult` | `class BarcodeResultItem` |
| `BarcodeReader.decodeBase64String` | **Currently not available**. |

Process the video streaming:

| Old APIs | New APIs |
| :----------- | :------- |
| `BarcodeReader.setImageSource` | `DSCaptureVisionRouter.setInput` |
| `BarcodeReader.startScanning` | `DSCaptureVisionRouter.startCapturing` |
| `BarcodeReader.stopScanning` | `DSCaptureVisionRouter.stopCapturing` |
| `BarcodeReader.setTextResultListener` | `DSCaptureVisionRouter.addResultReceiver` |
| `BarcodeReader.setIntermediateResultListener` | `DSCaptureVisionRouter.getIntermediateResultManager.addResultReceiver` |
| `BarcodeReader.set/getMinImageReadingInterval` | `DSSimplifiedCaptureVisionSettings.minImageCaptureInterval` |
| `BarcodeReader.enableResultVerification` | `DSMultiFrameResultCrossFilter.enableResultCrossVerification` |
| `BarcodeReader.enableDuplicateFilter` | `DSMultiFrameResultCrossFilter.enableResultDeduplication` |
| `Protocol ImageSource` | `Class DSImageSourceAdapter` |
| `Protocol TextResultListener` | `Protocol DSCapturedResultReceiver` |
| `Protocol IntermediateResultListener` | `Protocol DSIntermediateResultReceiver` |
| `class TextResult` | `class DSBarcodeResultItem` |

Template and Settings Management:

| Old APIs | New APIs |
| :------- | :------- |
| `BarcodeReader.initRuntimeSettingsWithFile` | `DSCaptureVisionRouter.initSettingsFromFile` |
| `BarcodeReader.initRuntimeSettingsWithString` | `DSCaptureVisionRouter.initSettings` |
| `BarcodeReader.outputSettingsToFile` | `DSCaptureVisionRouter.outputSettingsToFile` |
| `BarcodeReader.outputSettingsToString` | `DSCaptureVisionRouter.outputSettings` |
| `BarcodeReader.resetRuntimeSettings` | `DSCaptureVisionRouter.resetSettings` |
| `BarcodeReader.appendTplFileToRuntimeSettings` | **Not available**. |
| `BarcodeReader.appendTplStringToRuntimeSettings` | **Not available**. |
| `BarcodeReader.getRuntimeSettings` | `DSCaptureVisionRouter.getSimplifiedSettings` |
| `BarcodeReader.updateRuntimeSettings` | `DSCaptureVisionRouter.updateSettings` |
| `PublicRuntimeSettings.region` | `DSSimplifiedCaptureVisionSettings.roi` & `DSSimplifiedCaptureVisionSettings.roiMeasuredInPercentage` |
| `PublicRuntimeSettings.timeout` | `DSSimplifiedCaptureVisionSettings.timeout` |
| `PublicRuntimeSettings.minBarcodeTextLength` | `DSSimplifiedBarcodeReaderSettings.minBarcodeTextLength` |
| `PublicRuntimeSettings.minResultConfidence` | `DSSimplifiedBarcodeReaderSettings.minResultConfidence` |
| `PublicRuntimeSettings.localizationModes` | `DSSimplifiedBarcodeReaderSettings.localizationModes` |
| `PublicRuntimeSettings.expectedBarcodesCount` | `DSSimplifiedBarcodeReaderSettings.expectedBarcodesCount` |
| `PublicRuntimeSettings.barcodeFormatIds` | `DSSimplifiedBarcodeReaderSettings.barcodeFormatIds` |
| `PublicRuntimeSettings.barcodeFormatIds_2` | `DSSimplifiedBarcodeReaderSettings.barcodeFormatIds` |
| `PublicRuntimeSettings.deblurModes` | `DSSimplifiedBarcodeReaderSettings.deblurModes` |
| `PublicRuntimeSettings.deblurLevel` | **Not available**, use `DSSimplifiedBarcodeReaderSettings.deblurModes`. |
| `PublicRuntimeSettings.maxAlgorithmThreadCount` | `DSSimplifiedBarcodeReaderSettings.maxThreadsInOneTask` |
| `FurtherModes.grayscaleTransformationModes` | `DSSimplifiedBarcodeReaderSettings.grayscaleTransformationModes` |
| `FurtherModes.imagePreprocessingModes` | `DSSimplifiedBarcodeReaderSettings.grayscaleEnhancementModes` |
| `PublicRuntimeSettings.scaleDownThreshold` | `DSSimplifiedBarcodeReaderSettings.scaleDownThreshold` |

Please use the [online template converter](https://www.dynamsoft.com/tools/template-upgrade/) to upgrade your template if you are using `initRuntimeSettingsWithFile` or `initRuntimeSettingsWithString`. 

**Useful links**

- [`DSCaptureVisionRouter`]({{ site.dcvb_ios_api }}capture-vision-router/capture-vision-router.html)
- [`DSSimplifiedCaptureVisionSettings`]({{ site.dcvb_ios_api }}capture-vision-router/auxiliary-classes/simplified-capture-vision-settings.html)
- [`DSSimplifiedBarcodeReaderSettings`]({{ site.dbr_ios_api }}simplified-barcode-reader-settings.html)
