---
layout: default-layout
title: Customize the UI of BarcodeScanner - Dynamsoft Barcode Reader for iOS
description: Customize the UI of BarcodeScanner on iOS platform.
keywords: BarcodeScanner, scanner, iOS, scan region, torch button, close button, scan laser
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Configure the UI Elements

| Available UI Element|
| ------------------- |
| Scan region |
| Scan Laser |
| Torch button |
| Camera toggle button |
| Close button |

BarcodeScanner provides a set of UI elements that can be easily customized.

<div align="center">
    <p><img src="../../assets/barcode-scanner-ui.png" width="70%" alt="BarcodeScanner with a close button, a scan region, a scan laser, and a torch button"></p>
    <p>Barcode Scanner UI Components</p>
</div>

- Close button: Stop barcode scanning and go back to the previous view.
- Scan Region: Set a region of interest so that the algorithm focuses on this region only. It can sharply improve the processing speed. For some special barcode types like DotCode the scan region improves the read-rate as well.
- Scan Laser: A line that moves up and down. Its moving area is limited to the scan region.
- Torch button: A clickable button that can turn on/off the torch.

## Scan Region & Scan Laser

### Configure with BarcodeScanner APIs

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
DSBarcodeScannerConfig *config = [[DSBarcodeScannerConfig alloc] init];
config.isCloseButtonVisible = false;
DSRect *region = [[DSRect alloc] init];
region.left = 0.15;
region.top = 0.3;
region.right = 0.85;
region.bottom = 0.7;
region.measuredInPercentage = YES;
config.scanRegion = region;
config.isTorchButtonVisible = false;
config.isScanLaserVisible = false;
config.isCameraToggleButtonVisible = true;
```
2. 
```swift
let config = BarcodeScannerConfig()
config.isCloseButtonVisible = false
let region = Rect()
region.left = 0.15
region.top = 0.3
region.right = 0.85
region.bottom = 0.7
region.measuredInPercentage = true
config.scanRegion = region
config.isTorchButtonVisible = false
config.isScanLaserVisible = false
config.isCameraToggleButtonVisible = true
```

**Related APIs**

- [`BarcodeScannerConfig`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html)
- [`scanRegion`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html#scanregion)
- [`isScanLaserVisible`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html#isscanlaservisible)

## Buttons

### Add Buttons with BarcodeScanner APIs

Button visibility is also configured through `BarcodeScannerConfig`.

**Related APIs**

- [`isTorchButtonVisible`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html#istorchbuttonvisible)
- [`isCloseButtonVisible`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html#isclosebuttonvisible)
- [`isCameraToggleButtonVisible`]({{ site.dbr_ios_api }}barcode-scanner/barcode-scanner-config.html#iscameratogglebuttonvisible)
