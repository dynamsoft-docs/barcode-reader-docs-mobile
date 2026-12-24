---
layout: default-layout
title: EnumBarcodeFormat - Dynamsoft Barcode Reader React Native
description: Enumeration EnumBarcodeFormat of DBR React Native Edition defines the supported barcode formats.
keywords: barcode format, React Native, OneD, QR Code, GS1 Databar
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: EnumBarcodeFormat
---

# EnumBarcodeFormat

`EnumBarcodeFormat` is an enumeration that represents the supported barcode formats of the Barcode Reader.

## Definition

*Assembly:* dynamsoft-capture-vision-react-native

```tsx
const EnumBarcodeFormat = {
    BF_NULL:BigInt(0x00),
    BF_ALL:BigInt(0xFFFFFFFEFFFFFFFFn),
    BF_DEFAULT:BigInt(0xFE3BFFFF),
    BF_ONED:BigInt(0x003007FF),
    BF_GS1_DATABAR:BigInt(0x0003F800),
    BF_CODE_39:BigInt(0x1),
    BF_CODE_128:BigInt(0x2),
    BF_CODE_93:BigInt(0x4),
    BF_CODABAR:BigInt(0x8),
    BF_ITF:BigInt(0x10),
    BF_EAN_13:BigInt(0x20),
    BF_EAN_8:BigInt(0x40),
    BF_UPC_A:BigInt(0x80),
    BF_UPC_E:BigInt(0x100),
    BF_INDUSTRIAL_25:BigInt(0x200),
    BF_CODE_39_EXTENDED:BigInt(0x400),
    BF_GS1_DATABAR_OMNIDIRECTIONAL:BigInt(0x800),
    BF_GS1_DATABAR_TRUNCATED:BigInt(0x1000),
    BF_GS1_DATABAR_STACKED:BigInt(0x2000),
    BF_GS1_DATABAR_STACKED_OMNIDIRECTIONAL:BigInt(0x4000),
    BF_GS1_DATABAR_EXPANDED:BigInt(0x8000),
    BF_GS1_DATABAR_EXPANDED_STACKED:BigInt(0x10000),
    BF_GS1_DATABAR_LIMITED:BigInt(0x20000),
    BF_PATCHCODE:BigInt(0x00040000),
    BF_CODE_32:BigInt(0x01000000),
    BF_PDF417:BigInt(0x02000000),
    BF_QR_CODE:BigInt(0x04000000),
    BF_DATAMATRIX:BigInt(0x08000000),
    BF_AZTEC:BigInt(0x10000000),
    BF_MAXICODE:BigInt(0x20000000),
    BF_MICRO_QR:BigInt(0x40000000),
    BF_MICRO_PDF417:BigInt(0x00080000),
    BF_GS1_COMPOSITE:BigInt(0x80000000),
    BF_MSI_CODE:BigInt(0x100000),
    BF_CODE_11:BigInt(0x200000),
    BF_TWO_DIGIT_ADD_ON:BigInt(0x400000),
    BF_FIVE_DIGIT_ADD_ON:BigInt(0x800000),
    BF_MATRIX_25:BigInt(0x1000000000),
    BF_TELEPEN:BigInt(0x2000000000),
    BF_TELEPEN_NUMERIC:BigInt(0x4000000000),
    BF_POSTALCODE:BigInt(0x3F0000000000000),
    BF_NONSTANDARD_BARCODE:BigInt(0x100000000),
    BF_USPSINTELLIGENTMAIL:BigInt(0x10000000000000),
    BF_POSTNET:BigInt(0x20000000000000n),
    BF_PLANET:BigInt(0x40000000000000n),
    BF_AUSTRALIANPOST:BigInt(0x80000000000000n),
    BF_RM4SCC:BigInt(0x100000000000000n),
    BF_KIX:BigInt(0x200000000000000n),
    BF_DOTCODE:BigInt(0x200000000),
    BF_PHARMACODE_ONE_TRACK:BigInt(0x400000000),
    BF_PHARMACODE_TWO_TRACK:BigInt(0x800000000),
    BF_PHARMACODE:BigInt(0xC00000000)
}
```

## Members

| Member | Description |
| ------ | ----------- |
| `BF_NULL` | No barcode format specified. |
| `BF_ALL` | Represents all supported barcode formats. Useful for scanning operations where any type of barcode is acceptable. |
| `BF_DEFAULT` | Default barcode formats that are commonly used. This is a subset of `BF_ALL` tailored for general use. |
| `BF_ONED` | One-dimensional barcode formats, including BF_CODE_39, BF_CODE_128, BF_CODE_93, BF_CODABAR, BF_ITF, BF_EAN_13, BF_EAN_8, BF_UPC_A, BF_UPC_E, BF_INDUSTRIAL_25, BF_CODE_39_EXTENDED, BF_MSI_CODE and BF_CODE_11. |
| `BF_CODE_39` | Code 39 format, widely used in various industries for inventory and manufacturing. |
| `BF_CODE_128` | Code 128 format, a high-density barcode for alphanumeric or numeric-only data. |
| `BF_CODE_93` | Code 93 format, similar to Code 39 but more compact and secure with support for the full ASCII character set. |
| `BF_CODABAR` | Codabar format, used for various numeric barcodes in libraries, blood banks, and parcels. |
| `BF_ITF` | Interleaved 2 of 5 format, a numeric-only barcode used in warehousing, distribution, and logistics. |
| `BF_EAN_13` | EAN-13 format, a superset of the UPC-A barcode used worldwide for marking retail goods. |
| `BF_EAN_8` | EAN-8 format, a compressed version of EAN-13 for smaller packages. |
| `BF_UPC_A` | UPC-A format, widely used in the United States and Canada for tracking trade items in stores. |
| `BF_UPC_E` | UPC-E format, a smaller version of the UPC-A barcode used for smaller packages. |
| `BF_INDUSTRIAL_25` | Industrial 2 of 5 format, an older, numeric-only barcode used in the industrial sector. |
| `BF_CODE_39_EXTENDED` | Extended Code 39 format, capable of encoding the full ASCII character set by combining standard Code 39 characters. |
| `BF_GS1_DATABAR` | GS1 DataBar barcode formats, including BF_GS1_DATABAR_OMNIDIRECTIONAL, BF_GS1_DATABAR_TRUNCATED, BF_GS1_DATABAR_STACKED, BF_GS1_DATABAR_STACKED_OMNIDIRECTIONAL, BF_GS1_DATABAR_EXPANDED, BF_GS1_DATABAR_EXPANDED_STACKED, BF_GS1_DATABAR_LIMITED. These barcodes are designed for use in retail and healthcare for fresh foods and small items. |
| `BF_GS1_DATABAR_STACKED_OMNIDIRECTIONAL` | GS1 DataBar Stacked Omnidirectional format. |
| `BF_GS1_DATABAR_TRUNCATED` | GS1 DataBar Truncated format. |
| `BF_GS1_DATABAR_STACKED` | GS1 DataBar Stacked format. |
| `BF_GS1_DATABAR_OMNIDIRECTIONAL` | GS1 DataBar Omnidirectional format. |
| `BF_GS1_DATABAR_EXPANDED` | GS1 DataBar Expanded format. |
| `BF_GS1_DATABAR_EXPANDED_STACKED` | GS1 DataBar Expanded Stacked format. |
| `BF_GS1_DATABAR_LIMITED` | GS1 DataBar Limited format. |
| `BF_PATCHCODE` | Patch code, a special barcode used for document scanning applications to separate batches of documents. |
| `BF_MICRO_PDF417` | Micro PDF417, a compact version of PDF417 used for applications where space is limited. |
| `BF_MSI_CODE` | MSI Code, a barcode used in inventory and warehouse to encode information in the distribution of goods. |
| `BF_CODE_11` | Code 11, used primarily for labeling telecommunications equipment. |
| `BF_TWO_DIGIT_ADD_ON` | Two-Digit Add-On, an extension to UPC and EAN codes for magazines and books. |
| `BF_FIVE_DIGIT_ADD_ON` | Five-Digit Add-On, used with UPC and EAN codes for additional data, such as suggested retail price. |
| `BF_CODE_32` | Code 32, also known as Italian PharmaCode, used specifically in the Italian pharmaceutical industry. |
| `BF_PDF417` | PDF417, a two-dimensional barcode used in a variety of applications, capable of encoding large amounts of data. |
| `BF_QR_CODE` | QR Code, a widely used two-dimensional barcode with high data capacity and error correction capability. |
| `BF_DATAMATRIX` | DataMatrix, a two-dimensional barcode used for marking small items, providing high data density and reliability. |
| `BF_AZTEC` | Aztec, a two-dimensional barcode known for its compact size and suitability for encoding small amounts of data efficiently. |
| `BF_MAXICODE` | MaxiCode, a two-dimensional barcode used primarily for parcel and package tracking in logistics and postal services. |
| `BF_MICRO_QR` | Micro QR, a smaller version of the QR Code designed for applications where space is limited. |
| `BF_GS1_COMPOSITE` | GS1 Composite, a group of barcodes used in conjunction with GS1 DataBar or linear barcodes to provide additional information. |
| `BF_NONSTANDARD_BARCODE` | Nonstandard barcode, a placeholder for barcodes that do not conform to established industry standards. |
| `BF_DOTCODE` | DotCode, a two-dimensional barcode designed for high-speed printing applications. |
| `BF_PHARMACODE` | PharmaCode, a general category that includes both BF_PHARMACODE_ONE_TRACK and BF_PHARMACODE_TWO_TRACK. |
| `BF_PHARMACODE_ONE_TRACK` | PharmaCode One Track, used in the pharmaceutical industry for packaging control. |
| `BF_PHARMACODE_TWO_TRACK` | PharmaCode Two Track, an extension of PharmaCode for encoding additional data. |
| `BF_MATRIX_25` | Matrix 2 of 5, an older form of barcode used in warehouse sorting and conveyor systems. |
| `BF_POSTALCODE` | Combined value of BF_USPSINTELLIGENTMAIL, BF_POSTNET, BF_PLANET, BF_AUSTRALIANPOST, BF_RM4SCC, BF_KIX. |
| `BF_USPSINTELLIGENTMAIL` | USPS Intelligent Mail, a barcode used by the United States Postal Service to provide greater information and tracking capabilities. |
| `BF_POSTNET` | Postnet, used by the USPS for automating the sorting of mail. |
| `BF_PLANET` | Planet, another USPS barcode, similar to Postnet, but with additional data capacity. |
| `BF_AUSTRALIANPOST` | Australian Post, barcodes used by the Australian postal service for mail sorting. |
| `BF_RM4SCC` | RM4SCC (Royal Mail 4 State Customer Code), used by the UK's Royal Mail for automated mail sorting. |
| `BF_KIX` | KIX (Klant index - Customer index), used by the Dutch postal service for sorting mail. |
| `BF_TELEPEN` | Telepen. |
| `BF_TELEPEN_NUMERIC` | Telepen Numeric. A variation of the Telepen format optimized for encoding numeric data only. |
