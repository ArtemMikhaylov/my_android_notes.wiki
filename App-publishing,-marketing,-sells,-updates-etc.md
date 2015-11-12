* [Finding Success on Google Play](https://developer.android.com/distribute/googleplay/guide.html)
* [Документ с информацией о мобильных издателях и возможностях самиздата ](http://habrahabr.ru/post/244275/)
* [Google: рекомендации для приложений в Google Play](http://habrahabr.ru/company/google/blog/243257/)
* [Борьба за души игроков или как я пытался выйти на мобильный рынок](http://habrahabr.ru/post/246805/)
* [Первый месяц раскрутки бесплатного неигрового приложения: грабли, шишки, удачи, выводы](http://habrahabr.ru/post/246575/)

* [Install and Uninstall Android applications with PackageInstaller](http://android.amberfog.com/?p=98)

https://support.google.com/googleplay/android-developer/answer/113476?hl=ru

### Screenshots

1. Run app from android studio (not debug, just run)
2. Click Screen Capture icon in left side of bottom panel, add frame, etc
3. To resize img, http://www.simpleimageresizer.com/  (I did 65% smaller for brainstorage with galaxy s4) 

### Screen Record

1. Run app from android studio (not debug, just run)
2. Click Screen Record icon in left side of bottom panel

ATTENTION!!! : Android Studio is just running screenrecord, which wasn't part of Android until the 4.4 release

### Update app without market
* [Автоматическое обновление приложений не из Google Play. Как?](http://toster.ru/q/31957)
* [Pushlink  (auto installation service  $)](https://www.pushlink.com/)
* [Stackoverflow  update app silent through unix cmd](http://stackoverflow.com/questions/14982174/self-updating-app/15085540#15085540)
* [Stackoverflow,  through unix cmd 2](http://stackoverflow.com/questions/18583563/android-app-update-automatic-and-silently)

Test with [dropbox](https://www.dropbox.com/ru/help/201)

**1) app will be updated through standard dialog with user** (диалог сначала спрашивает у пользователя, желает ли он обновить приложение (показывает так же список доп разрешений, если есть),  если да, то после обновления юзер может нажать либо "отрыть"-приложение откроется  либо "done"-приложение не откроется.
```java
Intent intent = new Intent(Intent.ACTION_VIEW);
intent.setDataAndType(Uri.fromFile(file), "application/vnd.android.package-archive");
intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
startActivity(intent);
```
be aware that by default INSTALL_NON_MARKET_APPS option is disabled. You may want to check this option and show user friendly dialog before trying to install the app:
```java
int result = Settings.Secure.getInt(getContentResolver(), Settings.Secure.INSTALL_NON_MARKET_APPS, 0);
if (result == 0) {
    // show some dialog here
    // ...
    // and may be show application settings dialog manually
    Intent intent = new Intent();
    intent.setAction(Settings.ACTION_APPLICATION_SETTINGS);
    startActivity(intent);
}
```
**2) Update without interaction with user** (only rooted devices)
```java
try {
    Runtime.getRuntime().exec(new String[]{"su", "-c", "pm install -r" + " " + file.toString()});
} catch (IOException e) {
    Log.e(LOG_TAG, e.toString());
}
```
**Note:** some apps like SuperSu might prompt about system permission before every update, to avoid it, see to settings of those apps, or delete them. 

After update app will not be restarted, it will be closed. And it seems like only way to open it without user interaction is using separate apk (some MyAppUpdater.apk).  (http://stackoverflow.com/a/25922259/3165400)

Simply add reciever to app and catch all events related to package doesn't work. (at least if file doesn't save in system folder. I didn't try to save it to system folder and rewrite system apk)

Links about update and restart app silently


//TODO try to restart app
* http://stackoverflow.com/questions/10728016/android-restart-application-after-update-action-package-replaced
* http://stackoverflow.com/questions/16231937/how-to-upgrade-app-in-system-app
* http://stackoverflow.com/questions/8531926/how-to-start-a-service-when-apk-is-installed-for-the-first-time
* http://stackoverflow.com/questions/2127044/how-to-start-android-service-on-installation
* http://stackoverflow.com/questions/10587441/how-do-you-get-an-android-app-to-automatically-run-after-download-and-installati
* TODO try to place apk to system/app
* TODO try SHH
* https://toster.ru/q/6601
* http://stackoverflow.com/questions/4879208/android-ssh-example-code
* http://stackoverflow.com/questions/10159241/using-ssh-programmatically-android
* TODO try adb
* http://stackoverflow.com/questions/13381828/is-it-possible-to-execute-adb-commands-through-my-android-app
* http://stackoverflow.com/questions/3350283/any-way-to-run-shell-commands-on-android-programmatically
* Start app after installation
* http://stackoverflow.com/questions/8531926/how-to-start-a-service-when-apk-is-installed-for-the-first-time
* http://stackoverflow.com/questions/2127044/how-to-start-android-service-on-installation
* http://stackoverflow.com/questions/10587441/how-do-you-get-an-android-app-to-automatically-run-after-download-and-installati
* https://groups.google.com/forum/#!topic/android-developers/us4bMvyfHHI

* Also hide/unhide icon http://stackoverflow.com/questions/19114439/android-hide-unhide-app-icon-programmatically

### Marketing

Рост приложения.

Он чрезвычайно зависит от локализации метаданных в Google Play и локализации цены на приложение. Рекомендуется избегать автоматической конвертации и выставлять цену без десятичного разделителя. Также появилась возможность выставлять цену на приложение меньше 1$, но пока что в режиме бета-тестирования и только в Индии.
Рекомендуется использовать подписки как средство монетизации приложения.