---
layout: default-layout
title: How to update - Dynamsoft Barcode Reader for iOS
description: Follow the upgrade instructions to learn to upgrade Barcode Reader SDK iOS edition from 10 to 11.
keywords: updates guide, iOS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
pageStartVer: 10.0
---

# How to Upgrade

## From Version 10.x to 11.x

### Update the Libraries

Use Swift Package Manager (SPM) to upgrade the `DynamsoftBarcodeReaderBundle` library. You can also update local XCFrameworks manually.

<div class="blockquote-note"></div>
> **Note:** CocoaPods is officially in maintenance mode. The [Trunk repository](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) became permanently read-only on December 2, 2026, and no longer accepts new Podspec submissions. Existing projects can still build with published pods, but cannot receive new SDK versions through Trunk.

#### Add the SDK via Swift Package Manager (Recommended)

Before switching to SPM, remove the old Dynamsoft SDK from your app target. If you installed it through a `Podfile`, remove the Dynamsoft entries and run `pod install` to update the workspace. Keep any unrelated pods.

Follow the [SPM installation steps](user-guide.md#add-the-sdk-via-swift-package-manager-recommended). If `barcode-reader-spm` is already listed under **Package Dependencies** in Xcode, update its version requirement instead of adding it again.

#### Add Local XCFrameworks

1. Download the SDK package from the <a href="https://www.dynamsoft.com/barcode-reader/downloads/?utm_source=docs#mobile" target="_blank">Dynamsoft Website</a>. After unzipping, you will find a collection of **xcframework** files under the **Dynamsoft\Frameworks** directory.

   - 📄 **DynamsoftBarcodeReaderBundle.xcframework**
   - 📄 **DynamsoftCaptureVisionBundle.xcframework**

2. Drag and drop the above **.xcframework** files into your Xcode project. Make sure to check `Copy items if needed` and `Create groups` to copy the framework into your project's folder.

3. Click on the project settings then go to **General –> Frameworks, Libraries, and Embedded Content**. Set the **Embed** field to **Embed & Sign** for all above **xcframeworks**.

### Update Your Code

Version 11 uses different import statements and changes some APIs. See [Migrate from v10 to v11](migrate-from-10x/index.md#update-your-code).

### Update the Template File

You can use the template converter to upgrade your template. View the [online template converter](https://www.dynamsoft.com/tools/template-upgrade/).

## From version 9.x or earlier

Dynamsoft Barcode Reader SDK has been refactored to integrate with DynamsoftCaptureVision (DCV) architecture since version 10. To upgrade from version 9.x or earlier to 11.x, we recommend that you follow the [User Guide](user-guide.md) and rewrite your code. This section highlights only the key changes and necessary actions for upgrading the SDK.
