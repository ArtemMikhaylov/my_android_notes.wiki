**Page navigation**
* [Testing](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Tests,-Crash-reports,-debug,-analytics#testing)
* [Crash Reports](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Tests,-Crash-reports,-debug,-analytics#crash-reports)
* [Battery Usage](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Tests,-Crash-reports,-debug,-analytics#battery-usage)

**References**
* [Разработка быстрых мобильных приложений на Android.](http://habrahabr.ru/company/edison/blog/271761/) Must have read
* 

### Debugging
* [Debugging with Android Studio](https://developer.android.com/sdk/installing/studio-debug.html)
* https://github.com/pedrovgs/AndroidWiFiADB Debug through wi-fi

### DDMS
* [Выжимаем максимум из DDMS](http://habrahabr.ru/post/222199/)
* [Можно что-то черпнуть про dump кучи c помощью ddms и mat](http://habrahabr.ru/post/116163/)

**Note Отличия LogCat Studio/DDMS** 
* В DDMS более читабельно, за счет разделения по столбикам
* Но в студии можно увидеть более подробную информацию об ошибки, + ссылки идут прямо в код

**Status Native** для потока, означает что выполняется обработка пользовательского кода (т.е. который мы написали)

**Если GC (Garbage Collector) Thread** использует слишком много процессорного времени, то это повод забеспокоится, возможно где-то создается много мусора

**Note практика профайлинга** Нас интересуют прежде всего 2 столбика:
*  1)время Incl (здесь смотрим наши методы, и заходя в них, уже смотрим что конкретно там ест память) 
*  2) Сall/Recurse (кол-во вызовов метода) (можно посмотреть наприм как часто вызывался Garbage Collector, если вызывался слишком часто, то мб нужно меньше создавать объектов, и больше переиспользовать)

### Testing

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


### Testing services
* [TestObject](https://testobject.com/pricing) like 150+ android devices. Manual Testing - starts with $100/month. Automated Testing (Generate Quality Reports and run Robotium, Espresso and Appium tests.) - starts with $200/month.
* [Perfecto](http://www.perfectomobile.com/) Free trial.
* [Keynote ](http://www.keynote.com/) Free trial.
* [Testdroid](http://testdroid.com/products/testdroid-cloud) Free trial. Free demo. $50/month (5 hours)
* [Monkop](http://www.monkop.com/) Free trial
* [saucelabs](https://saucelabs.com/mobile/android-testing/android-testing-on-devices) smth like above. Free trial.
* [Samsung test lab](http://developer.samsung.com/remotetestlab/rtlDeviceList.action) manual remote testing on real samsung devices. Free for memebers samsung developers

* [Google Cloud Test Lab ](https://developers.google.com/cloud-test-lab/?hl=en) now in beta. 20 top devices free for Google Play account. You need an active google developers billing account (payments only for real usage of services (cloud test lab for 20 devices are free)). 


### Crash Reports

* [SplunkMint (бывший BugSence)](http://www.splunk.com/en_us/products/splunk-mint.html)  

* [Crashlytics ](https://try.crashlytics.com/)
* http://try.crashlytics.com/sdk-android/
* https://docs.fabric.io/android/crashlytics/introduction.html
* [Выключаем Crashlytics через gradle для debug версии (хорошое решение в комментах)](http://habrahabr.ru/company/redmadrobot/blog/271269/#Crashlytics)

### Battery Usage
* [Профилирование Android-приложений на потребление аккумулятора](http://habrahabr.ru/company/mailru/blog/263413/)
* [Battery Historian is a tool to analyze battery consumers using Android "bugreport" files.](https://github.com/google/battery-historian)
* [Как выявить виновника быстрой разрядки батареи в Android](http://4pda.ru/2015/01/22/198017/)