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

Dynamsoft Barcode Reader SDK has been refactored to integrate with DynamsoftCaptureVision (DCV) architecture since version 10. To upgrade from version 9.x or earlier to 11.x, we recommend that you follow the [User Guide](../user-guide.md) and rewrite your code. This section highlights only the key changes and necessary actions for upgrading the SDK.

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

## Update the Template File

If you are using a template file, please use the [online template converter](https://www.dynamsoft.com/tools/template-upgrade/) to convert it to the latest version. 

## API Change Reference List

License activation:

| Old APIs | New APIs |
| :------- | :------- |
| `DynamsoftBarcodeReader.initLicense` | `DSLicenseManager.initLicense` |

Process Single Image:

| Old APIs | New APIs |
| :------- | :------- |
| `DynamsoftBarcodeReader.decodeFileWithName` | `DSCaptureVisionRouter.captureFromFile` |
| `DynamsoftBarcodeReader.decodeFileInMemory` | `DSCaptureVisionRouter.captureFromFileBytes` |
| `DynamsoftBarcodeReader.decodeBuffer` | `DSCaptureVisionRouter.captureFromBuffer` |
| `DynamsoftBarcodeReader.decodeImage` | `DSCaptureVisionRouter.captureFromImage` |
| `class iTextResult` | `class DSBarcodeResultItem` |
| `DynamsoftBarcodeReader.decodeBase64` | **Currently not available**. |

Process the video streaming:

| Old APIs | New APIs |
| :----------- | :------- |
| `DynamsoftBarcodeReader.setImageSource` | `DSCaptureVisionRouter.setInput` |
| `DynamsoftBarcodeReader.startScanning` | `DSCaptureVisionRouter.startCapturing` |
| `DynamsoftBarcodeReader.stopScanning` | `DSCaptureVisionRouter.stopCapturing` |
| `DynamsoftBarcodeReader.setDBRTextResultListener` | `DSCaptureVisionRouter.addResultReceiver` |
| `DynamsoftBarcodeReader.setDBRIntermediateResultListener` | `DSCaptureVisionRouter.getIntermediateResultManager.addResultReceiver` |
| `DynamsoftBarcodeReader.minImageReadingInterval` | `DSSimplifiedCaptureVisionSettings.minImageCaptureInterval` |
| `DynamsoftBarcodeReader.enableResultVerification` | `DSMultiFrameResultCrossFilter.enableResultCrossVerification` |
| `DynamsoftBarcodeReader.enableDuplicateFilter` | `DSMultiFrameResultCrossFilter.enableResultDeduplication` |
| `Protocol ImageSource` | `Class DSImageSourceAdapter` |
| `Protocol DBRTextResultListener` | `Protocol DSCapturedResultReceiver` |
| `Protocol DBRIntermediateResultListener` | `Protocol DSIntermediateResultReceiver` |
| `class iTextResult` | `class DSBarcodeResultItem` |

Template and Settings Management:

| Old APIs | New APIs |
| :------- | :------- |
| `DynamsoftBarcodeReader.initRuntimeSettingsWithFile` | `DSCaptureVisionRouter.initSettingsFromFile` |
| `DynamsoftBarcodeReader.initRuntimeSettingsWithString` | `DSCaptureVisionRouter.initSettings` |
| `DynamsoftBarcodeReader.outputSettingsToFile` | `DSCaptureVisionRouter.outputSettingsToFile` |
| `DynamsoftBarcodeReader.outputSettingsToString` | `DSCaptureVisionRouter.outputSettings` |
| `DynamsoftBarcodeReader.resetRuntimeSettings` | `DSCaptureVisionRouter.resetSettings` |
| `DynamsoftBarcodeReader.appendTplFileToRuntimeSettings` | **Not available**. |
| `DynamsoftBarcodeReader.appendTplStringToRuntimeSettings` | **Not available**. |
| `DynamsoftBarcodeReader.getRuntimeSettings` | `DSCaptureVisionRouter.getSimplifiedSettings` |
| `DynamsoftBarcodeReader.updateRuntimeSettings` | `DSCaptureVisionRouter.updateSettings` |
| `iPublicRuntimeSettings.region` | `DSSimplifiedCaptureVisionSettings.roi` & `DSSimplifiedCaptureVisionSettings.roiMeasuredInPercentage` |
| `iPublicRuntimeSettings.timeout` | `DSSimplifiedCaptureVisionSettings.timeout` |
| `iPublicRuntimeSettings.minBarcodeTextLength` | `DSSimplifiedBarcodeReaderSettings.minBarcodeTextLength` |
| `iPublicRuntimeSettings.minResultConfidence` | `DSSimplifiedBarcodeReaderSettings.minResultConfidence` |
| `iPublicRuntimeSettings.localizationModes` | `DSSimplifiedBarcodeReaderSettings.localizationModes` |
| `iPublicRuntimeSettings.expectedBarcodesCount` | `DSSimplifiedBarcodeReaderSettings.expectedBarcodesCount` |
| `iPublicRuntimeSettings.barcodeFormatIds` | `DSSimplifiedBarcodeReaderSettings.barcodeFormatIds` |
| `iPublicRuntimeSettings.barcodeFormatIds_2` | `DSSimplifiedBarcodeReaderSettings.barcodeFormatIds` |
| `iPublicRuntimeSettings.deblurModes` | `DSSimplifiedBarcodeReaderSettings.deblurModes` |
| `iPublicRuntimeSettings.deblurLevel` | **Not available**, use `DSSimplifiedBarcodeReaderSettings.deblurModes`. |
| `iPublicRuntimeSettings.maxAlgorithmThreadCount` | `DSSimplifiedBarcodeReaderSettings.maxThreadsInOneTask` |
| `iFurtherModes.grayscaleTransformationModes` | `DSSimplifiedBarcodeReaderSettings.grayscaleTransformationModes` |
| `iFurtherModes.imagePreprocessingModes` | `DSSimplifiedBarcodeReaderSettings.grayscaleEnhancementModes` |
| `iPublicRuntimeSettings.scaleDownThreshold` | `DSSimplifiedBarcodeReaderSettings.scaleDownThreshold` |

Please use the [online template converter](https://www.dynamsoft.com/tools/template-upgrade/) to upgrade your template if you are using `initRuntimeSettingsWithFile` or `initRuntimeSettingsWithString`. 

**Useful links**

- [`DSCaptureVisionRouter`]({{ site.dcvb_ios_api }}capture-vision-router/capture-vision-router.html)
- [`DSSimplifiedCaptureVisionSettings`]({{ site.dcvb_ios_api }}capture-vision-router/auxiliary-classes/simplified-capture-vision-settings.html)
- [`DSSimplifiedBarcodeReaderSettings`]({{ site.dbr_ios_api }}simplified-barcode-reader-settings.html)
