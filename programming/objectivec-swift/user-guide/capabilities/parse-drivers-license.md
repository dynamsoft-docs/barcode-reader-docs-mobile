---
layout: default-layout
title: Parse Drivers' License - Dynamsoft Barcode Reader iOS
description: Learn how to parse Drivers' License with Dynamsoft Barcode Reader iOS.
keywords: parse, iOS, Drivers' License
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Parse Drivers License

## How to Enable Drivers License Parsing

1. Add a barcode reader task and the target ROI that uses it.

   ```json
   "BarcodeReaderTaskSettingOptions": [
     {
       "Name": "read-drivers-license",
       "BarcodeFormatIds": [
         "BF_PDF417"
       ]
     }
   ],
   "TargetROIDefOptions": [
     {
       "Name": "roi-drivers-license",
       "TaskSettingNameArray": [
         "read-drivers-license"
       ]
     }
   ]
   ```

2. Add a code parser task.

   ```json
   "CodeParserTaskSettingOptions": [
     {
       "Name": "parse-drivers-license",
       "CodeSpecifications": [
         "AAMVA_DL_ID",
         "AAMVA_DL_ID_WITH_MAG_STRIPE",
         "SOUTH_AFRICA_DL"
       ]
     }
   ]
   ```

3. Add semantic processing options and specify the target ROI to reference.

   ```json
   "SemanticProcessingOptions": [
     {
       "Name": "sp-drivers-license",
       "ReferenceObjectFilter": {
         "ReferenceTargetROIDefNameArray": [
           "roi-drivers-license"
         ]
       },
       "TaskSettingNameArray": [
         "parse-drivers-license"
       ]
     }
   ]
   ```

4. Add the semantic processing option names to your template.

   ```json
   "CaptureVisionTemplates": [
     {
       "Name": "ReadDriversLicense",
       "ImageROIProcessingNameArray": [
         "roi-drivers-license"
       ],
       "SemanticProcessingNameArray": [
         "sp-drivers-license"
       ]
     }
   ]
   ```

Combine these sections into one JSON file, and load it as described in [Initialize Customized Templates](init-customized-template.md).

## How to Receive Parsed Results

When semantic processing is enabled, parsed data is delivered through the same capture-result flow as other outputs. Use the result receiving patterns described in [Receive Results](receive-results.md) and then read the parsed output together with the barcode result returned for the current capture session.

## Common Fields

| Field Name | Description |
| ---------- | ----------- |
| CodeType | Code type, always has value "AAMVA_DL_ID" |
| AAMVAVersionNumber | AAMVA Version Number |
| fullName | Full name of cardholder |
| lastName | Last name of cardholder |
| givenName | Given name of cardholder |
| firstName | First name of cardholder |
| middleName | Middle name of cardholder |
| street_1 | Street portion of the cardholder address |
| street_2 | Second line of street portion of the cardholder address |
| city | City portion of the cardholder address |
| postalCode | Postal code portion of the cardholder address |
| licenseNumber | License/ID Number |
| vehicleClass | Jurisdiction-specific vehicle class / Driver License Classification Code |
| expirationDate | Expiration Date |
| birthDate | Date of Birth |
| sex | Sex |
| issuedDate | Date on which the document was issued |

View more [Drivers License fields]({{ site.code_types }}aamva-dl-id.html).