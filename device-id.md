http://stackoverflow.com/questions/2785485/is-there-a-unique-android-device-id/2853253#2853253

see last updated answer


Galaxy s4 test
```java
((TelephonyManager) context.getSystemService(Context.TELEPHONY_SERVICE)).getDeviceId() //= 357138050807822
android.os.Build.SERIAL // 4d00c116008730b7
Settings.Secure.getString(context.getContentResolver(), Settings.Secure.ANDROID_ID) //= 169c50a3b097bbdd
```

[**Identifying App Installations**](http://android-developers.blogspot.ru/2011/03/identifying-app-installations.html)