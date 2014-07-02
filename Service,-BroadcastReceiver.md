### Links
* [startandroid service](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/157-urok-92-service-prostoj-primer.html)
* [Klimov Broadcast ](http://developer.alexanderklimov.ru/android/theory/broadcast.php)

Cервис – это некая задача, которая работает в фоне и не использует UI.

Cервис может понадобиться, чтобы ваша задача продолжала работать, даже когда приложение закрыто.

### Broadcast

В некоторых случаях система начинает рассылать специальные сообщения (Низкий заряд батареи, сетевые подключения, входящие звонки или SMS,  Установка нового приложения). И любая программа, оборудованная специальным приёмником, может поймать это сообщение.

некоторые из встроенных действий, представленных как константы в классе Intent, которые используются для того, чтобы проследить изменения состояния устройства:

* `ACTION_BOOT_COMPLETED` — передается один раз, когда устройство завершило свою загрузку. Требует разрешения RECEIVE_BOOT_COMPLETED;
* `ACTION_CAMERA_BUTTON` — передается при нажатии пользователем клавиши Camera;
* `ACTION_DATE_CHANGED` И `ACTION_TIME_CHANGED` - запускаются при изменении даты или времени на устройстве вручную пользователем;
* `ACTION_SCREEN_OFF` и `ACTiON_SCREEN_ON` — передаются, когда экран выключается или включается;
* `ACTION_TIMEZONE_CHANGED` — передается при изменении текущего часового пояса

Есть два основных класса сообщений для BroadcastReceiver'a
* 1 (Normal broadcasts) — посылаемые вызовом метода `context.sendBroadcast()` и являющиеся полностью асинхронными. Все получатели сообщения выполняются в неопределённом порядке, часто в одно и то же время. Это более эффективно, но означает, что получатели не могут использовать результат или прервать сообщение;

* 2 порядковые сообщения о намерениях (Ordered broadcasts), которые посылаются методом `Context.sendOrderedBroadcast()`. Эти сообщения посылаются одному получателю за один раз. Поскольку каждое полученное сообщение выполняется по очереди, он может в случае необходимости полностью прервать сообщение, чтобы его не успели передать другим приёмникам. Приёмниками сообщений можно управлять с помощью атрибута `android:priority` фильтра сообщений; приёмники сообщений, имеющие одинаковый приоритет, будут выполнены в произвольном порядке.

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

В коде программы можете написать приблизительно такой код (обычно используют метод onResume()):
```java
IntentFilter filter = new IntentFilter(NEW_CAT_DETECTED);
//че за бред ниже хз
CatDetectedBroadcastReceiver receiver = new CatDetectedBroadcastReceiver(receiver, filter);
```
Для отмены регистрации используется метод unregisterReceiver() в контексте приложения, передавая ему в качестве параметра экземпляр широковещательного приёмника (обычно в методе onPause()):
```java
unregisterReceiver(receiver);
```
Если важно, чтобы приёмники принимали намерения в определённом порядке(приемники в порядке, не сообщения) или могли влиять на транслируемое намерение, можно использовать метод `sendOrderedBroadcast`():
```java
String requiredPermission = "ru.alexanderklimov.MY_BROADCAST_PERMISSION";
sendOrderedBroadcast(intent, requiredPermission);
```
ваше намерение дойдёт до всех зарегистрированных приёмников, обладающих необходимым доступом (если он был указан), в порядке их приоритета. Приоритет задаётся с помощью атрибута `android:priority` внутри узла фильтра намерений в манифесте. Чем больше значение, тем выше приоритет.