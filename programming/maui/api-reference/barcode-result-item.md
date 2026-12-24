---
layout: default-layout
title: BarcodeResultItem Class - Dynamsoft Barcode Reader MAUI Edition
description: "Learn what BarcodeResultItem does in Dynamsoft Barcode Reader .NET MAUI API, including its purpose, key data, and how it supports capture workflows today."
keywords: GetFormat, GetText, GetLocation, GetConfidence, GetModuleSize, BarcodeResultItem, api reference
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: BarcodeResultItem
---

# BarcodeResultItem Class

The `BarcodeResultItem` class represents a barcode result item decoded by the barcode reader. It is derived from [`CapturedResultItem`]({{ site.dcvb_maui_api }}core/captured-result-item.html).

## Definition

*Namespace:* Dynamsoft.BarcodeReader.Maui

*Assembly:* Dynamsoft.CaptureVisionBundle.Maui

```csharp
class BarcodeResultItem : CapturedResultItem
```

## Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| [`Format`](#format) | *[EnumBarcodeFormat]({{ site.dbr_maui_api }}enum/barcode-format.html)* | Get the format of the barcode. |
| [`FormatString`](#formatstring) | *string* | Get the format text of the barcode. |
| [`Text`](#text) | *string* | Get the decoded text of the barcode. |
| [`Bytes`](#bytes) | *byte[]* | Get the decoded bytes of the barcode. |
| [`Location`](#location) | *Quadrilateral* | Get the location of the barcode. |
| [`Confidence`](#confidence) | *int* | Get the confidence of the decoding result. |
| [`Angle`](#angle) | *int* | Get the rotation angle of the barcode. |
| [`ModuleSize`](#modulesize) | *int* | Get the module size of the barcode. |
| [`IsDPM`](#isdpm) | *bool* | Check whether the barcode is a DPM barcode. |
| [`IsMirrored`](#ismirrored) | *bool* | Check whether the barcode is mirrored. |
| [`IsInverted`](#isinverted) | *bool* | Indicates whether the barcode image has light bars on a dark background. |
| [`EciSegments`](#ecisegments) | *ECISegment[]?* | The ECI segments of the decoded barcode. |
| [`QRCodeDetails`](#qrcodedetails) | *QRCodeDetails?* | The details of a QR Code. |
| [`AztecDetails`](#aztecdetails) | *AztecDetails?* | The details of an Aztec code. |
| [`PDF417Details`](#pdf417details) | *PDF417Details?* | The details of a PDF417 barcode. |
| [`DataMatrixDetails`](#datamatrixdetails) | *DataMatrixDetails?* | The details of a Data Matrix code. |
| [`OneDCodeDetails`](#onedcodedetails) | *OneDCodeDetails?* | The details of a 1D barcode. |

The following properties are inherited from class [`CapturedResultItem`]({{ site.dcvb_maui_api }}core/captured-result-item.html).

| Property | Type | Description |
| -------- | ---- | ----------- |
| [`Type`]({{ site.dcvb_maui_api }}core/captured-result-item.html#type) | *[EnumCapturedResultItemType]({{ site.dcvb_maui_api }}core/enum/captured-result-item-type.html)* | Get the type of the captured result item. |
| [`TargetROIDefName`]({{ site.dcvb_maui_api }}core/captured-result-item.html#targetroidefname) | *string* | The name of the [`TargetROIDef`]({{ site.dcvb_parameters_reference }}target-roi-def/) object which includes a task that generated the result. |
| [`TaskName`]({{ site.dcvb_maui_api }}core/captured-result-item.html#taskname) | *string* | The name of the task that generated the result. |

### Format

Get the format of the barcode. This format will be one of the [`EnumBarcodeFormat`]({{site.dbr_maui_api}}enum/barcode-format.html) items.

```csharp
EnumBarcodeFormat Format { get; }
```

### FormatString

Get the format of the barcode, but as text instead of a `BarcodeFormat` item.

```csharp
string FormatString { get; }
```

### Text

Get the raw decoded text of the barcode.

```csharp
string Text { get; }
```

### Bytes

Get the raw bytes of the decoded barcode text.

```csharp
byte[] Bytes { get; }
```

### Location

Get the location of the barcode as a [Quadrilateral]({{ site.dcvb_maui_api }}core/quadrilateral.html). The quadrilateral contains the four vertex points of the location, with the first vertex being the left-most vertex, and going in a clockwise direction.

```csharp
Quadrilateral Location { get; }
```

### Confidence

Get the confidence of the decoded result, which is a measure of the result's accuracy. If the confidence is lower than 30, the result will not be output by default.

```csharp
int Confidence { get; }
```

### Angle

If the barcode is captured at an angle, this property returns the rotation angle of the barcode.

```csharp
int Angle { get; }
```

### ModuleSize

Get the module size of the barcode.

```csharp
int ModuleSize { get; }
```

### IsDPM

Tells you whether the barcode is a DPM barcode, which is a unique type of Datamatrix code.

```csharp
bool IsDPM { get; }
```

### IsMirrored

Check whether the barcode is mirrored.

```csharp
bool IsMirrored { get; }
```

### IsInverted

Indicates whether the barcode image is inverted (light bars on a dark background).

```csharp
bool IsInverted { get; }
```

**Remarks**

Introduced in Dynamsoft Capture Vision Bundle 3.6.6000 and Dynamsoft Barcode Reader Bundle 11.6.6000.

### EciSegments

The Extended Channel Interpretation (ECI) segments of the decoded barcode. Each ECI segment specifies the character encoding used for a portion of the decoded bytes.

```csharp
ECISegment[]? EciSegments { get; }
```

**Remarks**

- Introduced in Dynamsoft Barcode Reader SDK version 11.4.1200 and Dynamsoft Capture Vision version 3.4.1200.

### QRCodeDetails

The details of a QR Code, as a [`QRCodeDetails`](qr-code-details.md) object.

```csharp
QRCodeDetails? QRCodeDetails { get; }
```

### AztecDetails

The details of an Aztec code, as an [`AztecDetails`](aztec-details.md) object.

```csharp
AztecDetails? AztecDetails { get; }
```

### PDF417Details

The details of a PDF417 barcode, as a [`PDF417Details`](pdf417-details.md) object.

```csharp
PDF417Details? PDF417Details { get; }
```

### DataMatrixDetails

The details of a Data Matrix code, as a [`DataMatrixDetails`](datamatrix-details.md) object.

```csharp
DataMatrixDetails? DataMatrixDetails { get; }
```

### OneDCodeDetails

The details of a 1D barcode, as a [`OneDCodeDetails`](oned-details.md) object.

```csharp
OneDCodeDetails? OneDCodeDetails { get; }
```
