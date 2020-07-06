# Release Notes
More for myself to remind me what the hell to do

## General
* Replace `-SNAPSHOT` from `build.gradle` with `.0` or a patch release if needed
* Create signed packages
  * In Android Studio:
  * Build -> Generate Signed Bundle/APK
  * Select `Android App Bundle`
  * Next Through options
  * Select debug and release
  * Select both Signature Versions
  * Click Finish
  * Copy out aab file
  * Repeat for APK

## GitHub
* Checkout and pull latest Master
* Create `release/[VERSION]` branch
* Add in updated `build.gradle` file
* Push up the release branch with updated version
* Create [new release](https://github.com/msaperst/beerfit/releases/new)
* Add a tag matching the version in the build.gradle
* Select the release branch
* Add some release notes
* Add all of the APKs and AABs
* Publish it

## Google Play
TBD