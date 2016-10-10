**Links**
* [Боремся со Status 7. Как работает механизм OTA-обновлений и почему он дает сбои](http://habrahabr.ru/company/xakep/blog/260379/)
* [List of permissions](https://gist.github.com/Arinerron/1bcaadc7b1cbeae77de0263f4e15156f)

**Page navigation**
* [Get permission security level programmatically](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes#get-permission-security-level-programmatically)
* [kill process](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes,-adb,-shell#kill-process)
* [Emulate killing app by system on low memory](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes#emulate-killing-app-by-system-on-low-memory)
* [Other notes](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes#other-notes)
* [More references](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes#more-references)
* [Rooting](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes#root)
* [Device owner app](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Permissions,-root,-processes,-adb,-shell#device-owner)
* [Взаимодейтсвие Java и Shell-скриптов в Android ](http://habrahabr.ru/post/264135/)

To get process id
```java
int pid = android.os.Process.myPid();
```

### Permissions

Android permissions basicly are separated to four security level groups:
- [Normal Permissions](https://developer.android.com/guide/topics/security/normal-permissions.html)
- [Dangerous permissions](https://developer.android.com/guide/topics/security/permissions.html#normal-dangerous)
(Since api 23, we have to check and require dangerous permissions during runtime.)

Permissions in the first two groups can be granted to any application.

- **System or Signed** 

to request these permissions, app have to be located in `/system/priv-app`.  In order to place app to /system/priv-app  folder, device has to be rooted  ([Root samsung galaxy s4 5.0.1](https://www.youtube.com/watch?v=5UQp9Mk05s0)). [How to place app to system folder](http://www.addictivetips.com/mobile/how-to-install-any-app-as-system-app-on-android/) 

- **Signed**

which are signed with the "platform key", i.e. the same key that was used to sign the firmware. 
Some firmware has open platform key.


### Runtime permissions 
sdk 23+
* [Android Developers: Requesting Permissions at Run Time](https://developer.android.com/intl/ru/training/permissions/requesting.html)
 
Итак, последовательность наших шагов:
* Описать только PROTECTION_NORMAL запросы в manifest (Пользователь их все подтвердит при установке)
* Когда приложению нужен доступ к одному или нескольким разрешениям из группы опасных, проверить, нет ли разрешения
* Если разрешения нет — запросить
* Если разрешения не будет — объяснить, на что это повлияет
* Если разрешение получено — продолжить работу

в manifest нужно описывать все permissions, а не только из normal категории. Отличие в том, что для normal, разрешения система выдаст автоматически, а для остальных нужно будет воспользоваться новой схемой запроса разрешений в коде. Очевидно, что в manifest запросы пригодятся системе и для обратной совместимости.

[exemple of getting runtime permission](https://github.com/nekdenis/Permissions_sample/blob/master/app/src/main/java/nekdenis/github/com/permissions_sample/MapsActivity2.java)

[https://inthecheesefactory.com/blog/things-you-need-to-know-about-android-m-permission-developer-edition/en](https://inthecheesefactory.com/blog/things-you-need-to-know-about-android-m-permission-developer-edition/en)

"If any permission in a Permission Group is granted. Another permission in the same group will be automatically granted as well. In this case, once WRITE_CONTACTS is granted, application will also grant READ_CONTACTS and GET_ACCOUNTS."

There's also useful method `boolean ActivityCompat.shouldShowRequestPermissionRationale()`, я не вижу никакого смысла в этом методе, но у него полезный коммент 
```java
     * For example, if you write a camera app, requesting the camera permission
     * would be expected by the user and no rationale for why it is requested is
     * needed. If however, the app needs location for tagging photos then a non-tech
     * savvy user may wonder how location is related to taking photos. In this case
     * you may choose to show UI with rationale of requesting this permission.
```
короче, если проверяем, и разрешения нет, далее проверяем нужно ли показывать разъясняющий диалог (зачем эта проверка не ясно так то, если его нет, то очевидно что его нужно показывать, в этом методе вообще нет смысла). 

Also you may consider this library http://hotchemi.github.io/PermissionsDispatcher/

### Get permission security level programmatically

В документации у permission не указано, какой они имеют security level, возможно они могут отличаться от api к api, и даже от устройства к устройству ???

```java
public static void logPermissionLevel(Context context) {
        PackageInfo packageInfo = null;
        try {
            packageInfo = context.getPackageManager().getPackageInfo("android", PackageManager.GET_PERMISSIONS);
            if (packageInfo.permissions != null) {
                // For each defined permission
                for (PermissionInfo permission : packageInfo.permissions) {
                    // Dump permission info
                    if(permission.name.contains("CHANGE_COMPONENT_ENABLED_STATE")) {
                        String protectionLevel;
                        switch(permission.protectionLevel) {
                            case PermissionInfo.PROTECTION_NORMAL : protectionLevel = "normal"; break;
                            case PermissionInfo.PROTECTION_DANGEROUS : protectionLevel = "dangerous"; break;
                            case PermissionInfo.PROTECTION_SIGNATURE : protectionLevel = "signature"; break;
                            case PermissionInfo.PROTECTION_SIGNATURE_OR_SYSTEM : protectionLevel = "signatureOrSystem"; break;
                            case PermissionInfo.PROTECTION_FLAG_APPOP: protectionLevel = "FLAG_APPOP"; break;
                            case PermissionInfo.PROTECTION_FLAG_DEVELOPMENT: protectionLevel = "PROTECTION_FLAG_DEVELOPMENT"; break;
                            case PermissionInfo.PROTECTION_FLAG_SYSTEM: protectionLevel = "FLAG_SYSTEM"; break;
                            case PermissionInfo.PROTECTION_MASK_BASE: protectionLevel = "MASK_BASE"; break;
                            case PermissionInfo.PROTECTION_MASK_FLAGS: protectionLevel = "MASK_FLAGS"; break;
                            default : protectionLevel = "<unknown> " + permission.protectionLevel; break;
                        }
                        Log.d("myLogs PermissionCheck", permission.name + " " + protectionLevel);
                    }
                }
            }
        } catch (PackageManager.NameNotFoundException e) {
            Log.e(LOG_TAG, e.toString());
            e.printStackTrace();
        }
    }
```

[permissions-protection-levels-18-and-50](http://stackoverflow.com/questions/13515197/android-permissions-protection-levels-18-and-50)

18(0x10 | 0x2)   -  signature/system permission

### kill process

**Option 1**
* http://stackoverflow.com/questions/12036895/kill-another-application-in-android

Device has to be rooted. App has to be located in system/priv-app. 
```xml
<uses-permission android:name="android.permission.CHANGE_COMPONENT_ENABLED_STATE"/>
```
```java
try {
      getPackageManager().setApplicationEnabledSetting(THERMAL_PHOTO_APP_PACKAGE, PackageManager.COMPONENT_ENABLED_STATE_DISABLED, 0);
    } catch (Exception ex) {
            ex.printStackTrace();
    }

    try {
            getPackageManager().setApplicationEnabledSetting(THERMAL_PHOTO_APP_PACKAGE, PackageManager.COMPONENT_ENABLED_STATE_ENABLED, 0);
        } catch (Exception ex) {
            ex.printStackTrace();
        }
```
This will kill the app and make it accessible once again. Note that homescreen shortcuts disappear though.

**Two Other options** (don't sure they work)
* [http://stackoverflow.com/questions/4905743/android-how-to-gain-root-access-in-an-android-application](http://stackoverflow.com/questions/4905743/android-how-to-gain-root-access-in-an-android-application)

One of them looks smth like:
```java
        try {
            Runtime.getRuntime().exec("su -c am force-stop " + THERMAL_PHOTO_APP_PACKAGE + " - root");
        } catch (IOException e) {
            e.printStackTrace();
            Log.e(LOG_TAG, e.toString());
        }
```

### Emulate killing app by system on low memory 
http://habrahabr.ru/post/261721/

* Используя Android Stidio запустить приложение;
* Свернуть приложение нажатием кнопки «Home»;
* В Android Studio, перейти на вкладку Android, выбрать приложение и нажать кнопку «Terminate Application»; (Нажатие на нее аналогично выполнению следующего кода: `System.exit(1);`)
* Развернуть свернутое приложение.

### Other notes
* Систетемное приложение, как минимум если запускать изменения со студии, как минимум если оно использует дб и дб версия была изменина, то после перезагрузки девайса, как минимум версия базы сбросится на ту, которая была у приложения, кстановленного вручную в system папку.  Чтобы избежать этого, ножно пывысить versionCode (либо произвести ручную установку).

* If you want to update app from googlePlay, The preloaded app needs to be free (https://support.google.com/googleplay/android-developer/answer/113476?hl=en)

### More references

* http://stackoverflow.com/questions/7502340/how-do-task-killers-work
* http://stackoverflow.com/questions/3476600/why-are-these-permissions-being-refused?answertab=votes#tab-top
* http://stackoverflow.com/questions/19303633/android-permission-change-component-enabled-state
* http://developer.android.com/reference/android/content/pm/PermissionInfo.html
* http://stackoverflow.com/questions/14887948/android-create-new-system-permission-in-through-aosp-source-code/14887969#14887969
* http://stackoverflow.com/questions/14348066/systemorsignature-protection-level
* http://stackoverflow.com/questions/5688352/signatureorsystem-permissions-on-custom-rom
* http://stackoverflow.com/questions/8130677/troubles-installing-programmatically-an-app-with-install-packages-permission-fro
* http://stackoverflow.com/questions/29138454/give-android-applciation-apk-file-root-access
* http://stackoverflow.com/questions/3635101/how-to-sign-android-app-with-system-signature

### Root
* [root your lg l70 d325 dual (works for me)](http://www.youtube.com/watch?v=uyp6_pQ5A-4)
* [Root samsung galaxy s4 5.0.1 (works for me)](https://www.youtube.com/watch?v=5UQp9Mk05s0)
* [root galaxy s3 (works for me)](http://www.youtube.com/watch?v=kM4UiJHj9Us)

### Device owner
* [Реализация приложения – device owner-а под Android ](http://habrahabr.ru/post/271951/)  sdk 21+


### commands
Чтобы уничтожить своё приложение (вместе со всеми его процессами)
```groovy
adb shell am force-stop com.example.packagename
```
Если у вас несколько процессов, вы можете сначала найти PID нужного вам процесса
```groovy
adb shell ps | grep com.example.packagename
```
И потом прихлопнуть этот процесс:
```groovy
adb shell kill PID
```