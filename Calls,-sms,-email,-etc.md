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
### Choose email from contacts
* http://stackoverflow.com/a/10599630/3165400 - With this approach we get no all email contacts in the list (but we can find them by starting search type) and a lot of contacts wich don't have email. 
 
* http://stackoverflow.com/a/18401101/3165400  - seems like it include all email contacts at once, and also choose list adapted for choosing email (email is shown under contact name in item). Contacts only with email shown. But for example on my galaxy s4 it takes about 10 - 15 seconds of no response performance while a contacts app loading list of email contacts (previous approach has no such a problem). Though on my galaxy s3 it loads at once. Also this approach gives us a lot of contacts wich we can't even recognize, some e-mail you sent a letter some time from your Gmail client, etc. So to me firat approach is better, but it depends on use case of course. 

You may also consider to create your own inApp activity with list of contacts. And get contact by yourself. See how to do it here:
* http://stackoverflow.com/questions/10117049/get-only-email-address-from-contact-list-android
* http://stackoverflow.com/questions/12109391/getting-name-and-email-from-contact-list-is-very-slow