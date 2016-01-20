**Page navigation**
* [Uri](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#uri-intent-theme)
* [Start service of other app](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#start-service-of-other-application)
* [Open other app](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#open-other-app)
*[PendingIntent](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#pendingintent)
* [Objects through activity](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#objects-through-activity)
* [Binder](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#binder)

### Tasks managin

[StartAndroid Поведение Activity в Task. Intent-флаги, launchMode, affinity](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/190-urok-116-povedenie-activity-v-task-intent-flagi-launchmode-affinity.html)


```java
//!!!Судя по всему начиная с android 5.0 доступа к этому нет в целях безопасности, лист все время пустой
//получаем ActivityManager
ActivityManager activityManager = (ActivityManager) getSystemService(ACTIVITY_SERVICE);
//получаем список текущих работающих task'ов (Последние активные таски будут в начале списка)
List<ActivityManager.RunningTaskInfo> listOfTasks = activityManager.getRunningTasks(int maximum);

for (RunningTaskInfo task : listOfTasks) {
            //отсеиваем свои таски по имени пакета корневого Activity.
            if (task.baseActivity.flattenToShortString().startsWith("ru.startandroid.develop.p116")){
                Log.d(LOG_TAG, "------------------");
                Log.d(LOG_TAG, "Count: " + task.numActivities);   //кол-во Activities в task'е
                Log.d(LOG_TAG, "Root: " + task.baseActivity.flattenToShortString());  // корневое Activity
                Log.d(LOG_TAG, "Top: " + task.topActivity.flattenToShortString());  //верхнее Activity
            }
        }
```
`Activity `имеет атрибут `affinity`. По умолчанию он равен пакету (`package`) приложения. У таска тоже есть атрибут `affinity `и при создании таска в этот атрибут помещается значение из `affinity `корневого `Activity`.
Для `Activity `можно принять такое понятие, как «свой» таск - когда `affinity `таска и `Activity `совпадают

[android developer taskAffinity.](http://developer.android.com/guide/topics/manifest/activity-element.html#aff)

Для `Activity` можно прописать какой-нибудь левый `affinity`

```xml
<activity
    android:launchMode= ...   />
```
* `standard  `- это дефолтное поведение, тут все ясно
* `singleTop  `-Если мы вызываем Activity, и оно уже находится в топе текущего Task-а, то новый экземпляр этого Activity создан не будет. Мы попадем в старый и получим там вызов метода onNewIntent.
* `singleTask `- Вместо создания в текущем таске экземпляра вызываемого Activity будет выполнен поиск по другим таскам, и если будет найден «свой» таск, то Activity будет создано именно в нем. Если оно уже существует в своем таске, то оно и отобразится, а все Activity выше его в таске будут закрыты. Если же свой таск не найдется, то он будет создан и Activity станет там корневым.  
* `singleInstance` - Activity всегда одно в своем таске.

**Adding flags to Intent**
```java
startActivity(new Intent("mngtasks1_activity_c")
        .addFlags(Intent.FLAG_ACTIVITY_CLEAR_WHEN_TASK_RESET));
```
* `FLAG_ACTIVITY_NEW_TASK` -  Activity находит свой таск, но не ищет в этом таске себя, а просто создает новое Activity сверху.
*  `FLAG_ACTIVITY_SINGLE_TOP` -  – аналогичен значению singleTop для launchMode.
* `FLAG_ACTIVITY_CLEAR_TOP` - ищет в таске создаваемое Activity. Если находит, то открывает, а все, что выше – закрывает.  (Не получится добавить этот флаг стартуя активити из Application, или Service:  "Calling startActivity() from outside of an Activity context requires the FLAG_ACTIVITY_NEW_TASK flag.")
*  `FLAG_ACTIVITY_CLEAR_WHEN_TASK_RESET` - помечает вызванное Activity. При следующем вызове таска из Home, это Activity и все вышерасположенные будут закрыты
* `FLAG_ACTIVITY_NO_HISTORY` -  Activity не будет сохранено в таске.
* `FLAG_ACTIVITY_REORDER_TO_FRONT` -  если Activity уже есть в таске оно переместится в топ

Пара флагов, появившихся с API Level 11. Используются совместно с `FLAG_ACTIVITY_NEW_TASK`.
```java
startActivity(new Intent("mngtasks1_activity_c").addFlags(
        Intent.FLAG_ACTIVITY_CLEAR_TASK).addFlags(
        Intent.FLAG_ACTIVITY_NEW_TASK));
```
* `FLAG_ACTIVITY_CLEAR_TASK` - таск для вызываемого Activity будет очищен, а вызываемое Activity станет в нем корневым.
* `FLAG_ACTIVITY_TASK_ON_HOME` - таск для вызываемого Activity будет располагаться сразу после Home. Если из этого нового таска выходить кнопкой Назад, то попадешь не в предыдущий таск, а в Home

Атрибут `Activity`

* `allowTaskReparenting `  позволяет перекидывать Activity из фоновых в активные таски.
* `alwaysRetainTaskState` - если установлено в true для Activity, которое является корневым в таске, то этот таск сохранит свои Activity даже спустя долгое время
* `clearTaskOnLaunch ` если установлено в true для Activity, которое является корневым в таске, то при каждом запуске таск очищается. Причем, именно при запуске, а не при выборе таска из списка последних.
* `finishOnTaskLaunch ` аналогичен clearTaskOnLaunch, но действует для конкретного Activity. Например, включим этот атрибут для ActivityC. Запустим первое приложение и сформируем таск A-B-C-D. Свернем его и запустим снова первое приложение, получим таск A-B-D. ActivityC при новом запуске закрылось.




### Activity LiveCycle
Последовательность при переходе с одного активити на другое:
```java
MainActivity: onPause()
ActivityTwo: onCreate()
ActivityTwo: onStart()
ActivityTwo: onResume()
MainActivity: onStop()
```
после кнопки back со второго activity
```java
ActivityTwo: onPause()
MainActivity: onRestart()
MainActivity: onStart()
MainActivity: onResume()
ActivityTwo: onStop()
ActivityTwo: onDestroy()
```


`protected void onRestart() {    //вызывается перед onStart(), , если Activity не создается с нуля, а восстанавливается из состояния Stoped`

 "При реализации этих методов (onStart() и т.д.) обязательно вызывайте соответствующие методы супер-класса и обязательно перед вашим кодом" - /почему обязательно перед?\ -  http://startandroid.ru/ru/uroki/vse-uroki-spiskom/60-urok-23-activity-lifecycle-v-kakih-sostojanijah-mozhet-byt-activity.html

### Intent, взаимодействие между Activity
http://developer.android.com/reference/android/content/Intent.html
```java
Intent intent = new Intent(this, ActivityTwo.class);
intent.putExtra("fname", something);
startActivity(intent);
```
```java
intent = new Intent("ru.startandroid.intent.action.showtime"); // конструктор: Intent (String action)
intent.setAction(String action);//
intent.setData(Uri data); //
intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://developer.android.com")); //для вызова браузера
intent = new Intent(Intent.ACTION_VIEW, Uri.parse("geo:55.754283,37.62002")); //для вызова Google Maps
intent = new Intent(Intent.ACTION_VIEW, Uri.parse("tel:12345")); //для вызова звонилки
```
### Uri (intent theme)
* [See Also: Url parsing (Uri)](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#url-parsing)
* [Sample system camera, capture photo, display in imageView (uri/file)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Camera#sample-system-camera-capture-photo-display-in-imageview)
Uri – это объект, который берет строку, разбирает ее на составляющие и хранит в себе эту информацию. Строка, конечно, должна быть не любая, а составлена в соответствии с этим документом RFC 2396. Uri имеет кучу методов, которые позволяют извлекать из распарсенной строки отдельные элементы.
```java
Uri uri = Uri.parse("http://developer.android.com/reference/android/net/Uri.html");

uri.getScheme(): http
uri.getSchemeSpecificPart(): //developer.android.com/reference/android/net/Uri.html
uri.getAuthority(): developer.android.com
uri.getHost(): developer.android.com
uri.getPath(): /reference/android/net/Uri.html
uri.getLastPathSegment(): Uri.html
// выводит полный путь, напр для файла
uri.toString();  //file:///mnt/sdcard/image.png
```
http://startandroid.ru/ru/uroki/vse-uroki-spiskom/70-urok-31-zachem-u-intent-est-atribut-data-chto-takoe-uri-vyzyvaem-sistemnye-prilozhenija.html - другие примеры c Uri

http://developer.android.com/guide/appendix/g-app-intents.html  -  какие стандартные Uri поддерживаются программами

```java
Uri.fromFile(new File("/sdcard/cats.jpg"))
```

```xml
<activity android:name="ActivityDateEx" android:label="Date extended">
   <intent-filter>
       <action android:name="ru.startandroid.intent.action.showdate"></action>
       <data android:scheme="http"></data>
       <category android:name="android.intent.category.DEFAULT"></category>
    </intent-filter>
</activity>
```
 `Intent Filter` может содержать в себе несколько `action`. Тем самым Activity дает понять, что она способна на несколько действий. 

Если в `Intent Filter` указана и action и data, то оно не вызовется если в вызове будет положен только action.  Однако можно положить в data только scheme (http: или geo:), и тогда активити будет вызвано 

Для `Intent Filtr'a` должен быть обязательно указан `category`

`android.intent.action.MAIN` - Activity является основной и будет первой отображаться при запуске приложения

` ACTION_EDIT` – редактирование.

`ACTION_PICK` – выбор из списка.

` ACTION_DIAL ` – сделать звонок.

`android:label` - текстовая метка, отображаемая пользователю (например при выборе нужного активити)

атрибут – `data`. В нем мы можем указать какой-либо объект: пользователь в адресной книге, координаты на карте, номер телефона и т.п. 

`android.intent.category.LAUNCHER` - приложение будет отображено в общем списке приложений Android

```java
Intent intent = getIntent(); // получаем Intent, который вызывал это Activity
String action = intent.getAction(); // читаем из него action
String fName = intent.getStringExtra("fname");
Uri data = getIntent().getData();
```

```java
startActivityForResult(Intent intent, int requestCode)
startActivityForResult(Intent intent, int requestCode, Bundle options)
```
```java
setResult(int resultCode);
setResult(int resultCode, Intent data)
```
Константы активити
```java
RESULT_CANCELED == 0
RESULT_FIRST_USER == 1
RESULT_OK == -1
```
```java
@Override
  protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (data == null) {return;}
    String name = data.getStringExtra("name");
  }
```
**Сравнивание Intent'ов** 
```java
//сравнивает Intent по action, data и пр., игнорируя extra-данные .
Intent. public boolean filterEquals (Intent other)
```

### Start service of other application
```java
//соответственно у service должен быть прописан соответствующий action в манифесте
Intent updaterService = new Intent("ru.test.tester.action.testing");
updaterService.setPackage("ru.test.tester");
updaterService.putExtra("apkPath", file.toString());
ComponentName serviceName = null;
try {
    serviceName = startService(updaterService);
} catch (Exception ex) {
    Log.e(LOG_TAG, ex.toString());
    ex.printStackTrace();
}
if (serviceName == null) {
      //service is not found
}
```

### Open other app
* [Stackoverflow Open another application from your own (intent)](http://stackoverflow.com/questions/2780102/open-another-application-from-your-own-intent)
* **See also** [Custom sharing](https://github.com/ArtemMikhaylov/my_android_notes/wiki/SocialNetworks,-Sharing#custom-sharing)

```java
    public static boolean openApp(Context context, String packageName) {
        PackageManager manager = context.getPackageManager();
        try {
            Intent i = manager.getLaunchIntentForPackage(packageName);
            if (i == null) {
                return false;
            }
            i.addCategory(Intent.CATEGORY_LAUNCHER);
            context.startActivity(i);
            return true;
        } catch (Exception e) {
            return false;
        }
    }
```

### PendingIntent

[doc PendingIntent](http://developer.android.com/reference/android/app/PendingIntent.html)

**Использование подобно startActivityForResult но при вызове Service**

PendingIntent содержит некую связь с Activity (в котором он был создан) и, когда вызывается метод send, он идет в это Activity и несет данные, если необходимо. алгоритм очень похож на работу startActivityForResult. Только там мы взаимодействуем не с сервисом, а с Activity. [startandroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/160-urok-95-service-obratnaja-svjaz-s-pomoschju-pendingintent.html)
```java
public PendingIntent createPendingResult (int requestCode, Intent data, int flags)  //method  Activity
//создание в Activity   (Выяснилось, что в 4-й версии Андроид не прокатывает использование null вместо Intent. Поэтому можно создать пустой Intent и использовать его.)
PendingIntent pendingIntent = createPendingResult(1, null, 0);
//PendingIntent implements Parcelable
new Intent(this, MyService.class).putExtra("pendingIntent", pendingIntent);
startService(intent);
//Code in Service
PendingIntent pi = intent.getParcelableExtra(MainActivity.PARAM_PINTENT);
//send data to Activity //!!! If Activity is destroyed, 
//then it get result only when user returns to activity, and it will be recreated
pi.send(....);
//overload methods
void send (int resultCode)
void send (Context context, int resultCode, Intent intent, PendingIntent.OnFinished onFinished, Handler handler, String requiredPermission)
void send (int resultCode, PendingIntent.OnFinished onFinished, Handler handler)
void send (Context context, int resultCode, Intent intent, PendingIntent.OnFinished onFinished, Handler handler)
void send ()
void send (Context context, int resultCode, Intent intent)
//Принимаем в Activity
@Override
  protected void onActivityResult(int requestCode, int resultCode, Intent data) {
      if (resultCode == 7) {
      if (requestCode == 1) {
               
```

**Использование как контейнера для отсроченного вызова какого-либо Activity**

PendingIntent содержит информацию о том, что надо вызывать, а также объект Intent, который для этой цели надо использовать. [startandroid notification service](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/164-urok-99-service-uvedomlenija-notifications.html)

Создаем `PendingIntent` каким-либо из методов: `PendingIntent.getActivity`, `getBroadcast`, `getService`. Здесь имя метода определяет, какой тип объекта будет вызван с помощью нашего Intent. Ведь мы сами, когда отправляем Intent, явно говорим системе, что хотим вызвать: `startActivity`, `sendBroadcast`, `startService`. [startandroid PendingIntent AlarmManager](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/204-urok-119-pendingintent-flagi-requestcode-alarmmanager.html)

Методы создания PendingIntent одинаковы по параметрам и требуют на вход:

`context` – тут все понятно.

`requestCode` – в хелпе почему-то написано «currently not used». Но при этом использовать их вполне можно. Это своего рода ключи, чтобы отличать один PendingIntent от других при необходимости.

`intent` – этот Intent будет впоследствии использован для вызова activity/broadcast/service (в зависимости от метода создания)

`flags` – флаги, влияющие на поведение и создание PendingIntent (0 - дефолтное поведение)

```java
//методы PendingIntent для получение объекта PendingIntent
//Второй параметр не используется (так написано в хелпе). А четвертый – это флаги, влияющие на поведение PendingIntent.
public static PendingIntent getActivity (Context context, int requestCode, Intent intent, int flags) //+ Bundle options
static PendingIntent getActivities (Context context, int requestCode, Intent[] intents, int flags) //+ Bundle options
static PendingIntent getBroadcast (Context context, int requestCode, Intent intent, int flags)
static PendingIntent getService (Context context, int requestCode, Intent intent, int flags)

```
Созданный `PendingIntent` обычно передается какому-либо менеджеру (AlarmManager, Notification, etc)
Который затем в нужный момент выполняет его

Вы всегда можете вручную отменить любой PendingIntent
```java
pandingIntent.cancel();
```
**Cравнение PendingIntent**

Когда создается новый `PendingIntent` система сравнивает с существующими
PendingIntent'ами через сравнение их Intent'ов (Intent.filterEquals)

И по Дефолту (int flag = 0) ведет себя так:
Если есть `PendingIntent` с `Intent` равным `Intent` создаваемого `PendingIntent`, то создаваемый `PendingIntent` получит этот существующий `Intent`. А `Intent`, с которым мы его пытались создать будет отброшен. Теперь один Intent (с первыми экстра данными) будет использоваться двумя PendingIntent-ами.
**Получается в итоге какая-то хрень. У меня с нулем вообще extra данные не попадают в активити**

Можно сказать, что дефолтное поведение дает нам полную копию существующего PendingIntent, вместо создаваемого, если их Intent-ы равны без учета extra-данных.

**ФЛАГИ**
похож на существующий = равны (без extra) Intent-ы двух этих PendingIntent.
* `FLAG_CANCEL_CURRENT` - Если система видит, что создаваемый с таким флагом PendingIntent похож на существующий, то она отменит (удалит) существующий.
* `FLAG_UPDATE_CURRENT` - Этот флаг включает поведение, обратное дефолтному. Если система видит, что создаваемый с таким флагом PendingIntent похож на существующий, то она возьмет extra-данные Intent создаваемого PendingIntent и запишет их вместо extra-данных Intent существующего PendingIntent. Проще говоря, существующий PendingIntent будет использовать Intent из создаваемого.
* `FLAG_ONE_SHOT` - PendingIntent сработает лишь один раз. отменит PendingIntent после первого применения.
* `FLAG_NO_CREATE` - PendingIntent не будет создан, если среди существующих нет похожего. его помощью можно проверить существование в системе определенного PendingIntent.  Если такой PendingIntent существует, то он вам и вернется (здесь действует дефолтное правило), а если не существует – то получим null.

**Если использовать `requestCode` то PendingIntent не будут считаться похожими, даже при равных Intent.**

[URI_INTENT_SCHEME](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/204-urok-119-pendingintent-flagi-requestcode-alarmmanager.html)

### Objects through activity
Передача ссылок на объекты между Activity не поддерживается. (Видимо из-за автоматического уничтожения Activity при нехватки памяти). Через Inten можно передать только копию объекта, реализующего Parcelable или Serializable. Можно произвести изменения над данным объектом, и вернуть его в вызвавшее Activity с помощью setResult, и там уже заменить прежний объект на эту копию его измененной копии. Sample:
```java
private int clickedItemPosition;

Intent intent = new Intent(mainActivity, WorkRequestActivity.class);
            intent.putExtra("work", work);
            startActivityForResult(intent, REQUEST_WORK_REQUEST_ACTIVITY);
```
```java
    @Override
    public void onBackPressed() {
        sendWorkRequestBack();
        super.onBackPressed();
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case android.R.id.home:    //button home
                sendWorkRequestBack();
                finish();
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }

    private void sendWorkRequestBack() {
        Intent data = new Intent();
        data.putExtra("work", workRequest);
        setResult(RESULT_OK, data);
    }
```
```java
@Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        if(requestCode == REQUEST_WORK_REQUEST_ACTIVITY && data != null) {
            Work work = (Work) data.getSerializableExtra("work");
            try {
                mainActivity.getWorks().set(clickedItemPosition, work);
            } catch (Exception ex) {
                Log.e(LOG_TAG, "onActivityResult set work to list ex: " + ex.toString());
                ex.printStackTrace();
            }
            adapter.notifyDataSetChanged();
        }
        super.onActivityResult(requestCode, resultCode, data);
    }
```
```java
   @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt("clickedItemPosition", clickedItemPosition);
    }

if (savedInstanceState!= null) {
            clickedItemPosition = savedInstanceState.getInt("clickedItemPosition");
        }
```
Если используется База Данных, то можно передавать id, и запрашивать объект из базы данных, изменять его, сохранять в базу. При возврате опять доставать объект из базы.

Чтобы работать с объектом по ссылке, можно создать в каком-нибудь глобальном классе (Aplication, Singlton) статическое поле, и при вызове activity, через него передавать ссылку.  

### Binder
* http://developer.android.com/intl/ru/reference/android/os/Binder.html
*http://developer.android.com/intl/ru/reference/android/os/IBinder.html

`Binder implements IBinder` не реализует Parcelable, но при этом Binder можно записать в Parcel при реализации интерфейса Parceleble для объекта с сылкой на Binder. http://developer.android.com/intl/ru/reference/android/os/Parcel.html
```java
public final void writeStrongBinder (IBinder val) //and others, see in docs
```
An unusual feature of Parcel is the ability to read and write active objects. For these objects the actual contents of the object is not written, rather a special token referencing the object is written. When reading the object back from the Parcel, you do not get a new instance of the object, but rather a handle that operates on the exact same object that was originally written.

Таким образом, в парсел записывается ссылка на объект Binder, а не сам объект.  Это интересно так же с точки зрения, что мы можем записать объект, реализующий Parcelable и содержащий ссылку на Binder, в Bundle. Более того это делается даже проще, без вложения в объект реализующий Parcelable, т.к. появился класс android.support.v4.app.BundleCompat, который умеет записывать IBinder в Bundle. А Bundle можно передавать в Intent, так же его использует механизм SaveInstanceState для Activity и Fragment'ов. Так что это возможность передачи ссылок на объекты через Intent и onSaveInstanceState. 