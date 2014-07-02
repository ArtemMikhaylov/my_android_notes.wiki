### Links
* [startandroid service](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/157-urok-92-service-prostoj-primer.html)
* [Klimov Broadcast ](http://developer.alexanderklimov.ru/android/theory/broadcast.php)

Cервис – это некая задача, которая работает в фоне и не использует UI.

Cервис может понадобиться, чтобы ваша задача продолжала работать, даже когда приложение закрыто.

### Broadcast

В некоторых случаях система начинает рассылать специальные сообщения (Низкий заряд батареи, сетевые подключения, входящие звонки или SMS,  Установка нового приложения). И любая программа, оборудованная специальным приёмником, может поймать это сообщение. 

некоторые из встроенных действий, представленных как константы в классе Intent:
http://developer.android.com/reference/android/content/Intent.html

* `ACTION_BOOT_COMPLETED` — передается один раз, когда устройство завершило свою загрузку. Требует разрешения RECEIVE_BOOT_COMPLETED;
* `ACTION_CAMERA_BUTTON` — передается при нажатии пользователем клавиши Camera;
* `ACTION_DATE_CHANGED` И `ACTION_TIME_CHANGED` - запускаются при изменении даты или времени на устройстве вручную пользователем;
* `ACTION_SCREEN_OFF` и `ACTiON_SCREEN_ON` — передаются, когда экран выключается или включается;
* `ACTION_TIMEZONE_CHANGED` — передается при изменении текущего часового пояса

Есть два основных класса сообщений для BroadcastReceiver'a
* 1 (Normal broadcasts) — посылаемые вызовом метода `context.sendBroadcast()` и являющиеся полностью асинхронными. Все получатели сообщения выполняются в неопределённом порядке, часто в одно и то же время. Это более эффективно, но означает, что получатели не могут использовать результат или прервать сообщение;

* 2 порядковые сообщения о намерениях (Ordered broadcasts), которые посылаются методом `Context.sendOrderedBroadcast()`. Эти сообщения посылаются одному получателю за один раз. Поскольку каждое полученное сообщение проходит по приемникам по очереди, любой может в случае необходимости полностью прервать сообщение, чтобы его не успели передать другим приёмникам. Приёмниками сообщений можно управлять с помощью атрибута `android:priority` фильтра сообщений; приёмники сообщений, имеющие одинаковый приоритет, будут выполнены в произвольном порядке.

Вы можете или динамически зарегистрировать экземпляр класса `BroadcastReceiver` с помощью метода `Context.registerReceiver()`, или статически создать его в элементе `<receiver>` в файле манифеста приложения.

отправка сообщения в broadcast
```java
Intent intent = new Intent("ru.alexanderklimov.media.PLAYER"); 
intent.putExtra(TYPE, ID_ACTION_PLAY); 
sendBroadcast(intent); 
```

Регистрация receiver'a в  manifest'e.  Receiver будет принимать сообщения с intent'ом по intent-filtr'у
```java
<application 
    <receiver android:name=".PlayerReceiver"> 
        <intent-fiiter> 
            <action android:name="ru.alexanderklimov.media.PLAYER" /> 
        </intent-filter> 
    </receiver> 
</application> 
```
Если регистрация была сделана через манифест, приложение не обязано работать, чтобы ваш приёмник среагировал на трансляцию намерения.

```java
public class MyReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
```
 Можно зарегистрировать широковещательный приёмник не через манифест, а программно. Приёмник, зарегистрированный таким способом, будет отвечать на поступающие намерения только в том случае, если компонент приложения, которому он принадлежит, выполняется в этот момент.
```java
TimeBroadcastReceiver timeBroadCastReceiver = new TimeBroadcastReceiver();
//сообщение будет посылаться каждую минуту из за ("android.intent.action.TIME_TICK"), хз
registerReceiver(timeBroadCastReceiver, new IntentFilter("android.intent.action.TIME_TICK"));
```
Для отмены регистрации используется метод unregisterReceiver() в контексте приложения
```java
unregisterReceiver(receiver);
```
Если важно, чтобы приёмники принимали намерения в определённом порядке(приемники в порядке, не сообщения) или могли влиять на транслируемое намерение, можно использовать метод `sendOrderedBroadcast`():
```java
String requiredPermission = "ru.alexanderklimov.MY_BROADCAST_PERMISSION";
sendOrderedBroadcast(intent, requiredPermission);
```
ваше намерение дойдёт до всех зарегистрированных приёмников, обладающих необходимым доступом (если он был указан), в порядке их приоритета. Приоритет задаётся с помощью атрибута `android:priority` внутри узла фильтра намерений в манифесте. Чем больше значение, тем выше приоритет.

**Автостарт Activity или Service при загрузке (перезагрузке) девайса**

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<receiver android:enabled="true" android:name=".BootReceiver"
        android:permission="android.permission.RECEIVE_BOOT_COMPLETED">

        <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <category android:name="android.intent.category.DEFAULT" />
        </intent-filter>
</receiver>
```
```java
public class BootReceiver extends BroadcastReceiver {
    Context mContext;
    private final String BOOT_ACTION = "android.intent.action.BOOT_COMPLETED";

    @Override
    public void onReceive(Context context, Intent intent) {
        mContext = context;
        String action = intent.getAction();
        if (action.equalsIgnoreCase(BOOT_ACTION)) {
            // здесь ваш код
            // например, запускаем уведомление
            Intent intent = new Intent(context, ru.alexanderklimov.NotifyService.NotifyService.class);
            context.startService(intent);
            // в общем виде
            //для Activity 
            Intent activivtyIntent = new Intent(context, MyActivity.class);  
            ativivtyIntent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            context.startActivity(activivtyIntent);  
              
            //для Service
            Intent serviceIntent = new Intent(context, MyService.class);
            context.startService(serviceIntent);
        }
    }
}
```