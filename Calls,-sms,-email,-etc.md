* [Делаем собственную индикацию о входящем звонке](http://habrahabr.ru/company/skbkontur/blog/243063/)

При звонке возможна реализация, когда по нажатию открывается звонилка, и туда вставляется номер, но звонок 
только по воле юзера. И тогда это не требует отпугивающих разрешений. [stackoverflow](http://stackoverflow.com/questions/16236504/no-activity-found-to-handle-intent-with-action-dial)

```xml
android:autoLink="phone" //если телефон в разметке, то достаточно прописать атрибут для TextView
```

```java
private void startDialActivity(String phone){
    Intent intent = new Intent(Intent.ACTION_DIAL);
    intent.setData(Uri.parse("tel:"+phone));
    startActivity(intent);
}
```
also is good to check is telephony supported on device
```java
private boolean isTelephonyEnabled(){
    TelephonyManager tm = (TelephonyManager)getSystemService(TELEPHONY_SERVICE);
    return tm != null && tm.getSimState()==TelephonyManager.SIM_STATE_READY
}
```

Если же сразу осуществлять звонок, то
```xml
 <uses-permission android:name="android.permission.CALL_PHONE"/> 
```
```java
Intent callIntent = new Intent(Intent.ACTION_CALL);
callIntent.setData(Uri.parse("tel:123456789"));
startActivity(callIntent);
```
### Email
to make email clickable in TextView and open mail client
```xml
android:autoLink="email"
```

