### Permissions
* http://stackoverflow.com/questions/3476600/why-are-these-permissions-being-refused?answertab=votes#tab-top
* http://rupertrawnsley.blogspot.ru/2011/11/android-permissions-protection-levels.html
* http://stackoverflow.com/questions/19303633/android-permission-change-component-enabled-state
* http://developer.android.com/reference/android/content/pm/PermissionInfo.html
* http://stackoverflow.com/questions/14887948/android-create-new-system-permission-in-through-aosp-source-code/14887969#14887969
* http://stackoverflow.com/questions/13515197/android-permissions-protection-levels-18-and-50
* http://stackoverflow.com/questions/14348066/systemorsignature-protection-level
* http://stackoverflow.com/questions/5688352/signatureorsystem-permissions-on-custom-rom
* http://stackoverflow.com/questions/8130677/troubles-installing-programmatically-an-app-with-install-packages-permission-fro
* http://stackoverflow.com/questions/29138454/give-android-applciation-apk-file-root-access

Only apks in /system/priv-app can use "system"-level permissions. Prior to Kitkat, all apks on the system partition could use those permissions.

* [How To Install Any App As A System App On Android ](http://www.addictivetips.com/mobile/how-to-install-any-app-as-system-app-on-android/)

### kill process

* http://stackoverflow.com/questions/7502340/how-do-task-killers-work
* http://stackoverflow.com/questions/12036895/kill-another-application-in-android

Android permissions basicly are separated to four security level groups:
- **Regular**
- **Dangerous**

Permissions in the first two groups can be granted to any application.

- **System or Signed** 

to request these permissions, app have to be located in `/system/priv-app`.  In order to place app to /system/priv-app  folder, device have to be rooted  ([Root samsung galaxy s4 5.0.1](https://www.youtube.com/watch?v=5UQp9Mk05s0)). [How to place app to system folder](http://www.addictivetips.com/mobile/how-to-install-any-app-as-system-app-on-android/) 

- **Signed**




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
