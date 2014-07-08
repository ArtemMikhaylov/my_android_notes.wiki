* [Klimov работаем с датами и временем ](http://developer.alexanderklimov.ru/android/times.php)
* [Klimov Календарь  android](http://developer.alexanderklimov.ru/android/calendar_add_event.php)
* [Startandroid PendingIntent – флаги, requestCode. AlarmManager](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/204-urok-119-pendingintent-flagi-requestcode-alarmmanager.html)

### Date
В Java дата хранится в миллисекундах, которые отсчитываются от 1 января 1970 года.
```java
//получаем текущую дату в милисекундах
long curTimeMilis = System.currentTimeMillis();
//получить дату (String) из Long
SimpleDateFormat formatter = new SimpleDateFormat("dd/MM/yyyy");
String dateString = formatter.format(new Date(dateInMillis));  //= 08/07/2014
//Получить текущее время и дату можно так
Calendar calendar = Calendar.getInstance();
SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
String formattedDate = simpleDateFormat.format(calendar.getTime()); // 2014-07-08 11:20:05
//или так
Date anotherCurDate = new Date();
String strDate = anotherCurDate.toString();  // Tue Jul 08 11:20:05 GMT+06:00 2014
//С помощью метода DateFormat.format() можно привести дату в нужный формат.
CharSequence date = DateFormat.format("MM/dd/yy h:mmaa", System.currentTimeMillis());
String str = date.toString(); // 07/08/14 11:20AM
```

* [SimpleDateFormat java doc](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html) примеры 

http://developer.android.com/reference/java/text/SimpleDateFormat.html

Посторонние слова, которые не будут распознаны как элементы даты, будут выводиться без изменений.


### AlarmManager
```java
AlarmManager alarmManager = (AlarmManager) context.getSystemService(Context.ALARM_SERVICE);
```
Два основных метода AlarmManager'а. разовое и повторяющееся событие:
```java
public void set (int type, long triggerAtMillis, PendingIntent operation)
public void setRepeating (int type, long triggerAtMillis, long intervalMillis, PendingIntent operation)
```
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