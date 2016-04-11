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
long curTimeMilis = System.currentTimeMillis();
//get the current epoch time 
long epoch = System.currentTimeMillis()/1000;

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
//устанавливает тайм зону, часы минуты и т.д. в календаре остаются прежними., а не переводятся
//соответственно unix time для времени переведется
calendar.setTimeZone(TimeZone.getTimeZone("GMT"));
```
```java  
//add one day
calendar.add(DATE, 1);
```
**Date from String UNFO**
```java
public static Date getDate(String dat) {
        Date date = null;
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss'Z'");
        try {
            date = format.parse(dat);
        } catch (Exception e) {
            e.printStackTrace();
        }
        return date;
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
```java
AlarmManager alarmManager = (AlarmManager) context.getSystemService(Context.ALARM_SERVICE);
```
Два основных метода AlarmManager'а. разовое и повторяющееся событие:
```java
public void set (int type, long triggerAtMillis, PendingIntent operation)
public void setRepeating (int type, long triggerAtMillis, long intervalMillis, PendingIntent operation)
```
**!начиная с 19 API lvl (Kitkat) абсолютно все «будильники» в системе стали разовыми.**

учитывая эту поправку метод по запуску повторяющегося будильника смотреть [здесь](http://habrahabr.ru/post/274169/)
```java
Intent intent = new Intent(context, AlarmManagerBroadcastReceiver.class);
PendingIntent pendingIntent = PendingIntent.getBroadcast(context, 0, intent, 0);
 //Устанавливаем запуск в текущий момент, и интервал срабатывания в 5 секунд.
alarmManager.setRepeating(AlarmManager.RTC_WAKEUP, System.currentTimeMillis(), 1000 * 5, pendingIntent);
```

Типы:
* `RTC` - ориентируется на системное время. время запусканадо указывать относительно `System.currentTimeMillis`
* `RTC_WAKEUP` - то же + при срабатывании будет выводить устройство из спячки
* `ELAPSED_REALTIME` - ориентируется на время от начала загрузки оси (включения устройства). Время надо указывать относительно `SystemClock.elapsedRealtime()`
* `ELAPSED_REALTIME_WAKEUP` - то же + при срабатывании будет выводить устройство из спячки

Тут надо не путать спячку с выключенным экраном. Экран может быть выключен, но устройство вовсю будет работать. А когда задач нет устройство уходит в спячку, вырубая процессор для экономии энергии. Если будильники с типом не WAKEUP должны сработать, а устройство в это время спит, то их запуск откладывается до пробуждения. А WAKEUP-будильники разбудят устройство.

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

После перезагрузки устройства все будильники стираются.

Если вы попытаетесь создать два разных будильника на основе одного или похожих PendingIntent, то сработает только второй, а первый будет удален при создании второго.

**below for sdk 23+**

А если у нас приложение будильник, то мы должны обязательно вызвать для Alarm `setAndAllowWhileIdle()` или `setExactAndAllowWhileIdle()`   

### Samples

DateHelper from Kontur
```java
package ru.sc72.kontur.android.helpers;

import java.text.DateFormatSymbols;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;

/**
 * Created by alex on 07.05.14.
 */
public class DateHelper {

    private static SimpleDateFormat sDateFormat = new SimpleDateFormat("dd.MM.yyyy hh:mm");

    public static Date getDateFromDotNetString(String date) {
        date = date.replace("/Date(", "").replace(")/", "");
        long time = Long.parseLong(date);
        Date result = new Date(time);
        int offset = result.getTimezoneOffset();
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(result);
        offset = offset/60;
        calendar.add(Calendar.HOUR_OF_DAY,offset);
        return calendar.getTime();
    }

    public static String getDateMonthString(Date date) {
        String result = "";
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        result += calendar.get(Calendar.DAY_OF_MONTH) + " " + getMonth(calendar.get(Calendar.MONTH));

        return result;
    }

    public static String getDateMonthYearString(Date date) {
        String result = "";
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        result += calendar.get(Calendar.DAY_OF_MONTH) + " " + getMonth(calendar.get(Calendar.MONTH))+ " " + calendar.get(Calendar.YEAR);

        return result;
    }

    public static String getDateMonthStringWithTime(Date date) {
        String result = "";
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        result += calendar.get(Calendar.DAY_OF_MONTH) + " " + getMonth(calendar.get(Calendar.MONTH)) + " " + getTime(date);

        return result;
    }

    public static String getMonth(int month) {
        return new DateFormatSymbols().getMonths()[month];
    }


    public static Date DataTime(String dat) {
        String dtStart = dat;
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss'Z'");
        try {
            Date date = format.parse(dat);
            System.out.println(date);
            return date;
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();

            return null;
        }
    }

    public static String DataTimeString(Date dat) {

        Calendar calendar = Calendar.getInstance();
        calendar.setTime(dat);
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss'Z'");
        try {

            return format.format(dat);
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();

            return "";
        }
    }

    public static String getLastDate() {

        Calendar calendar = Calendar.getInstance();

        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss");
        try {

            return format.format(calendar.getTime());
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();

            return "";
        }
    }




    public static String getTime(Date dat) {

        Calendar calendar = Calendar.getInstance();
        calendar.setTime(dat);
        SimpleDateFormat format = new SimpleDateFormat("HH:mm");
        try {

            return format.format(dat);
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();

            return "";
        }
    }

}
```