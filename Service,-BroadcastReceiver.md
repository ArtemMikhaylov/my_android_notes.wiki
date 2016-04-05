**Page Navigation**
* [Broadcast](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Service,-BroadcastReceiver#broadcast)


### Service
[Android developers Services Guide](http://developer.android.com/guide/components/services.html)
* [startandroid service](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/157-urok-92-service-prostoj-primer.html)
* [Start Service of other app](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri#start-service-of-other-application)
* [onTaskRemoved, об убиении service когда юзер свайпом убивает приложение, как сделать foreground и при этом спрятать уведомление](http://habrahabr.ru/post/265159/)

Cервис – это некая задача, которая работает в фоне и не использует UI.
Cервис может понадобиться, чтобы ваша задача продолжала работать, даже когда приложение закрыто.

[регистрация service в manifest](http://developer.android.com/guide/topics/manifest/service-element.html)
```xml
<service android:name=".GCMIntentServiceNew" />
<service
    android:name=".MyService"
    android:label="Поиск задолженностей"
    android:permission="USE_AVATAR_SERVICE" >
       <intent-filter>
           <action android:name=".MyService" />
       </intent-filter>
</service>
```

Чтобы организовать работу сервиса и приложения в разных процессах, для сервиса надо прописать атрибут: `android:process=":newproc"`. Вместо newproc можно использовать свое слово. (Это например, может быть полезно, если в приложении идут какие-то тяжелые процессы, а в service нет, чтобы в случае убийства тяж процесса системой service остался жить.) 

Севису может быть прописан `intent filter`

**Triggers (lifeCycle)**
```java
public class TrackService extends Service {

    @Override
    public void onCreate() {
        super.onCreate();
       //производим начальную инициализацию
    }

    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        // срабатывает, когда сервис запущен методом startService(Intent intent) 
       // (intent можно использовать для передачи данных из Activity) 
      //startId - счетчик вызовов startService пока сервис запущен (сбрасывается после остановки сервиса методами stopService, stopSelf и пр.)
        return super.onStartCommand(intent, flags, startId);
    }

    @Override
    public void onDestroy() {
        super.onDestroy();
   //свобождаем все остающиеся ресурсы
    }

    @Override
    public void onTaskRemoved(Intent rootIntent) {
        super.onTaskRemoved(rootIntent);
        //вызывается при убивании Task'a (когда юзер свайпом убивает приложение в списке)
       //если сервер возвращает STIKY в onStartComand, то по идее должен восстановиться
       //однако !  http://habrahabr.ru/post/265159/
    }

}
```
Система может убить сервис, если ей будет не хватать памяти.
* [Android developers Servece startForeground](http://developer.android.com/reference/android/app/Service.html#startForeground(int, android.app.Notification))
Вы можете сказать системе, что ваш сервис очень важен для пользователя и его нельзя грохать при нехватке памяти. Это актуально, например, для музыкального плеера. В статус-бар при этом будет помещено уведомление.
Делается это методом `Service` `startForeground `:
```java
//На вход он принимает те же параметры, что и NotificationManager.notify – ID и Notification.
void startForeground (int id, Notification notification)
//возвращает сервису способность быть убитым системой в случае острой нехватки памяти.
//boolean param -  удалять уведомление из статус-бара или нет.
void stopForeground (boolean removeNotification)
```
Уведомление также пропадет, когда сервис будет остановлен.
[See Also Notifications](https://github.com/ArtemMikhaylov/myGuide/wiki/Notifications)

For exapmle
```java
Notification notification = new Notification(R.drawable.icon, getText(R.string.ticker_text),
        System.currentTimeMillis());
Intent notificationIntent = new Intent(this, ExampleActivity.class);
PendingIntent pendingIntent = PendingIntent.getActivity(this, 0, notificationIntent, 0);
notification.setLatestEventInfo(this, getText(R.string.notification_title),
        getText(R.string.notification_message), pendingIntent);
startForeground(ONGOING_NOTIFICATION_ID, notification);
```

 Так же в наших силах сделать так, чтобы наш сервис ожил, когда проблема с памятью будет устранена. И более того, не просто ожил, а еще и снова начал выполнять незавершенные вызовы `startService`. Для этого нужно вернуть нужную константу из `onStartComand`

`onStartCommand` возвращает одну из следующих констант:
* `START_NOT_STICKY` - сервис не будет перезапущен после того, как был убит системой. , unless there are pending intents to deliver (хз о чем).
* `START_STICKY` -  (по умолчанию) recreate the service and call `onStartCommand()`, but do not redeliver the last intent (intent will be null). unless there were pending intents to start the service, in which case, those intents are delivered. (Видимо речь идет о `PendingIntent.getSercice`, и затем откуда-нибудь `pendingIntent.send(...)` то ли речь идет, что если до этого service запускался с PendingIntent.getService, то содержание send(...) отправится заново, то ли че, хз)  This is suitable for media players (or similar services) that are not executing commands, but running indefinitely and waiting for a job. 
* `START_REDELIVER_INTENT` - сервис будет перезапущен после того, как был убит системой. Кроме этого, сервис снова получит все вызовы `startService`, которые не были завершены методом `stopSelf(startId)`. Т.е. так же будут отработаны onStartComand(), котрые получат intent'ы и флаги `START_FLAG_REDELIVERY`
`START_FLAG_RETRY`

 второй параметр `flags` метода `onStartCommand` дает нам понять, что это повторная попытка вызова `onStartCommand`. Mожет принимать значения:
* `0` - На практике я ни разу не встречал значения 0. Постоянно приходит START_FLAG_RETRY. По этому поводу я видел в инете мнение, что это реальный баг системы.
* `START_FLAG_RETRY` - во всех остальных случаях
* `START_FLAG_REDELIVERY` - Если он пришел вам в методе `onStartCommand`, значит, прошлый вызов этого метода вернул `START_REDELIVER_INTENT`, но не был завершен успешно методом `stopSelf(startId)`.

Проверка флага параметра в `onStartComand` (использование битовых операций)
```java
if ((flags&START_FLAG_REDELIVERY) == START_FLAG_REDELIVERY)
```

**Methods of Context:**
```java
//Если сервис не создан, то он создастся, вызовется метод onCreate()
//в любом случае вызовется метод onStartComand()
//если выйти из приложения, service будет продолжать работать 
ComponentName startService(new Intent(this, MyService.class)); 
//вызовется метод onDestroy, сервис уничтожится
boolean stopService(new Intent(this, MyService.class));
```
**Methods of Service to stop himself**
```java
void stopSelf();
//этот метод дает системе понять, что конкретный вызов сервиса был успешно обработан.
//Сервис останавливается, когда последний полученный (а не последний обработанный) вызов выполняет метод
// stopSelf(startId). При этом могут продолжать работать ранее полученные вызовы.
//возвращает boolean значение – остановил он сервис или нет.
boolean stopSelfResult(int startId);
```

### Check if Service is running
```java
public static synchronized boolean isMyServiceRunning(Class<?> serviceClass, Context context) {
        ActivityManager manager = (ActivityManager) context.getSystemService(Context.ACTIVITY_SERVICE);
        for (ActivityManager.RunningServiceInfo service : manager.getRunningServices(Integer.MAX_VALUE)) {
            if (serviceClass.getName().equals(service.service.getClassName())) {
                Log.d(LOG_TAG, "isMyServiceRunning: true");
                return true;
            }
        }
        Log.d(LOG_TAG, "isMyServiceRunning: false");
        return false;
}
```


### Callback from Service to Activity

* [Из service можно отправлять уведомления](https://github.com/ArtemMikhaylov/myGuide/wiki/Notifications)

**Using PendingIntent:**
* [PendingIntent использование подобно startActivityForResult но при вызове Service](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity#pendingintent)


**Using BroadcastReceiver**

* [Создаем ресивер и регистрируем его в активити, задаем ему IntentFilter](https://github.com/ArtemMikhaylov/myGuide/wiki/Service,-BroadcastReceiver#%D0%A0%D0%B5%D0%B3%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%BD%D0%BE)

* [В Servic'е создаем интент по фильтру бродкаста, и отправляем сообщение](https://github.com/ArtemMikhaylov/myGuide/wiki/Service,-BroadcastReceiver#%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B0-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B2-broadcast)



### Взаимодействие с Service'ом через Binding

**Note from sdk 5.0:**

The Context.bindService() method now requires an explicit Intent, and throws an exception if given an implicit intent. To ensure your app is secure, use an explicit intent when starting or binding your Service, and do not declare intent filters for the service.

[startAndroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/162-urok-97-service-binding-serviceconnection.html)

Methods of Context по привязке и отвязке от service:
```java
//If you have successfully bound to the service, true is returned; false is returned if the connection is not made so you will not receive the service object.
public abstract boolean bindService (Intent service, ServiceConnection conn, int flags)
public abstract void unbindService (ServiceConnection conn)
```
Флаги для `bindService`
* `BIND_AUTO_CREATE` - если сервис не работает, то он будет запущен

Other possible values are `BIND_DEBUG_UNBIND` and `BIND_NOT_FOREGROUND`, or 0 for none.

Параметр для методов `bindService`, `unbindService`, объект `ServiceConnection`
```java
        ServiceConnection serviceConnection = new ServiceConnection() {
            @Override
            public void onServiceConnected(ComponentName name, IBinder service) {
                
            }

            @Override
            public void onServiceDisconnected(ComponentName name) {
                //сработает при потере связи (например при убийстве системой при нехватке памяти)
                // при явном отключении с помощью unbindService(serviceConnection); метод не отработает
            }
        };
```

Triggers of binding process in Service:
```java
public class TrackService extends Service {

    ...
    @Override
    public IBinder onBind(Intent intent) {
        return new Binder();
    }

    @Override
    public void onRebind(Intent intent) {
        super.onRebind(intent);
    }

    @Override
    public boolean onUnbind(Intent intent) {
        return super.onUnbind(intent);
    }

    ...
}
```
Подключаемся к не работающему Servic (flag BIND_AUTO_CREATE). Логи:
```xml
MyService onCreate
MyService onBind
MainActivity onServiceConnected
```
Попробуем отключиться. Жмем Undind. Логи:
```xml
MyService onUnbind
MyService onDestroy
```
Т.е. если мы биндингом запустили сервис, он будет жить, пока живет соединение. 

Если мы убьем связанный процесс работающего Servic'a, то
```xml
MainActivity onServiceDisconnected
```
По умолчанию после этого сервис запустится и восстановит связь
```xml
MyService onCreate
MyService onBind
MainActivity onServiceConnected
```
Если Вместо флага `BIND_AUTO_CREATE` мы передадим 0. То сервис сам не создается при подключении. Но
попыткой binding'a мы оставили некую «заявку» на подключение  и когда сервис будет запущен методом `startService`, 
он свяжется с `Activity`
```xml
//будет ли вызван onStartComand() ? наверное да
MyService onCreate
MyService onBind
MainActivity onServiceConnected
```
Теперь если мы отключимся от servic'a, 
```xml
MyService onUnbind
```
service будет продолжать жить. Т.к. был запущен с помощью `startService`

Multiple clients can connect to the service at once. However, the system calls your service's onBind() method to retrieve the IBinder only when the first client binds. The system then delivers the same IBinder to any additional clients that bind, without calling onBind() again.

По дефолту при связывании/отвязывании с работающим сервисом запущенном с помощью `startService` триггеры `onBind` и `onUnbind` срабатывают только один раз. Далее при вызовах `bindService`, `unbindService ` будет отрабатывать только `onServiceConnected`.

Это поведение можно скорректировать. Для этого необходимо возвращать `true` в методе `onUnbind`. Тогда при повторном связывании вместо 'onBind' будет отрабатывать 'onRebind', все остальное как при первом связывании.


### Локальный Binding 
работает только если service и приложение выполняются в одном процессе

 Метод `onBind` возвращает объект, наследующий интерфейс `IBinder`, который затем попадает параметром в `onServiceConnected`. Проще всего использовать для этого объект `Binder` и расширить его необходимыми нам методами.  You should always trap DeadObjectException exceptions, which are thrown when the connection has broken. This is the only exception thrown by remote methods.

Simple exemple:
```java
public class MyService extends Service {
  MyBinder binder = new MyBinder();
  ...
  public IBinder onBind(Intent arg0) {
    return binder;
  }
  ...
  class MyBinder extends Binder {
    MyService getService() {
      return MyService.this;
    }
  }
}
```
```java
public class MainActivity extends Activity {
    ... 
    sConn = new ServiceConnection() {
      public void onServiceConnected(ComponentName name, IBinder binder) {
        //получаем service, и можем вызывать его методы
        myService = ((MyService.MyBinder) binder).getService(); 
      }
   ...
}
```

### IntentService
* [StartAndroid IntentService](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/165-urok-100-service-intentservice-foreground-avtozagruzka-servisa.html)
`IntentService extends Service` создает новый поток для своей работы. Берет все `Intent `пришедшие ему в `onStartCommand` в результате вызовов startService(), и отправляет их на обработку в этот поток в метод `onHandleIntent`, где они поочередно обрабатываются. Когда последний Intent из очереди обработан, сервис сам завершает свою работу.
```java
public class TrackService extends IntentService {
    //требуется конструктор, которому нужно передать имя для наименования потока
    public TrackService(String name) {
        super(name);
    }

    @Override
    protected void onHandleIntent(Intent intent) {
        //работа потока
    }
}
```
### Список всех запущенных служб
```java
ActivityManager am = (ActivityManager) this
		.getSystemService(ACTIVITY_SERVICE);
List<ActivityManager.RunningServiceInfo> rs = am.getRunningServices(50);

for (int i = 0; i < rs.size(); i++) {
	ActivityManager.RunningServiceInfo rsi = rs.get(i);
	Log.i("Service", "Process " + rsi.process + " with component "
			+ rsi.service.getClassName());
}
```

[Кроме создания собственных сервисов, вы можете использовать системные сервисы](http://developer.alexanderklimov.ru/android/theory/services-theory.php)


### Broadcast
* [Klimov Broadcast ](http://developer.alexanderklimov.ru/android/theory/broadcast.php)
В некоторых случаях система начинает рассылать специальные сообщения (Низкий заряд батареи, сетевые подключения, входящие звонки или SMS,  Установка нового приложения). И любая программа, оборудованная специальным приёмником, может поймать это сообщение. 

* **Note** из лекции e-legion "долгие процессы из броадкаста нужно переводить в service, т.к. если броадкаст работает более 10 сек, то android может его убить"   

действия представлены как константы в классе [Intent](http://developer.android.com/reference/android/content/Intent.html)

### отправка сообщения в broadcast
```java
Intent intent = new Intent("ru.alexanderklimov.media.PLAYER"); 
intent.putExtra(TYPE, ID_ACTION_PLAY); 
sendBroadcast(intent); 
```

Если важно, чтобы приёмники принимали намерения в определённом порядке(приемники в порядке, не сообщения) или могли влиять на транслируемое намерение, можно использовать метод `sendOrderedBroadcast`():
```java
String requiredPermission = "ru.alexanderklimov.MY_BROADCAST_PERMISSION";
sendOrderedBroadcast(intent, requiredPermission);
```
ваше намерение дойдёт до всех зарегистрированных приёмников, обладающих необходимым доступом (если он был указан), в порядке их приоритета. Приоритет задаётся с помощью атрибута `android:priority` внутри узла фильтра намерений в манифесте. Чем больше значение, тем выше приоритет.



**Регистрация receiver'a** в  manifest'e.  Receiver будет принимать сообщения с intent'ом по intent-filtr'у. Приложение не обязано работать, чтобы ваш приёмник среагировал на трансляцию намерения.
```java
<application 
    <receiver android:name=".PlayerReceiver"> 
        <intent-fiiter> 
            <action android:name="ru.alexanderklimov.media.PLAYER" /> 
        </intent-filter> 
    </receiver> 
</application> 
```

### Регистрация программно. 

Будет отвечать на поступающие намерения только в том случае, если компонент приложения, которому он принадлежит, выполняется в этот момент.

```java
    protected IntentFilter intentFilter = new IntentFilter("com.testapp.someaction");
    protected BroadcastReceiver syncReceiver;

    @Override
    protected void onStart() {
        super.onStart();
        syncReceiver = new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                
            }
        };
        registerReceiver(syncReceiver, intentFilter);
    }

    @Override
    protected void onStop() {
        super.onStop();
        try {
            unregisterReceiver(syncReceiver);
        } catch (Exception ex) {
            Log.e(LOG_TAG, "unregisterReceiver ex: " + ex.toString() );
            ex.printStackTrace();
        }
        syncReceiver = null;
    }
```


**Реализация Receiver'а**
```java
public class MyReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
```

If you don't need to send broadcasts across applications, consider using this class with LocalBroadcastManager instead of the more general facilities described below.


**Автостарт Activity или Service при загрузке (перезагрузке) девайса** http://habrahabr.ru/post/271663/

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.QUICKBOOT_POWERON" />  //для HTC и его неполной перезагрузки

<receiver android:enabled="true" android:name=".BootReceiver"
        android:permission="android.permission.RECEIVE_BOOT_COMPLETED">

        <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <action android:name="android.intent.action.QUICKBOOT_POWERON" />
                <action android:name="com.htc.intent.action.QUICKBOOT_POWERON" /> 
                <category android:name="android.intent.category.DEFAULT" />
        </intent-filter>
</receiver>
```
Если ресивер только для перезагрузки, то проверки на экшн не надо, а есле все же надо, то не забываем экшн для HTC 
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
Приложение должно быть установлено на внутреннюю память. ОС Android устроена таким образом, что сообщение ACTION_BOOT_COMPLETED отправляется приложениям перед монтированием внешний памяти. 

[Android developers: App Install Location](http://developer.android.com/intl/ru/guide/topics/data/install-location.html#ShouldNot)

После установки или принудительной остановки (force stop) приложение должно быть запущено хотя бы один раз, чтобы система «запомнила» это приложение для отправки ему сообщения ACTION_BOOT_COMPLETED. Так же все вновь установленные приложения находятся в состоянии Stoped пока юзер не откроет их. (не относится к системным приложениям).

Отладка через adb http://habrahabr.ru/post/271663/

**See also:**
* [Get event of camera capture photo (BroadcastReciever)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Camera#get-event-of-camera-capture-photo-broadcastreciever)