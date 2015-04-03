Galaxy s4 test
```java
((TelephonyManager) context.getSystemService(Context.TELEPHONY_SERVICE)).getDeviceId() //= 357138050807822
android.os.Build.SERIAL // 4d00c116008730b7
Settings.Secure.getString(context.getContentResolver(), Settings.Secure.ANDROID_ID) //= 169c50a3b097bbdd
```