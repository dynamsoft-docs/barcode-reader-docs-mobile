---
layout: default-layout
title: BarcodeResultItem Class - Dynamsoft Barcode Reader Flutter Edition
description: "Learn what BarcodeResultItem does in Dynamsoft Barcode Reader Flutter API, including its purpose, key data, and how it supports capture workflows today."
keywords: GetFormat, GetText, GetLocation, GetConfidence, GetModuleSize, BarcodeResultItem, api reference, flutter, barcode reader
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: BarcodeResultItem
---

# BarcodeResultItem Class

The `BarcodeResultItem` class represents a single barcode result decoded by the barcode reader. It is part of the [`DecodedBarcodesResult`](decoded-barcodes-result.md), which is what the library outputs at the end of the barcode recognition process.

## Definition

*Assembly:* dynamsoft_capture_vision_flutter

```dart
class BarcodeResultItem extends CapturedResultItem
```

## Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| [`format`](#format) | *BigInt* | The format of the barcode. |
| [`formatString`](#formatstring) | *String* | The format of the barcode as a text string. |
| [`text`](#text) | *String* | The decoded text of the barcode. |
| [`bytes`](#bytes) | *Uint8List* | The raw bytes of the barcode. |
| [`location`](#location) | *Quadrilateral* | The location of the barcode in the image/frame. |
| [`confidence`](#confidence) | *int* | The confidence of the barcode result. |
| [`angle`](#angle) | *int* | The angle at which the barcode is detected if it's not aligned in the image/frame. |
| [`moduleSize`](#modulesize) | *int* | The size of the smallest module (dot or line) of the barcode. |
| [`isDPM`](#isdpm) | *bool* | Indicates whether the barcode is a Direct Part Marking (DPM). |
| [`isMirrored`](#ismirrored) | *bool* | Indicates whether the barcode image is mirrored. |
| [`isInverted`](#isinverted) | *bool* | Indicates whether the barcode image has light bars on a dark background. |
| [`pdf417Details`](#pdf417details) | *[PDF417Details](pdf417-details.md)?* | Represents extended info that is specific to PDF417 codes, if the decoded barcode is a PDF417 code. |
| [`oneDCodeDetails`](#onedcodedetails) | *[OneDCodeDetails](oned-details.md)?* | Represents extended info that is specific to 1D codes, if the decoded barcode is a 1D code. |
| [`dataMatrixDetails`](#datamatrixdetails) | *[DataMatrixDetails](datamatrix-details.md)?* | Represents extended info that is specific to DataMatrix codes, if the decoded barcode is a DataMatrix code. |
| [`aztecDetails`](#aztecdetails) | *[AztecDetails](aztec-details.md)?* | Represents extended info that is specific to Aztec codes, if the decoded barcode is an Aztec code. |
| [`qrCodeDetails`](#qrcodedetails) | *[QRCodeDetails](qr-code-details.md)?* | Represents extended info that is specific to QR Codes, if the decoded barcode is a QR Code. |
| [`eciSegments`](#ecisegments) | *List\<ECISegment\>?* | Represents the ECI segments of the decoded barcode. |

### format

The format of the barcode. One of the [`EnumBarcodeFormat`]({{ site.dcv_flutter_api }}core/enum/barcode-format.html).

```dart
BigInt format;
```

### formatString

The format of the barcode as a text string instead of an `EnumBarcodeFormat`.

```dart
String formatString;
```

### text

The decoded text of the barcode.

```dart
String text;
```

### bytes

The raw bytes of the barcode.

```dart
Uint8List bytes;
```

### location

The location of the barcode in the image/frame as a [`Quadrilateral`]({{ site.dcv_flutter_api }}core/quadrilateral.html). The quadrilateral contains the four vertex points of the location, with the first vertex being the left-most vertex, then going in a clockwise direction for the remaining points.

```dart
Quadrilateral location;
```

### confidence

The confidence of the barcode result is a measure of the result's accuracy. If the confidence is lower than 30, the result will not be output by default as it is considered quite inaccurate.

```dart
int confidence;
```

### angle

The angle at which the barcode is detected if it's not aligned in the image/frame.

```dart
int angle;
```

### moduleSize

The size of the smallest module (dot or line) of the barcode.

```dart
int moduleSize;
```

### isDPM

Indicates whether the barcode is a Direct Part Marking (DPM) code, which is a unique type of DataMatrix code.

```dart
bool isDPM;
```

### isMirrored

Indicates whether the barcode image is mirrored.

```dart
bool isMirrored;
```

### isInverted

Indicates whether the barcode image is inverted (light bars on a dark background).

```dart
bool isInverted;
```

**Remarks**

Introduced in Dynamsoft Capture Vision Bundle 3.6.6000 and Dynamsoft Barcode Reader Bundle 11.6.6000.

### qrCodeDetails

Represents extended info (as [`QRCodeDetails`](qr-code-details.md)) that is specific to QR Codes, if the decoded barcode is a QR Code.

```dart
QRCodeDetails? qrCodeDetails;
```

### aztecDetails

Represents extended info (as [`AztecDetails`](aztec-details.md)) that is specific to Aztec codes, if the decoded barcode is an Aztec code.

```dart
AztecDetails? aztecDetails;
```

### dataMatrixDetails

Represents extended info (as [`DataMatrixDetails`](datamatrix-details.md)) that is specific to DataMatrix codes, if the decoded barcode is a DataMatrix code.

```dart
DataMatrixDetails? dataMatrixDetails;
```

### oneDCodeDetails

Represents extended info (as [`OneDCodeDetails`](oned-details.md)) that is specific to 1D codes, if the decoded barcode is a 1D code.

```dart
OneDCodeDetails? oneDCodeDetails;
```

### pdf417Details

Represents extended info (as [`PDF417Details`](pdf417-details.md)) that is specific to PDF417 codes, if the decoded barcode is a PDF417 code.

```dart
PDF417Details? pdf417Details;
```

### eciSegments

Represents the Extended Channel Interpretation (ECI) segments of the decoded barcode. Each ECI segment specifies the character encoding used for a portion of the decoded bytes.

```dart
List<ECISegment>? eciSegments;
```
