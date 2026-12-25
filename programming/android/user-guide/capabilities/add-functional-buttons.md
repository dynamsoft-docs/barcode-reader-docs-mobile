---
layout: default-layout
title: Add Functional Buttons - Dynamsoft Barcode Reader Android
description: Learn how to add the torch button and the camera toggle button to the CameraView on Android.
keywords: CameraView, Android, torch button, camera toggle button, close button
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
- Close button: Stops barcode scanning and returns to the previous activity.

<div class="sample-code-prefix"></div>
>- Java
>- Kotlin
>
>1. 
```java
CameraView cameraView = findViewById(R.id.camera_view);
cameraView.setTorchButtonVisible(true);
cameraView.setCameraToggleButtonVisible(true);
```
2. 
```kotlin
val cameraView = findViewById<CameraView>(R.id.camera_view)
cameraView.torchButtonVisible = true
cameraView.cameraToggleButtonVisible = true
```

**Related APIs**

- [`CameraView`]({{ site.dce_android }}auxiliary-api/dcecameraview.html)
  - [setTorchButtonVisible]({{ site.dce_android }}auxiliary-api/dcecameraview.html#settorchbuttonvisible)
  - [setCameraToggleButtonVisible]({{ site.dce_android }}auxiliary-api/dcecameraview.html#setcameratogglebuttonvisible)
