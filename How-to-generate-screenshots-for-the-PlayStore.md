## Description

Configuration is set in openfoodfacts.github.scrachx.openfood.test.ScreenshotParametersProvider

To generate screenshots, possible to launch:
- TakeScreenshotIncompleteProductsTest
- TakeScreenshotMainActivityTest
- TakeScreenshotShowProductsTest

**Warn: see app\build.gradle to change the testBuildType: screenshot should selected (uncomment lines)**

![image](https://user-images.githubusercontent.com/47569605/56226155-fa192180-6072-11e9-8c46-9576caf3b196.png)


It's possible to generate all screenshot with:
`gradlew connectedOffScreenshotsAndroidTest --stacktrace --info -PtestBuildType=screenshots`

Screenshots are generated in the Phone "Pictures" folder:
![image](https://user-images.githubusercontent.com/47569605/56225967-9858b780-6072-11e9-86b1-2a5cc93eb31d.png)

Example for Brazil:
![image](https://user-images.githubusercontent.com/47569605/56225986-a0b0f280-6072-11e9-823c-d1c1700c1275.png)
