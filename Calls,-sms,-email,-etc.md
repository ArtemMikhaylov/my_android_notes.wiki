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
* http://stackoverflow.com/a/10599630/3165400 - While next approach give me about 20 emails, this one give me only one, wich I put to contact manually. This one contact belongs to group "HOME", others belong to group "OTHER". Actually at choose list all contacts, but email doesn't get for "OTHER" group.  But for some of them does, but those get found only if you will type search. 
* http://stackoverflow.com/a/18401101/3165400  - this include "OTHERS" group too, and also choose list adapted for choosing email (email is shown under contact name in item). But for example on my galaxy s4 it takes about 10 seconds of no response performance while a contacts app loading list of email contacts (previous approach has no such a problem). On my galaxy s3 it loads at once. But first approach may be better anyway, cause this one gives us a lot of contacts wich you can't even recognize, some e-mail you send a letter some time from your Gmail client, etc. But first approach content many contacts without email at all, so it's not clear wich approach is better, depends on usecase. 

You may also consider to create your own inApp activity with list of contacts. And get contact by yourself. See how to do it here:
* http://stackoverflow.com/questions/10117049/get-only-email-address-from-contact-list-android
* http://stackoverflow.com/questions/12109391/getting-name-and-email-from-contact-list-is-very-slow