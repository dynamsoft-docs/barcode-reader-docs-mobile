---
layout: default-layout
title: BarcodeFormat - Dynamsoft Barcode Reader iOS Enumerations
description: The enumeration BarcodeFormat of Dynamsoft Barcode Reader iOS defines the supported barcode formats.
keywords: Barcode formats
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
breadcrumbText: BarcodeFormat
codeAutoHeight: true
---

# Enumeration BarcodeFormat

`BarcodeFormat` defines the supported barcode formats.

<div class="sample-code-prefix template2"></div>
   >- Objective-C
   >- Swift
   >
>
```objc
typedef NS_OPTIONS(NSUInteger , DSBarcodeFormat)
{
   /**No barcode format in BarcodeFormat*/
   DSBarcodeFormatNull = 0,
   /**All supported formats in BarcodeFormat .*/
   DSBarcodeFormatAll = 0xFFFFFFFEFFFFFFFF,
   DSBarcodeFormatDefault = 0xFE3BFFFF,
   /**Code 39*/
   DSBarcodeFormatCode39 = 1,
   /**Code 128*/
   DSBarcodeFormatCode128 = 1 << 1,
   /**Code 93*/
   DSBarcodeFormatCode93 = 1 << 2,
   /**Codabar*/
   DSBarcodeFormatCodabar = 1 << 3,
   /**Interleaved 2 of 5*/
   DSBarcodeFormatITF = 1 << 4,
   /**EAN-13*/
   DSBarcodeFormatEAN13 = 1 << 5,
   /**EAN-8*/
   DSBarcodeFormatEAN8 = 1 << 6,
   /**UPC-A*/
   DSBarcodeFormatUPCA = 1 << 7,
   /**UPC-E*/
   DSBarcodeFormatUPCE = 1 << 8,
   /**Industrial 2 of 5*/
   DSBarcodeFormatIndustrial25 = 1 << 9,
   /**CODE39 Extended*/
   DSBarcodeFormatCode39Extended = 1 << 10,
    /**DataBar Omnidirectional*/
   DSBarcodeFormatGS1DatabarOmnidirectional = 1 << 11,
    /**DataBar Truncated*/
   DSBarcodeFormatGS1DatabarTruncated = 1 << 12,
    /**DataBar Stacked*/
   DSBarcodeFormatGS1DatabarStacked = 1 << 13,
    /**DataBar Stacked Omnidirectional*/
   DSBarcodeFormatGS1DatabarStackedOmnidirectional = 1 << 14,
    /**DataBar Expanded*/
   DSBarcodeFormatGS1DatabarExpanded = 1 << 15,
    /**DataBar Expaned Stacked*/
   DSBarcodeFormatGS1DatabarExpandedStacked = 1 << 16,
    /**DataBar Limited*/
   DSBarcodeFormatGS1DatabarLimited = 1 << 17,
   /**Patch code.*/
   DSBarcodeFormatPatchCode = 1 << 18,
    /**Micro PDF417*/
   DSBarcodeFormatMicroPDF417 = 1 << 19,
   /**MSI Code*/
   DSBarcodeFormatMSICode = 1 << 20,
   /**CODE_11 .*/
   DSBarcodeFormatCode11 = 1 << 21,
   /**Decode barcode with 2 digital addons.*/
   DSBarcodeFormatTwoDigitAddOn = 1 << 22,
   /**Decode barcode with 5 digital addons.*/
   DSBarcodeFormatFiveDigitAddOn = 1 << 23,
   /**Code 32*/
   DSBarcodeFormatCode32 =  1L << 24,
   /**PDF417*/
   DSBarcodeFormatPDF417 = 1 << 25,
   /**QRCode*/
   DSBarcodeFormatQRCode = 1 << 26,
   /**DataMatrix*/
   DSBarcodeFormatDataMatrix = 1 << 27,
   /**AZTEC*/
   DSBarcodeFormatAztec = 1 << 28,
   /**MAXICODE*/
   DSBarcodeFormatMaxiCode = 1 << 29,
   /**Micro QR Code*/
   DSBarcodeFormatMicroQR = 1 << 30,
   /**GS1 Composite Code*/
   DSBarcodeFormatGS1Composite = 1 << 31,
   /**Combined value of BF_CODABAR, BF_CODE_128, BF_CODE_39, BF_CODE_39_Extended, BF_CODE_93, BF_EAN_13, BF_EAN_8, INDUSTRIAL_25, BF_ITF, BF_UPC_A, BF_UPC_E, BF_MSI_CODE, BF_CODE_11*/
   DSBarcodeFormatOneD = 0x3007FF,
   /**Combined value of BF_GS1_DATABAR_OMNIDIRECTIONAL, BF_GS1_DATABAR_TRUNCATED, BF_GS1_DATABAR_STACKED, BF_GS1_DATABAR_STACKED_OMNIDIRECTIONAL, BF_GS1_DATABAR_EXPANDED, BF_GS1_DATABAR_EXPANDED_STACKED, BF_GS1_DATABAR_LIMITED*/
   DSBarcodeFormatGS1Databar = 0x3F800,
   DSBarcodeFormatNonStandardBarcode = 1 << 32,
   /**DotCode Barcode.
   When you set this barcode format, the library will automatically add DSLocalizationModeStatisticsMarks to LocalizationMode if you don't set it,*/
   DSBarcodeFormatDotCode = 1 << 33,
   /**PHARMACODE_ONE_TRACK*/
   DSBarcodeFormatPharmaCodeOneTrack = 1 << 34,
   /**PHARMACODE_ONE_TRACK*/
   DSBarcodeFormatPharmaCodeTwoTrack = 1 << 35,
   /**Matrix25.*/
   DSBarcodeFormatMatrix25 = 1L << 36,
   /**PHARMACODE*/
   DSBarcodeFormatPharmaCode = 0xC00000000,
   /**USPS Intelligent Mail.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   DSBarcodeFormatUSPSIntelligentMail = 1 << 52,
   /**Postnet.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   DSBarcodeFormatPostnet = 1 << 53,
   /**Planet.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   DSBarcodeFormatPlanet = 1 << 54,
   /**Australian Post.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   DSBarcodeFormatAustralianPost = 1 << 55,
   /**Royal Mail 4-State Customer Barcode.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   DSBarcodeFormatRM4SCC = 1 << 56,
   /**Kix*/
   DSBarcodeFormatKIX = 1L << 57,
   /**Telepen*/
   DSBarcodeFormatTelepen = 1L << 37,
   /**Telepen Numeric. A variation of the Telepen format optimized for encoding numeric data only.*/
   DSBarcodeFormatTelepenNumeric = 1L << 38,
   /**Combined value of BF2_USPSINTELLIGENTMAIL, BF2_POSTNET, BF2_PLANET, BF2_AUSTRALIANPOST, BF2_RM4SCC, BF_KIX.*/
   DSBarcodeFormatPostalCode = 0x3F0000000000000
};
```
>
```swift
public struct BarcodeFormat : OptionSet
{
   public let rawValue: UInt
   public init(rawValue: UInt)
   // For no barcode format, use an empty option set: [].
   /**All supported formats in BarcodeFormat .*/
   public static let all: BarcodeFormat  // 0xFFFFFFFEFFFFFFFF
   public static let `default`: BarcodeFormat  // 0xFE3BFFFF
   /**Code 39*/
   public static let code39: BarcodeFormat  // 1
   /**Code 128*/
   public static let code128: BarcodeFormat  // 1 << 1
   /**Code 93*/
   public static let code93: BarcodeFormat  // 1 << 2
   /**Codabar*/
   public static let codabar: BarcodeFormat  // 1 << 3
   /**Interleaved 2 of 5*/
   public static let itf: BarcodeFormat  // 1 << 4
   /**EAN-13*/
   public static let ean13: BarcodeFormat  // 1 << 5
   /**EAN-8*/
   public static let ean8: BarcodeFormat  // 1 << 6
   /**UPC-A*/
   public static let upca: BarcodeFormat  // 1 << 7
   /**UPC-E*/
   public static let upce: BarcodeFormat  // 1 << 8
   /**Industrial 2 of 5*/
   public static let industrial25: BarcodeFormat  // 1 << 9
   /**CODE39 Extended*/
   public static let code39Extended: BarcodeFormat  // 1 << 10
   /**DataBar Omnidirectional*/
   public static let gs1DatabarOmnidirectional: BarcodeFormat  // 1 << 11
   /**DataBar Truncated*/
   public static let gs1DatabarTruncated: BarcodeFormat  // 1 << 12
   /**DataBar Stacked*/
   public static let gs1DatabarStacked: BarcodeFormat  // 1 << 13
   /**DataBar Stacked Omnidirectional*/
   public static let gs1DatabarStackedOmnidirectional: BarcodeFormat  // 1 << 14
   /**DataBar Expanded*/
   public static let gs1DatabarExpanded: BarcodeFormat  // 1 << 15
   /**DataBar Expaned Stacked*/
   public static let gs1DatabarExpandedStacked: BarcodeFormat  // 1 << 16
   /**DataBar Limited*/
   public static let gs1DatabarLimited: BarcodeFormat  // 1 << 17
   /**Patch code.*/
   public static let patchCode: BarcodeFormat  // 1 << 18
   /**Micro PDF417*/
   public static let microPDF417: BarcodeFormat  // 1 << 19
   /**MSI Code*/
   public static let msiCode: BarcodeFormat  // 1 << 20
   /**CODE_11.*/
   public static let code11: BarcodeFormat  // 1 << 21
   /**Decode barcode with 2 digital addons.*/
   public static let twoDigitAddOn: BarcodeFormat  // 1 << 22
   /**Decode barcode with 5 digital addons.*/
   public static let fiveDigitAddOn: BarcodeFormat  // 1 << 23
   /**Code 32*/
   public static let code32: BarcodeFormat  // 1 << 24
   /**PDF417*/
   public static let pdf417: BarcodeFormat  // 1 << 25
   /**QRCode*/
   public static let qrCode: BarcodeFormat  // 1 << 26
   /**DataMatrix*/
   public static let dataMatrix: BarcodeFormat  // 1 << 27
   /**AZTEC*/
   public static let aztec: BarcodeFormat  // 1 << 28
   /**MAXICODE*/
   public static let maxiCode: BarcodeFormat  // 1 << 29
   /**Micro QR Code*/
   public static let microQR: BarcodeFormat  // 1 << 30
   /**GS1 Composite Code*/
   public static let gs1Composite: BarcodeFormat  // 1 << 31
   /**Combined value of BF_CODABAR, BF_CODE_128, BF_CODE_39, BF_CODE_39_Extended, BF_CODE_93, BF_EAN_13, BF_EAN_8, INDUSTRIAL_25, BF_ITF, BF_UPC_A, BF_UPC_E, BF_MSI_CODE, BF_CODE_11*/
   public static let oneD: BarcodeFormat  // 0x3007FF
   /**Combined value of BF_GS1_DATABAR_OMNIDIRECTIONAL, BF_GS1_DATABAR_TRUNCATED, BF_GS1_DATABAR_STACKED, BF_GS1_DATABAR_STACKED_OMNIDIRECTIONAL, BF_GS1_DATABAR_EXPANDED, BF_GS1_DATABAR_EXPANDED_STACKED, BF_GS1_DATABAR_LIMITED*/
   public static let gs1Databar: BarcodeFormat  // 0x3F800
   public static let nonStandardBarcode: BarcodeFormat  // 1 << 32
   /**DotCode Barcode.
   When you set this barcode format, the library will automatically add DSLocalizationModeStatisticsMarks to LocalizationMode if you don't set it,*/
   public static let dotCode: BarcodeFormat  // 1 << 33
   /**PHARMACODE_ONE_TRACK*/
   public static let pharmaCodeOneTrack: BarcodeFormat  // 1 << 34
   /**PHARMACODE_ONE_TRACK*/
   public static let pharmaCodeTwoTrack: BarcodeFormat  // 1 << 35
   /**Matrix25.*/
   public static let matrix25: BarcodeFormat  // 1 << 36
   /**PHARMACODE*/
   public static let pharmaCode: BarcodeFormat  // 0xC00000000
   /**USPS Intelligent Mail.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   public static let uspsIntelligentMail: BarcodeFormat  // 1 << 52
   /**Postnet.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   public static let postnet: BarcodeFormat  // 1 << 53
   /**Planet.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   public static let planet: BarcodeFormat  // 1 << 54
   /**Australian Post.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   public static let australianPost: BarcodeFormat  // 1 << 55
   /**Royal Mail 4-State Customer Barcode.
   When you set this barcode format, the library will automatically add LocalizationModeStatisticsPostalCode to LocalizationMode if you don't set it,*/
   public static let rm4scc: BarcodeFormat  // 1 << 56
   /**Kix*/
   public static let kix: BarcodeFormat  // 1 << 57
   /**Telepen*/
   public static let telepen: BarcodeFormat  // 1 << 37
   /**Telepen Numeric. A variation of the Telepen format optimized for encoding numeric data only.*/
   public static let telepenNumeric: BarcodeFormat  // 1 << 38
   /**Combined value of BF2_USPSINTELLIGENTMAIL, BF2_POSTNET, BF2_PLANET, BF2_AUSTRALIANPOST, BF2_RM4SCC, BF_KIX.*/
   public static let postalCode: BarcodeFormat  // 0x3F0000000000000
}
```
