---
layout: default-layout
title: Add Functional Buttons - Dynamsoft Barcode Reader iOS
description: Learn how to display the torch button and the camera toggle button in Dynamsoft Barcode Reader iOS.
keywords: BarcodeScanner, scanner, iOS, scan region, torch button, close button, scan laser
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Configure the UI Elements

| Available Buttons |
| ----------------- |
| Torch button |
| Camera toggle button |
| Close button (BarcodeScanner API only) |

`CameraView` provides a torch button and a camera toggle button. For how to configure the buttons of the `BarcodeScanner` component, see [Customize Scanner UI](../scanner-customize-ui.md#buttons).

<div align="center">
    <p><img src="../../../assets/buttons.png" width="70%" alt="Camera view with a close button, a torch button, and a camera toggle button"></p>
    <p>Buttons</p>
</div>

- Torch button: A clickable button that turns the torch on or off.
- Camera toggle button: A clickable button that switches the front/back-facing camera.
- Close button: Stops barcode scanning and returns to the previous view.


<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
DSCameraView *cameraView = self.cameraView;
[cameraView setTorchButtonVisible:YES];
cameraView.cameraToggleButtonVisible = YES;
```
2. 
```swift
let cameraView = self.cameraView
cameraView?.torchButtonVisible = true
cameraView?.cameraToggleButtonVisible = true
```

**Related APIs**

- [`CameraView`]({{ site.dce_ios }}auxiliary-api/dcecameraview.html)
  - [torchButtonVisible]({{ site.dce_ios }}auxiliary-api/dcecameraview.html#torchbuttonvisible)
  - [cameraToggleButtonVisible]({{ site.dce_ios }}auxiliary-api/dcecameraview.html#cameratogglebuttonvisible)
