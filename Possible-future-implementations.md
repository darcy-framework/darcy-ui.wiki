Right now the most valuable implementation is WebDriver, but there are other frameworks to automate UI's:

- Sikuli
- FEST-Swing
- Android via Selendroid or Appium (you could just use darcy-webdriver but it may make sense to add extension for mobile specific API's and not have to adapt WebDriver API's to mobile -- this is mainly for switching between hybrid and native contexts and other areas where the API is awkward with just WebDriver)
- iOS via iOSDriver or Appium (same as above)
- ?