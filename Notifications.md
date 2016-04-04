* [Android Developer, Notifications](http://developer.android.com/guide/topics/ui/notifiers/notifications.html)
* [StartAndroid скорее всего устаревшая инфа, но кое что почерпнуть можно](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/164-urok-99-service-uvedomlenija-notifications.html)
* [new features sdk 23+](http://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0.html#notifications)

You can also add buttons to the notification that perform additional actions such as snoozing an alarm or responding immediately to a text message; this feature is available as of Android 4.1.

Android 4.1 supports expandable notifications. In addition to normal notification view it is possible to define a big view which gets shown when notification is expanded. There are three styles to be used with the big view: big picture style, big text style, Inbox style. 


```java
private void sendNotification(String msg) {
        mNotificationManager = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);

        Intent targetIntent = new Intent(this, PostActivity.class);
        targetIntent.putExtra("postId", 1066);
        targetIntent.putExtra("postName", msg);

        Intent parentIntent = new Intent(this, MainActivity.class);

        //если флаг ноль (дефолт), то в активити екстра данные почему то вообще не приходят.
        //если FLAG_UPDATE_CURRENT с ним не работает stackBuilder почему то (как минимум на api21)
        //поэтому использую FLAG_ONE_SHOT

        //Если нужно вызвать еденичное активити (без тэск бэк стэка)
//        PendingIntent contentIntent = PendingIntent.getActivity(this, 0, intent, PendingIntent.FLAG_ONE_SHOT);

        //задаем taskStack для pendingIntent'a (в каждый intent можно добавить extra данные)
        TaskStackBuilder stackBuilder = TaskStackBuilder.create(this);
        stackBuilder.addNextIntent(parentIntent);
        stackBuilder.addNextIntent(targetIntent);
        PendingIntent contentIntent = stackBuilder.getPendingIntent(0, PendingIntent.FLAG_ONE_SHOT);

        //в LG L 70 (api == 19) слишком большая картинка не ужимается до конца.
        // Но возможно это не существенно. Т.к. там должно быть обычно фото
        Bitmap notificationLargeIconBitmap = BitmapFactory.decodeResource(
                getResources(), R.drawable.launcher);

        //по дефолту, если notification_id идентичный, то новая нотификация заменяет старую
        NotificationCompat.Builder mBuilder =
                new NotificationCompat.Builder(this)
                        .setSmallIcon(R.drawable.ic_launcher) //обязательный атрибут
                        //color of circle bkgr of small icon
                        .setColor(getResources().getColor(R.color.drawer_header_bkgr))
                        //если устанавливаем largeIcon, то small icon помещается в правый нижний угол largeIcon
                        .setLargeIcon(notificationLargeIconBitmap)
                        .setContentTitle(getResources().getString(R.string.app_name))
                        .setContentText(msg)
                        //BigTextStyle - expended notification with text
                        .setStyle(new NotificationCompat.BigTextStyle()
                                .bigText(msg))
                        .setAutoCancel(true);  //remove notification on click

        mBuilder.setContentIntent(contentIntent);
        mNotificationManager.notify(NOTIFICATION_ID, mBuilder.build());
    }
```


InboxStyle
```java
String[] events = new String[6];
// Sets a title for the Inbox in expanded layout
inboxStyle.setBigContentTitle("Event tracker details:");
...
// Moves events into the expanded layout
for (int i=0; i < events.length; i++) {

    inboxStyle.addLine(events[i]);
}
// Moves the expanded layout object into the notification object.
mBuilder.setStyle(inBoxStyle);
```

**To bring all app to front (not specific Activity)**
* http://stackoverflow.com/questions/5502427/resume-application-and-stack-from-notification
```java
final Intent notificationIntent = new Intent(context, MainActivity.class);
notificationIntent.setAction(Intent.ACTION_MAIN);
notificationIntent.addCategory(Intent.CATEGORY_LAUNCHER);
```
* Other solution: http://stackoverflow.com/questions/6575730/notification-to-restore-a-task-rather-than-a-specific-activity



### TaskStackBuilding