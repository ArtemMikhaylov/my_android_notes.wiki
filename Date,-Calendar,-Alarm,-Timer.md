**Page navigation**
* [AlarmManager](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Date,-Calendar,-Alarm,-Timer#alarmmanager)


### Timing


* [Ведение независимого времени на android девайсе (для предотврощения обмана)](http://habrahabr.ru/company/etransport/blog/245477/)
* [Klimov работаем с датами и временем ](http://developer.alexanderklimov.ru/android/times.php)
* [Klimov Календарь  android](http://developer.alexanderklimov.ru/android/calendar_add_event.php)
* [Startandroid PendingIntent – флаги, requestCode. AlarmManager](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/204-urok-119-pendingintent-flagi-requestcode-alarmmanager.html)
[http://developer.android.com/guide/topics/providers/calendar-provider.html](http://developer.android.com/guide/topics/providers/calendar-provider.html)

### Timer
[Android developers Timer](http://developer.android.com/reference/java/util/Timer.html)
`Timers `schedule one-shot or recurring tasks for execution. Prefer `ScheduledThreadPoolExecutor `for new code.

Simple exemple. Запуск задачи с задержкой в 5сек, которая будет повторятся каждые 10сек
```java
int delay = 5000;
int interval = 10000;
Timer timer = new Timer();
TimerTask timerTask = new TimerTask() {
     @Override
     public void run() {
         //do some stuff
      }
};
timer.schedule(timerTask, delay, interval);
```
```java
timerTask.cancel(); //отмена задачи
```
 Отмененную задачу нельзя больше запланировать, и если снова надо ее включить – необходимо создать новый экземпляр TimerTask и скормить его таймеру.

[Solution with Timer and Handler in Present Project](https://github.com/ArtemMikhaylov/myGuide/wiki/Threads,-AsynkTask,-Handler#solution-with-handler-in-present-project)


### Date
В Java дата хранится в миллисекундах, которые отсчитываются от 1 января 1970 года.
```java
//получаем текущую дату в милисекундах (UNIX time) 
//возвращается системное время, оно зависит от установки времени на устройстве
//если юзер изменит время через настройки на устройстве, то время, возвращаемое
//через System.currentTimeMillis() изменится соответсвенно  
//(не относится к изменению времени связанному с изменением пояса, т.к. в таком случае
//меняется не системное время, а лишь его отображение скорректированное под конкретный пояс)
long curTimeMilis = System.currentTimeMillis();
//get the current epoch time 
long epoch = System.currentTimeMillis()/1000;

//Returns milliseconds since boot, including time spent in sleep
SystemClock.elapsedRealtime();

//получаем дату в формате Date
Date anotherCurDate = new Date();
//или через объект Calendar дату в формате Date
Date someDate = Calendar.getInstance().getTime();
//мы можем привести Date к String, по умолчанию выводится дата такого типа
String strDate = anotherCurDate.toString();  // Tue Jul 08 11:20:05 GMT+06:00 2014
//Чтобы получить дату желаемого типа нужно использовать формат
//используя SimpleDateFormat . format()  передвавая ему Date
SimpleDateFormat formatter = new SimpleDateFormat("dd/MM/yyyy");
String dateString = formatter.format(date);  //= 08/07/2014
//или с помощью метода DateFormat.format() . передавая ему Long
CharSequence date = DateFormat.format("MM/dd/yy h:mmaa", System.currentTimeMillis());
String str = date.toString(); // 07/08/14 11:20AM
```
```java
    public static String getStringTime(long unix) {
        CharSequence date = DateFormat.format("dd MMM yyyy    k:mm", unix);
        return date.toString();  //17 Июл 2015  19:08
    }
```
**How to create a Date object for a specific date in Java**
```java
//Generate a date for Jan. 9, 2013, 10:11:12 AM
Calendar cal = Calendar.getInstance();
cal.set(2013, Calendar.JANUARY, 9); //Year, month and day of month
Date date = cal.getTime();
```
If you also need to set the time, you can use the .set() method with the following parameters:
```java
//Generate a date for Jan. 9, 2013, 10:11:12 AM
Calendar cal = Calendar.getInstance();
cal.set(2013, Calendar.JANUARY, 9, 10, 11, 12); //Year, month, day of month, hours, minutes and seconds
Date date = cal.getTime();
```
```java
//устанавливает тайм зону, но часы минуты и т.д. в т.ч. unix time value в календаре остаются прежними., а не переводятся
calendar.setTimeZone(TimeZone.getTimeZone("GMT"));
//то же самое если так (все поля по текущей тайм-зоне, только само поле TimeZone другое. 
//Нафиг оно тогда вообще сдалось, если все параметры не приводятся в соответствие с поясом, не понятно
TimeZone tz = TimeZone.getTimeZone("GMT+05:00");
Calendar calendar = Calendar.getInstance(tz);
```
```java  
//add one day
calendar.add(DATE, 1);
```
```java
private void testCalendars() {
    //http://stackoverflow.com/questions/2504141/calendar-add-vs-roll-when-do-we-use-it
        Calendar calendarRoll = Calendar.getInstance();
        Calendar calendarAdd = (Calendar) calendarRoll.clone();
        Calendar calendarSet = (Calendar) calendarRoll.clone();
        //2017-01-31 13:40:29  во всех трех
        Log.d(LOG_TAG, "calendarRoll: " + DateUtils.getISOfromUNIX(calendarRoll.getTimeInMillis()));
        Log.d(LOG_TAG, "calendarAdd: " + DateUtils.getISOfromUNIX(calendarAdd.getTimeInMillis()));
        Log.d(LOG_TAG, "calendarSet: " + DateUtils.getISOfromUNIX(calendarSet.getTimeInMillis()));

        //2017-01-01 13:40:29
        calendarRoll.roll(Calendar.DATE, 1);
        //2017-02-01 13:40:29
        calendarAdd.add(Calendar.DATE, 1);
        //2017-02-01 13:40:29
        calendarSet.set(Calendar.DATE, calendarSet.get(Calendar.DATE) + 1);

        Log.d(LOG_TAG, "rolled: " + DateUtils.getISOfromUNIX(calendarRoll.getTimeInMillis()));
        Log.d(LOG_TAG, "added: " + DateUtils.getISOfromUNIX(calendarAdd.getTimeInMillis()));
        Log.d(LOG_TAG, "set: " + DateUtils.getISOfromUNIX(calendarSet.getTimeInMillis()));
    }
```

Примеры форматов можно посмотреть в документации:
* [SimpleDateFormat java doc](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html) 
* [SimpleDateFormat android doc](http://developer.android.com/reference/java/text/SimpleDateFormat.html)

Посторонние слова, которые не будут распознаны как элементы даты, будут выводиться без изменений.

```java
//из Long в Date
Date date = new Date(timeInMillis);
```
```java
//Получить текущий месяц. Отсчет месяцев идет от 0
int month = c.get(Calendar.MONTH);
```
Все константы в классе Calendar
[Android Calendar doc](http://developer.android.com/reference/java/util/Calendar.html)

### UNIX Time

Unix time Определяется как количество секунд, прошедших с полуночи (00:00:00 UTC) 1 января 1970 года (четверг);

GMT утаревшая система, предшествующая UTC, однако если дробное время секунд не важно, они совпадают. И до сих пор часто можно встретить использование GMT.

UTC идет посередине.  Т.е. любая дата начинается первой в поясе UTC+12,  а послендей в UTC-12;  
т.е. UTC+12 впереди на 12 часов, а UTC-12 позади на 12 часов. 

UTC -12 и UTC +12 кстати, одно и то же время дня. Разница в дате. 

Если в UTC + 12 22/03/15, то в UTC -12 21/03/15

Все предаваемое и хранимое время должно записываться в long unix 

Елси нужно получить выгрузку под день, для этого нужно использовать 2 long unix (dateBegin, dateEnd), т.e
нужно получить текущую дату (локальное время), из нее напр 00:00 (локал)  и 23:59 (локал), извлечь из этих двух дат unix, и отправить. (по UTC это могут быть две разные даты, но нас это не касается).


Если все же нужно использовать на всех клиентах единое время, то оно должно быть определено, фильтрация проводится точно так же, но на клиенте параметры запросо переводятся в требуемый часовой пояс. 


### String ISO date format
`yyyy-MM-ddTHH:mm:ssZ`  - If the time is in UTC, add a 'Z' directly after the time without a space. 'Z' is the zone designator for the zero UTC offset

`"2007-04-05T14:30Z"` or `"2007-04-05T12:30-02:00"` - the same time moment

* https://en.wikipedia.org/wiki/ISO_8601

### AlarmManager
* [https://developer.android.com/reference/android/app/AlarmManager.html](https://developer.android.com/reference/android/app/AlarmManager.html)
```java
AlarmManager alarmManager = (AlarmManager) context.getSystemService(Context.ALARM_SERVICE);
```
Основные методы по установки будильника:
```java
//Beginning in API 19, the trigger time passed to this method is treated as inexact: the alarm will not be delivered //before this time, but may be deferred and delivered some time later.  
public void set (int type, long triggerAtMillis, PendingIntent operation)
public void setRepeating (int type, long triggerAtMillis, long intervalMillis, PendingIntent operation)
//api >= 19
//сработает в точное время
public void setExact(int type, long triggerAtMillis, PendingIntent operation)
//разрешает установить диапозон + -
public void setWindow(int type, long windowStartMillis, long windowLengthMillis, PendingIntent operation)
//api >= 23
/*
When the alarm is dispatched, the app will also be added to the system's 
temporary whitelist for approximately 10 seconds to allow that application 
to acquire further wake locks in which to complete its work.
*/
setAndAllowWhileIdle(int type, long triggerAtMillis, PendingIntent operation)
setExactAndAllowWhileIdle(int type, long triggerAtMillis, PendingIntent operation)
```

```java
Intent intent = new Intent(context, AlarmManagerBroadcastReceiver.class);
PendingIntent pendingIntent = PendingIntent.getBroadcast(context, 0, intent, 0);
alarmManager.set(AlarmManager.RTC_WAKEUP, System.currentTimeMillis(), pendingIntent);
```

Типы:
* `RTC` - ориентируется на системное время. время запусканадо указывать относительно `System.currentTimeMillis`
* `RTC_WAKEUP` - то же + при срабатывании будет выводить устройство из спячки
* `ELAPSED_REALTIME` - ориентируется на время от начала загрузки оси (включения устройства). Время надо указывать относительно `SystemClock.elapsedRealtime()`
* `ELAPSED_REALTIME_WAKEUP` - то же + при срабатывании будет выводить устройство из спячки

Тут надо не путать спячку с выключенным экраном. Экран может быть выключен, но устройство вовсю будет работать. А когда задач нет устройство уходит в спячку, вырубая процессор для экономии энергии. Если будильники с типом не WAKEUP должны сработать, а устройство в это время спит, то их запуск откладывается до пробуждения. А WAKEUP-будильники разбудят устройство.

[Пример установки повторяющегося будильника, видимо точного](http://habrahabr.ru/post/274169/)

```java
    //Метод cancelAlarm() отменяет зарегистрированный ранее будильник с помощью вызова метода cancel(),
    // которому перезается в качестве параметра pendingIntent.
    // При совпадении этого параметра с зарегистрированным ранее интентом, произойдет удаление будильника.
    public void CancelAlarm(Context context) {
        Intent intent = new Intent(context, AlarmManagerBroadcastReceiver.class);
        PendingIntent sender = PendingIntent.getBroadcast(context, 0, intent, 0);
        AlarmManager alarmManager = (AlarmManager) context.getSystemService(Context.ALARM_SERVICE);
        alarmManager.cancel(sender); //Отменяем будильник, связанный с данным интентом
    }
```

Если вы запланируете будильник с просроченным временем запуска – он выполнится сразу же.

Если вы попытаетесь создать два разных будильника на основе одного или похожих PendingIntent, то сработает только второй, а первый будет удален при создании второго.

**below for sdk 23+**

А если у нас приложение будильник, то мы должны обязательно вызвать для Alarm `setAndAllowWhileIdle()` или `setExactAndAllowWhileIdle()`  


### TimeZones list

Вывести список тайм зон

```java
        StringBuilder sb = new StringBuilder();
        String[] ids = TimeZone.getAvailableIDs();
        ArrayList<TimeZone> zones = new ArrayList<TimeZone>();
        for (int i = 0; i < ids.length; i++) {
            zones.add(TimeZone.getTimeZone(ids[i]));
        }
        Collections.sort(zones, new Comparator<TimeZone>() {
            @Override
            public int compare(TimeZone o1, TimeZone o2) {
                if (o1.getRawOffset() > o2.getRawOffset()) {
                    return 1;
                } else if (o1.getRawOffset() < o2.getRawOffset()) {
                    return -1;
                }
                return 0;
            }
        });

        Locale ru = new Locale("ru");
        for (int i = 1; i <= zones.size(); i++) {
            sb.append("\n");
            TimeZone timeZone = zones.get(i-1);
            sb.append(i).append(") ");

            if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.O) {
                String offsetId = timeZone.toZoneId().getRules().getStandardOffset(Instant.now()).getId();
                sb.append(offsetId);
            }

            sb.append(" ");
            sb.append(timeZone.getID());
            sb.append("; DisplayName: ");
            sb.append(timeZone.getDisplayName(ru));
        }
        Log.d("TimeZones", sb.toString());
``` 