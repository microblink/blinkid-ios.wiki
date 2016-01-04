> UKDL recognizer is responsible for scanning, decoding and parsing front side of UK Driving licenses - UKDLs

If you completed [Obtaining scanning results](https://github.com/BlinkID/blinkid-ios/wiki/Obtaining-scanning-results-in-Swift) guide, you learned that in order to use a specific recognizer, you need to specify Recognizer Settings object in the initialization stage, and collect Recognizer Result object in the success callback.

Here we explain how to use UKDL recognizer, it's settings class `PPUkdlRecognizerSettings`, and result class `PPUkdlRecognizerResult` to obtain Driver's license information from the scanning results.

Back to ["Getting started" guide](https://github.com/BlinkID/blinkid-ios/wiki/Getting-started-in-Swift).

### Initializing the scanning of UK driver's licenses

Below is the sample source code which initializes the scanning for UK driver's licenses.

```swift
// 3. ************* Setup Scan Settings **************/

// To specify we want to perform UKDL (UK Driving license) recognition, initialize the UKDL recognizer settings
let ukdlRecognizerSettings : PPUkdlRecognizerSettings = PPUkdlRecognizerSettings()

// Add UKDL Recognizer setting to a list of used recognizer settings
settings.scanSettings.addRecognizerSettings(ukdlRecognizerSettings)
```

### Retrieving results

By default, `scanningViewController:didOutputResults:` callback returns results as a `PPRecognizerResults` object. When the instance of this result is of type `PPUkdlRecognizerResult`, this means we got the result of UKDL scanning and parsing.

Below is the sample source code which demonstrates how to collect results of UKDL scanning.

```swift
func scanningViewController(scanningViewController: UIViewController!, didOutputResults results: [AnyObject]!) {

    let scanController : PPScanningViewController = scanningViewController as! PPScanningViewController

    // Here you process scanning results. Scanning results are given in the array of PPRecognizerResult objects.

    // first, pause scanning until we process all the results
    scanController.pauseScanning()


    // Collect data from the result
    for result in results {
        if(result.isKindOfClass(PPUkdlRecognizerResult)) {

            // Cast result to PPUkdlRecognizerResult
            let usdlResult : PPUsdlRecognizerResult = result as! PPUsdlRecognizerResult

            // Fields of the driver's license can be obtained by using methods defined in PPUkdlRecognizerResult.h header file

            // for First name, use ownerFirstName method
            print("First name: %@\n",ukdlResult.ownerFirstName())

            // for Last name, use ownerLastName method
            print("Last names: %@\n",ukdlResult.ownerLastName())

            // for Address, use ownerAdress method
            print("Address: %@\n",ukdlResult.ownerAdress())

            // for Birth data, use ownerBirthData method
            print("Birth data: %@\n",ukdlResult.ownerBirthData())

            // for Document issue date, use documentIssueDate method
            print("Document issue date: %@\n",ukdlResult.documentIssueDate())

            // for Document exipiry date, use documentExpiryDate method
            print("Document expiry date: %@\n",ukdlResult.documentExpiryDate())

            // for Driver number, use driverNumber method
            print("Driver number: %@\n",ukdlResult.driverNumber())
      }
    }

    // either resume scanning, or dismiss Scanning View controller
    // scanningViewController.resumeScanningAndResetState(true)
    scanningViewController.dismissViewControllerAnimated(true, completion:nil)
}
```