**Links**
* [Транзакции фрагментов и потеря состояния активности (короч выполнение отсроченного Runnabl'a, так чтобы не крэшилось, и чтобы когда активити восстановится, выполнелось)](http://habrahabr.ru/post/247561/)


**Page Navigation**

* [Application](https://github.com/ArtemMikhaylov/my/wiki/Activity,-Application,-Lifecycle#application)
* [use finish() instead onBackPressed()](https://github.com/ArtemMikhaylov/my/wiki/Activity,-Application,-Lifecycle#use-finish-instead-onbackpressed)
* [Double back press to exit](https://github.com/ArtemMikhaylov/my/wiki/Activity,-Application,-Lifecycle#double-back-press-to-exit)

### Device life cycle

for sdk >= 23

Когда устройство на Android Marshmallow лежит без движения и без зарядки, спустя час оно переходит в Doze Mode. Режим отключки, когда почти все приложения перестают жрать батарею. Это происходит не сразу, а по шагам:

ACTIVE — Устройство используется или на зарядке
INACTIVE — Устройство недавно вышло из активного режима (пользователь выключил экран, выдернул зарядку и т.п.)
...30 минут
IDLE_PENDING — Устройство готовится перейти в режим ожидания
...30 минут
IDLE — Устройство в режиме бездействия
IDLE_MAINTENANCE — Открыто короткое окно, чтобы приложения выполнили свою работу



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