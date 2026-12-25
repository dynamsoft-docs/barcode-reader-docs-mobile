---
layout: default-layout
title: Read from camera - Dynamsoft Barcode Reader iOS
description: Learn how to read barcodes from the camera using the Dynamsoft Barcode Reader iOS SDK.
keywords: user guide, read from camera, iOS, objective-c, swift
noTitleIndex: true
needGenerateH3Content: true
needAutoGenerateSidebar: true
---

# Read from Camera

> [!Important]
> This page is for **Foundational APIs** only. Refer to [Quick Start](../../user-guide.md) for how to scan from camera with `BarcodeScanner` component.

Follow these three steps to read barcodes from the camera:

1. Set input
2. Register result receiver
3. Start capturing

## Set input

### CameraEnhancer - Dynamsoft Standard Camera Input 

1. Create a `CameraEnhancer` object and bind it to `CameraView`.

   <div class="sample-code-prefix"></div>
   >- Objective-C
   >- Swift
   >
   >1. 
   ```objc
   @interface ViewController ()
   @property (nonatomic, strong) DSCameraEnhancer *dce;
   @property (nonatomic, strong) DSCameraView *cameraView;
   @end
   // Add the following code to a method of the view controller.
   self.dce = [[DSCameraEnhancer alloc] init];
   self.cameraView = [[DSCameraView alloc] initWithFrame:self.view.bounds];
   [self.view insertSubview:self.cameraView atIndex:0];
   self.dce.cameraView = self.cameraView;
   ```
   2. 
   ```swift
   let cameraEnhancer = CameraEnhancer()
   let cameraView = CameraView(frame: self.view.bounds)
   view.insertSubview(cameraView, at: 0)
   cameraEnhancer.cameraView = cameraView
   ```

2. Use `CaptureVisionRouter.setInput` to set the `CameraEnhancer` object as the input source.

   <div class="sample-code-prefix"></div>
   >- Objective-C
   >- Swift
   >
   >1. 
   ```objc
   @interface ViewController ()
   @property (nonatomic, strong) DSCaptureVisionRouter *cvr;
   @end
   // Add the following code to a method of the view controller.
   self.cvr = [[DSCaptureVisionRouter alloc] init];
   NSError *error = nil;
   [self.cvr setInput:self.dce error:&error];
   ```
   2. 
   ```swift
   let cvr = CaptureVisionRouter()
   try? cvr.setInput(cameraEnhancer)
   ```

### Other Camera Input

> Note:
> If you are using the AVFoundation framework, refer to the [`DecodeWithAVCaptureSession`](https://github.com/Dynamsoft/barcode-reader-mobile-samples/tree/main/ios/FoundationalAPISamples/DecodeWithAVCaptureSession) sample for camera input integration.

To use another camera source, complete the following steps so the library can process the input:

1. Create a class that extends `ImageSourceAdapter`.
2. Receive the camera input in this class.
3. Convert the raw camera input to an `ImageData` object.
4. Use `addImageToBuffer` to add the `ImageData` object to the buffer.
5. Use `CaptureVisionRouter.setInput` to set an object of your class as the input source.

## Result Receiver

Use `CapturedResultReceiver` to receive capture results. The callback is triggered each time an image is processed, regardless of whether a barcode is decoded.

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
@interface ViewController () <DSCapturedResultReceiver>
@end
@implementation ViewController
- (void)setUpDCV {
   [self.cvr addResultReceiver:self];
}
- (void)onDecodedBarcodesReceived:(DSDecodedBarcodesResult *)result {
}
@end
```
2. 
```swift
class ViewController: UIViewController, CapturedResultReceiver {
   func setUpDCV() {
          cvr.addResultReceiver(self)
   }
   func onDecodedBarcodesReceived(_ result: DecodedBarcodesResult) {
   }
}
```

## Start Capturing

Use `startCapturing` and `stopCapturing` to control when barcode decoding starts and stops. Call `open` to open the camera.

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
[self.dce open];
[self.cvr startCapturing:DSPresetTemplateReadBarcodes completionHandler:nil];
```
2. 
```swift
cameraEnhancer.open()
cvr.startCapturing(PresetTemplate.readBarcodes.rawValue) { isSuccess, error in
   if (!isSuccess) {
          if let error = error {
             print(error.localizedDescription)
          }
   }
}
```
