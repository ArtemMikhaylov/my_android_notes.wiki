**Links**
* [Транзакции фрагментов и потеря состояния активности (короч выполнение отсроченного Runnabl'a, так чтобы не крэшилось, и чтобы когда активити восстановится, выполнелось)](http://habrahabr.ru/post/247561/)


**Page Navigation**

* [Application](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Activity,-Application,-Device-life-cycles#application)
* [use finish() instead onBackPressed()](https://github.com/ArtemMikhaylov/my/wiki/Activity,-Application,-Lifecycle#use-finish-instead-onbackpressed)
* [Double back press to exit](https://github.com/ArtemMikhaylov/my/wiki/Activity,-Application,-Lifecycle#double-back-press-to-exit)

### Activity life cycle
execute first activity
```java
MainActivity: onCreate()
MainActivity: onStart()
MainActivity: onResume()
```
execute second activity
```java
MainActivity: onPause()
ActivityTwo: onCreate()
ActivityTwo: onStart()
ActivityTwo: onResume()
MainActivity: onStop()
```
back press from second activity
```java
ActivityTwo: onPause()
MainActivity: onRestart()
MainActivity: onStart()
MainActivity: onResume()
ActivityTwo: onStop()
ActivityTwo: onDestroy()
```

### Device life cycle

for sdk >= 23  

* [Optimizing for Doze and App Standby](https://developer.android.com/intl/ru/training/monitoring-device-state/doze-standby.html#support_for_other_use_cases)
* [Diving Into Android 'M' Doze (using adb)](https://newcircle.com/s/post/1739/2015/06/12/diving-into-android-m-doze)
* [Android 6.0: Doze Mode, App Standby...](http://habrahabr.ru/post/269491/)

Когда устройство на Android Marshmallow лежит без движения и без зарядки, спустя час оно переходит в Doze Mode. Режим отключки, когда почти все приложения перестают жрать батарею. Это происходит не сразу, а по шагам:

* ACTIVE — Устройство используется или на зарядке
* INACTIVE — Устройство недавно вышло из активного режима (пользователь выключил экран, выдернул зарядку и т.п.)
...30 минут
* IDLE_PENDING — Устройство готовится перейти в режим ожидания
...30 минут
* IDLE — Устройство в режиме бездействия
* IDLE_MAINTENANCE — Открыто короткое окно, чтобы приложения выполнили свою работу

Мы можем продебажить наши приложения, переключаясь последовательно между этими шагами с помощью:
```groovy
$ adb shell dumpsys deviceidle step
```
[Testing your app with Doze](https://developer.android.com/training/monitoring-device-state/doze-standby.html#testing_doze_and_app_standby)

Если на команду приходит такая ошибка: `Unable to go deep idle; not enabled`, 
то нужно выполнить: `adb shell dumpsys deviceidle enable`

В момент, когда устройство переходит в состояние IDLE: 

* Доступ приложению к сети отключен, пока приложение не получит high-priority GCM-push.
* Система игнорирует Wake lock’и. Приложения могут сколько угодно пытаться запросить пробуждение процессора — они их не получат.
* Alarm’ы запланированные в `AlarmManager `не будут вызываться, кроме тех, которые будут обновлены с помощью `setAndAllowWhileIdle()`.
* Система не производит поиска сетей Wi-Fi.
* NetworkPolicyManagerService: пропускает только приложения из белого списка.
* JobSchedulerService: все текущие задачи отменяются. Новые откладываются до пробуждения.
* SyncManager: все текущие отменяются, новые откладываются до пробуждения.
* PowerManagerService: только задачи приложений из белого списка вызовутся.

Соответственно, если наше приложение чат, то мы можем отправить с сервера push с полем `priority = high`.
А если у нас приложение будильник, то мы должны обязательно вызвать для `Alarm setAndAllowWhileIdle()` или `setExactAndAllowWhileIdle()`

Режим **App Standby** отправляет в такую же изоляцию приложения, которые не подходят под условия:

* Пользователь явно запустил приложение.
* Приложение имеет процесс, работающий в данный момент на переднем плане (Activity или foreground service, или используется другой activity или foreground service’ом).
* Приложение создало уведомление, которое висит в списке уведомлений.
* Пользователь принудительно добавил приложение в список исключений оптимизации в настройках системы

Note: "Foreground service can prevent your app never into app standby, but not doze." [from here](http://stackoverflow.com/questions/33018306/doze-mode-and-foreground-service)

Приложениям из `Whitelist `не страшны ни Doze Mode ни App Standby.

Чтобы проверить, попало ли наше приложение в Whitelist вызываем метод `isIgnoringBatteryOptimizations()`.

Пользователь может сам руками добавить/удалить из списка в настройках Settings > Battery > Battery Optimization
Но мы можем его сами попросить с помощью интента `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS` или запросив пермишен `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, который покажет диалог на автоматическое добавление в вайтлист с разрешения пользователя.

### Application
* [Klimov: Класс Application и глобальные переменные](http://developer.alexanderklimov.ru/android/application.php)
```java
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate(); //Вызывается при создании приложения
        //DBManager.getInstance().init(getApplicationContext());  //напр при работе с ORMLite здесь инициализируется DBManager
    }

    // Может быть вызван при преждевременном завершении работы объекта Application. Хотя нет никакой
    // гарантии, что так всё и будет, имейте это в виду. Если работа приложения прерывается ядром,
    // чтобы освободить ресурсы для других программ, процесс завершится без предупреждения и без
    // вызова метода onTerminate из объекта Application.
    @Override
    public void onTerminate() {
        super.onTerminate();
        //DBManager.getInstance().release();  //напр при работе c ORMLite
    }

    //если вам необходимо обрабатывать изменения конфигурации на уровне приложения.
    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);
    }

    //Предоставляет возможность хорошо оптимизированным приложениям освобождать дополнительную память,
    // когда система работает в условиях ограниченных ресурсов. Как правило, вызывается в ситуациях,
    // когда фоновые процессы уже закрыты, а памяти для приложений, находящихся на переднем плане,
    // все еще не хватает. Переопределяйте этот метод, чтобы очищать кэш или освобождать ненужные ресурсы.
    @Override
    public void onLowMemory() {
        super.onLowMemory();
    }

    //альтернатива методу onLowMemory(). Появилась в Android 4.0 (API 14). Вызывается, когда
    // система решает, что данное приложение должно освободить занимаемую им избыточную память,
    // например, при переходе в фоновый режим. Содержит параметр level, с помощью которого
    // предоставляется контекст относительно запроса.
    @Override
    public void onTrimMemory(int level) {
        super.onTrimMemory(level);
    }
}
```
```xml
<application 
    android:icon="@drawable/icon"
    android:name="MyApplication">
  [... Вложенные в манифест теги ...]
</application>
```
Доступ к объекту `Application `из любой `Activity`
```java
MyApp app = ((MyApp) getApplicationContext());
```


### use finish() instead onBackPressed()
SourceCode, Activity class
```java
public void onBackPressed() {
     finish();
}
```

if you realize go to privious activity through call `onBackpressed()`, it might throw IlligalStateException if activity notStarted state at this moment. To avoid exception, use `finish()` instead.

### Double back press to exit

```java
private static long back_pressed;
@Override
public void onBackPressed()
{
        if (back_pressed + 2000 > System.currentTimeMillis()) super.onBackPressed();
        else Toast.makeText(getBaseContext(), "Press once again to exit!", Toast.LENGTH_SHORT).show();
        back_pressed = System.currentTimeMillis();
}
```