* [https://developers.google.com/cloud-test-lab/?hl=en](https://developers.google.com/cloud-test-lab/?hl=en)
* [Easy Testing with Android Studio](http://www.element84.com/easy-testing-with-android-studio.html)
* http://robolectric.org/ (framework для тестов)
* [Klimov Тестирование приложений](http://developer.alexanderklimov.ru/android/theory/test.php)
* [Android Developers Testing Fundamentals](http://developer.android.com/tools/testing/testing_android.html)
* [Автоматическое тестирование Android приложений c любовью](http://habrahabr.ru/company/e-Legion/blog/244279/)
* [Автоматизация процесса разработки под Android: начало](http://habrahabr.ru/post/250011/)
* https://www.genymotion.com/#!/
* [Кофе с огурцами (Espresso + Cucumber)](http://habrahabr.ru/post/255763/)
* [Три мысли для любителей Android по мотивам I/O 2015 (testing)](http://habrahabr.ru/post/262321/)
* [Использование Intel HAXM при разработке приложений для Android Wear и TV](http://habrahabr.ru/company/intel/blog/265791/)
* [Тестирование на Android: Robolectric + Jenkins + JaСoСo](http://habrahabr.ru/company/rambler-co/blog/266837/)


**http://habrahabr.ru/post/268143/ **
```groovy
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:23.0.1'
```
Также нам добавили JUnit 4-ой версии, чтобы мы не забыли написать юнит-тесты.

Примечание: напомню, что юнит-тесты живут в директориях src\test\<package_name>, а не в src\androidTest\<package_name>. Также стоит помнить, что тесты на JUnit 4 используют аннотацию @Test взамен extends TestCase.

### Crash Reports

* [SplunkMint (бывший BugSence)](http://www.splunk.com/en_us/products/splunk-mint.html)  

* [Crashlytics ](https://try.crashlytics.com/)
* http://try.crashlytics.com/sdk-android/
* https://docs.fabric.io/android/crashlytics/introduction.html
* [Выключаем Crashlytics через gradle для debug версии (хорошое решение в комментах)](http://habrahabr.ru/company/redmadrobot/blog/271269/#Crashlytics)

### Battery Usage
* [Battery Historian is a tool to analyze battery consumers using Android "bugreport" files.](https://github.com/google/battery-historian)
