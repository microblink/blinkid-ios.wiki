> BlinkID recognizers include ID, passport, driver's license recognizers as well as generic recognizers such as MRTD recognizer for scanning MRZ. Concrete recognizers are listed at the bottom of this document.

If you completed [Obtaining scanning results](https://github.com/BlinkID/blinkid-ios/wiki/Obtaining-scanning-results) guide, you learned that in order to use a specific recognizer, you need to specify Recognizer Settings object in the initialization stage, and collect Recognizer Result object in the success callback.

Here we explain the general usage of BlinkID recognizers.

Back to ["Getting started" guide](https://github.com/BlinkID/blinkid-ios/wiki/Getting-started).

### Initializing BlinkID recognizers

Below is the sample source code which initializes the scanning for MRTD documents.

```objective-c

// To specify we want to perform MRTD (machine readable travel document) recognition, initialize the MRTD recognizer settings
PPMrtdRecognizerSettings *mrtdRecognizerSettings = [[PPMrtdRecognizerSettings alloc] init];

// Add MRTD Recognizer setting to a list of used recognizer settings
[settings.scanSettings addRecognizerSettings:mrtdRecognizerSettings];
```

Other BlinkID recognizers can be added the same way. Keep in mind that some recognizers have different properties which enable you to customize the scanning process for your specific use case. If you are using a specific recognizer we highly suggest listing through documentation of it's properties.

### Retrieving results

Retrieving results is described in [Obtaining scanning results](https://github.com/BlinkID/blinkid-ios/wiki/Obtaining-scanning-results) section.

Keep in mind that every specific recognizer has it's own result class. For example `PPMrtdRecognizerSettings` used for initializing MRZ scanning outputs results as `PPMrtdRecognizerResult` in `scanningViewController:didOutputResults:` callback method.

### Retrieving dewarped images

BlinkID recognizers can retrieve dewarped images of documents. In addition, some recognizer can also include dewarped images of some specific document parts. For example Singapore ID recognizer can also retrieve dewarped image of owners portrait.

To retrieve dewarped images you need to:
- Enable output of dewarped images in `PPMetadataSettings`. This is done when creating `PPSettings` object. `dewarpedImage` property must be set to `YES`:
```objective-c
// Initialization of PPSettings. These settings will later be used for creation of PPCoordinator
PPSettings *settings = [[PPSettings alloc] init];

settings.metadataSettings.dewarpedImage = YES;
```
- Enable output dewarped images for your recognizer. This step is not needed for all recognizers. Most recognizers have a property to enable outputting of dewarped images. This property must be set to `YES`. For example, `PPSingaporeIDRecognizerSettings` has property named `displayFullDocumentImage`.

- Retrieve outputted images in `scanningViewController:didOutputMetadata:` callback method of `PPScanningDelegate` protocol. Below is sample source code of how this can be achieved:
```objective-c
- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
             didOutputMetadata:(PPMetadata *)metadata {

    // Check whether outputted metadata is image
    if ([metadata isKindOfClass:[PPImageMetadata class]]) {
        PPImageMetadata *imageMetadata = (PPImageMetadata *)metadata;
		
		/**
		 * Check whether outputted image is dewarped image. If only dewarped images are outputted this condition isn't needed.
		 * However, this can be useful if current or succesful frame outputs are also enabled in PPMetadataSettings explained in first step of this section 
		 */
        if (imageMetadata.imageType == PPImageMetadataTypeDewarpedImage) {
            UIImage *image = imageMetadata.image;
			// process the image as you wish
        }		
    }
}
```

### List of available BlinkID recognizers

| BlinkID | Description |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[`PPPolishIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPPolishIDBackRecognizerSettings.html)||
|[`PPPolishIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPPolishIDCombinedRecognizerSettings.html)||
|[`PPPolishIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPPolishIDFrontRecognizerSettings.html)||
|[`PPMrtdRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPMrtdRecognizerSettings.html)||
|[`PPMrtdCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPMrtdCombinedRecognizerSettings.html)||
|[`PPSwedenDLFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSwedenDLFrontRecognizerSettings.html)||
|[`PPMyKadBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPMyKadBackRecognizerSettings.html)||
|[`PPMyKadFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPMyKadFrontRecognizerSettings.html)||
|[`PPMyTenteraRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPMyTenteraRecognizerSettings.html)||
|[`PPMalaysianDLFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPMalaysianDLFrontRecognizerSettings.html)||
|[`PPiKadRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPiKadRecognizerSettings.html)||
|[`PPIndonesianIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPIndonesianIDFrontRecognizerSettings.html)||
|[`PPLivenessRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPLivenessRecognizerSettings.html)||
|[`PPSerbianIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSerbianIDBackRecognizerSettings.html)||
|[`PPSerbianIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSerbianIDCombinedRecognizerSettings.html)||
|[`PPSerbianIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSerbianIDFrontRecognizerSettings.html)||
|[`PPCroIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPCroIDBackRecognizerSettings.html)||
|[`PPCroIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPCroIDCombinedRecognizerSettings.html)||
|[`PPCroIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPCroIDFrontRecognizerSettings.html)||
|[`PPAustraliaDLBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPAustraliaDLBackRecognizerSettings.html)||
|[`PPAustraliaDLFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPAustraliaDLFrontRecognizerSettings.html)||
|[`PPGermanIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPGermanIDBackRecognizerSettings.html)||
|[`PPGermanPassportRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPGermanPassportRecognizerSettings.html)||
|[`PPGermanIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPGermanIDCombinedRecognizerSettings.html)||
|[`PPGermanOldIDRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPGermanOldIDRecognizerSettings.html)||
|[`PPGermanIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPGermanIDFrontRecognizerSettings.html)||
|[`PPDocumentFaceRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPDocumentFaceRecognizerSettings.html)||
|[`PPSlovakIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSlovakIDBackRecognizerSettings.html)||
|[`PPSlovakIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSlovakIDCombinedRecognizerSettings.html)||
|[`PPSlovakIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSlovakIDFrontRecognizerSettings.html)||
|[`PPSwissIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSwissIDBackRecognizerSettings.html)||
|[`PPSwissPassportRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSwissPassportRecognizerSettings.html)||
|[`PPSwissIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSwissIDFrontRecognizerSettings.html)||
|[`PPColombiaIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPColombiaIDBackRecognizerSettings.html)||
|[`PPColombiaIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPColombiaIDFrontRecognizerSettings.html)||
|[`PPSlovenianIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSlovenianIDBackRecognizerSettings.html)||
|[`PPSlovenianIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSlovenianIDCombinedRecognizerSettings.html)||
|[`PPSlovenianIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSlovenianIDFrontRecognizerSettings.html)||
|[`PPSingaporeIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSingaporeIDBackRecognizerSettings.html)||
|[`PPSingaporeIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSingaporeIDCombinedRecognizerSettings.html)||
|[`PPSingaporeIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPSingaporeIDFrontRecognizerSettings.html)||
|[`PPRomanianIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPRomanianIDFrontRecognizerSettings.html)||
|[`PPHongKongIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPHongKongIDFrontRecognizerSettings.html)||
|[`PPNewZealandDLFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPNewZealandDLFrontRecognizerSettings.html)||
|[`PPEudlRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPEudlRecognizerSettings.html)||
|[`PPAusIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPAusIDBackRecognizerSettings.html)||
|[`PPAusPassportRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPAusPassportRecognizerSettings.html)||
|[`PPAusIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPAusIDCombinedRecognizerSettings.html)||
|[`PPAusIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPAusIDFrontRecognizerSettings.html)||
|[`PPEgyptIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPEgyptIDFrontRecognizerSettings.html)||
|[`PPUnitedArabEmiratesIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPUnitedArabEmiratesIDBackRecognizerSettings.html)||
|[`PPUnitedArabEmiratesIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPUnitedArabEmiratesIDFrontRecognizerSettings.html)||
|[`PPCzIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPCzIDBackRecognizerSettings.html)||
|[`PPCzIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPCzIDCombinedRecognizerSettings.html)||
|[`PPCzIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPCzIDFrontRecognizerSettings.html)||
|[`PPJordanIDBackRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPJordanIDBackRecognizerSettings.html)||
|[`PPJordanIDCombinedRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPJordanIDCombinedRecognizerSettings.html)||
|[`PPJordanIDFrontRecognizerSettings`](http://cocoadocs.org/docsets/PPBlinkID/2.18.1/Classes/PPJordanIDFrontRecognizerSettings.html)||
