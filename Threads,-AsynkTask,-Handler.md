* [Handler](https://github.com/ArtemMikhaylov/myGuide/wiki/Threads,-AsynkTask,-Handler#handler)
* [Еще несколько способов выполнения в UI потоке](https://github.com/ArtemMikhaylov/myGuide/wiki/Threads,-AsynkTask,-Handler#%D0%95%D1%89%D0%B5-%D0%BD%D0%B5%D1%81%D0%BA%D0%BE%D0%BB%D1%8C%D0%BA%D0%BE-%D1%81%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%BE%D0%B2-%D0%B2%D1%8B%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BA%D0%BE%D0%B4%D0%B0-%D0%B2-ui-%D0%BF%D0%BE%D1%82%D0%BE%D0%BA%D0%B5)
* [AsynkTask](https://github.com/ArtemMikhaylov/myGuide/wiki/Threads,-AsynkTask,-Handler#asynktask)
* [Looper, HandlerThread, etc](https://github.com/ArtemMikhaylov/myGuide/wiki/Threads,-AsynkTask,-Handler#looper-handlerthread-etc)

[See Also:  Timer](https://github.com/ArtemMikhaylov/myGuide/wiki/Date,-Calendar,-Alarm,-Timer#timer)

* [Android developer Processes and Threads guide](http://developer.android.com/guide/components/processes-and-threads.html)

### Thread

check if currents thread is main thread in Android
```java
Looper.myLooper() == Looper.getMainLooper()
```

//усыпляем текущий поток
```java
        try {
            TimeUnit.SECONDS.sleep(2);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
```
```java
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
```

### Executor
[StartAndroid ExecutorService ](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/158-urok-93-service-peredacha-dannyh-v-servis-metody-ostanovki-servisa.html)

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
```
```java
//int'овый параметр определяет в скольки потоках будут выполнятся задачи (задачи ставятся на выполнение последовательно, по мере поступления и высвобождения потоков)
ExecutorService executorService = Executors.newFixedThreadPool(1);
MyRun mr = new MyRun(time, startId); //MyRun implements Runnable
//если нет не одного свободного потока, то задачи попадают в очередь, и ставятся по мере освобождения потоков
executorService.execute(mr);
```

### Handler

* [StartAndroid Handler](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/143-urok-80-handler-nemnogo-teorii-nagljadnyj-primer-ispolzovanija.html)

Handler создается в основном потоке, и к нему можно обратиться из побочного, а Handler в свою очередь может общаться с UI.

```java
//создаем Handler, реализуем метод handleMessage, который будет принимать сообщения 
//из побочного потока
handler = new Handler() {
      public void handleMessage(android.os.Message msg) {
        // работаем с UI
        tvInfo.setText("Закачано файлов: " + msg.what);
        if (msg.what == 10) btnStart.setEnabled(true);
   };
};
```
```java
//запуск побочного потока
Thread t = new Thread(new Runnable() {
        public void run() {
              // долгий процесс
            downloadFile();
            handler.sendEmptyMessage(i);  //Sends a Message containing only the what value.
        }                                 //сообщение, i попадает в атрибут what  
      });
t.start();
```

При использовании Handler важно не допустить утечку памяти. [См здесь.](https://github.com/ArtemMikhaylov/myGuide/wiki/Java,-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D1%8B,-%D1%83%D1%82%D0%B5%D1%87%D0%BA%D0%B8-%D0%BF%D0%B0%D0%BC%D1%8F%D1%82%D0%B8,-references#%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D1%84%D0%B8%D0%BA%D1%81%D0%B8%D0%BD%D0%B3%D0%B0-%D1%83%D1%82%D0%B5%D1%87%D0%BA%D0%B8-%D1%81-%D1%85%D1%8D%D0%BD%D0%B4%D0%BB%D0%B5%D1%80%D0%BE%D0%BC)

 Получить доступ к Handler из какого-либо другого потока мы сможем без проблем, т.к. основной поток монополизирует только доступ к UI. А элементы классов (в нашем случае это Handler в MainActivity.java) доступны в любых потоках.

Сообщение может содержать в себе атрибуты. 

* [Android developers message using](http://developer.android.com/reference/com/google/android/gcm/server/Message.html)
* [android developers Message](http://developer.android.com/reference/android/os/Message.html#obj)

```java 
public final class Message implements Parcelable {
    /**
     * User-defined message code so that the recipient can identify 
     * what this message is about. Each {@link Handler} has its own name-space
     * for message codes, so you do not need to worry about yours conflicting
     * with other handlers.
     */
    public int what;

     /**
     * arg1 and arg2 are lower-cost alternatives to using
     * {@link #setData(Bundle) setData()} if you only need to store a
     * few integer values.
     */
    public int arg1;
    public int arg2;
    //An arbitrary object to send to the recipient
    public Object obj;    
```
```java
//методы объекта Handler, возвращают объект Message
public final Message obtainMessage (int what, int arg1, int arg2)
public final Message obtainMessage ()
public final Message obtainMessage (int what, int arg1, int arg2, Object obj)
public final Message obtainMessage (int what)
public final Message obtainMessage (int what, Object obj)
```
```java
Message message = handler.obtainMessage(STATUS_DOWNLOAD_FILE, i, filesCount, file);
handler.sendMessage(message);
//еще вариант отправки messag'a handler'y
message.setTarget(handler);
message.sendToTarget();
```
```java
//выжидает паузу, и потом отправляет сообщение
handler.sendEmptyMessageDelayed(SOME_IDENTITY, 5000);
handler.sendMessageDelayed(message, 3000);
//Remove any pending posts of messages with code 'what' that are in the message queue.
handler.removeMessages(int what);
//and whose obj is 'object' that are in the message queue
handler.removeMessages(int what, Object object);
//Enqueue a message into the message queue after all pending messages before the absolute time 
handler.sendMessageAtTime(message, 2000);
```

 `Handler` также может использовать для обработки сообщений объект, 
реализующий интерфейс `Handler.Callback`
```java
Handler.Callback hc = new Handler.Callback() {
    public boolean handleMessage(Message msg) {
      Log.d(LOG_TAG, "what = " + msg.what);
      return false;
    }
  };
Handler handler = new Hanldler(hc);
```
Кроме обработки сообщений, мы можем попросить `Handler `выполнить кусок кода – `Runnable`,
который так же будет иметь доступ к UI
```java
//Для отправки кода в работу используется метод post
handler.post(Runnable runnable);       
```
```java
//запуск runnable с задержкой на примере закрытия drawer'a
private void closeDrawerWithDelay() {
        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                mDrawerLayout.closeDrawers();
            }
        }, 300);
    }
```
```java
// runnable может быть удален из очереди
handler.removeCallbacks(Runnable runnable);
```
```java
//runnable, который будет запускать сам себя каждую секунду
//его потом можно отменить handler.removeCalbacks(showInfo)
 Runnable showInfo = new Runnable() {
    public void run() {
      tvInfo.setText("Count = " + cnt);
      handler.postDelayed(showInfo, 1000);
    }
  };
```

### Еще несколько способов выполнения кода в UI потоке 
[startandroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/148-urok-85-esche-neskolko-sposobov-vypolnenija-koda-v-ui-potoke.html)
```java
activity.runOnUiThread(Runnable action)
view.post(Runnable action)
view.postDelayed(Runnable action, long delayMillis)
```
```java
Thread t = new Thread(new Runnable() {
      public void run() {
          runOnUiThread(runn1);
          tvInfo.postDelayed(runn3, 2000);
          tvInfo.post(runn2);
      }
    });
t.start();
```

### AsynkTask
* [Android Developer AsynkTask](http://developer.android.com/reference/android/os/AsyncTask.html)
* [StartAndroid AsynkTask](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/149-urok-86-asynctask-znakomstvo-neslozhnyj-primer.html)

`String... strings` - это типа массив неизвестной длины

```java
new AsyncTask<String, Integer, ArrayList<Event>>() {
            
            @Override
            protected void onPreExecute() {
                super.onPreExecute();
            }

            @Override
            protected ArrayList<Event> doInBackground(String... strings) {

                Integer[] array = {3, 4};
                
                //вызывает метод onProgressUpdate(Integer... values) и передает параметры
                publishProgress(array);    //различные варианты передачи параметров при Object... типе                
                publishProgress(100);
                publishProgress(1, 2, 3, 4, 5);
                     
                return new ArrayList<Event>;
            }

            // invoked on the UI thread after a call to publishProgress(Progress...)
            @Override
            protected void onProgressUpdate(Integer... values) {                
                Integer firstNumber = values[0];
            }

            //не срабатывает в случае, если AsyncTask был отменен
            @Override
            protected void onPostExecute(ArrayList<Event> events) {
                
            }

            @Overridev   //вызывается системой вместо onPostExecute, если задача была отменена.
            protected void onCancelled(String s) {
                super.onCancelled(s);
            }
        }.execute(string);
```

The three types used by an asynchronous task are the following: `AsyncTask<Params, Progress, Result>`

1. `Params`, - тип параметра, массива... принемаегого в `doInBackground`.
2. `Progress`, - тип параметра, который метод `publishProgress` передает в `onProgressUpdate`
3. `Result`  - тип объекта, который возвращает `doInBackground`, и он попадает параметром в `onPostExecute`

Not all types are always used by an asynchronous task. To mark a type as unused, simply use the type Void:

```java
private class MyTask extends AsyncTask<Void, Void, Void> { ... }
```

**Вариант получения результата Asynk Task'a с помощью метода** `get()`
```java
        try {    
            String result = asyncTask.get();
        } catch (InterruptedException e) {
            e.printStackTrace();
        } catch (ExecutionException e) {
            e.printStackTrace();
        }

         //если метод get() вызывается, когда asynkTask уже отработал, то мгновенно возвращает результат
         //если не отработал, то блокирует основной поток, и ждет завершения      

        try {  //реализация с Time out'ом, будет ждать result 2 сек, затем выкинет TimoutExctption
            String result = asyncTask.get(2, TimeUnit.SECONDS);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } catch (ExecutionException e) {
            e.printStackTrace();
        } catch (TimeoutException e) {
            e.printStackTrace();
        }
```

**Отмена Task'a**
```java
public final boolean cancel (boolean mayInterruptIfRunning)
```
returns false if the task could not be cancelled, typically because it has already completed normally;
 true otherwise
```java
//система попытается сама принудительно остановить поток, однако нет гарантий, что ей это удасться
asynkTask.cancel(true);
//выставляется флаг отмены для метода isCanceled(); заместо метода onPostExecute() будет вызван onCanceled()
asynkTask.cancel(false);
//мы можем дать потоку завершиться, и тогда видимо onCanceled() будет вызван по завершении
//или же завершить самим с помощью проверки isCanceled() в doInBackground()
if(isCanceled) return something;
```

**Статус AsynkTask'a**
```java
public final AsyncTask.Status getStatus ()
```
```java
asyncTask.getStatus().toString();
```
* `PENDING ` - задача создана, но еще не запущена
* `RUNNING ` - выполняется или !!! отменена (видимо баг)
* `FINISHED ` - завершена (не отменена)


### Looper, HandlerThread, etc

* [StackOverFlow What is the purpose of Looper and how to use it?](http://stackoverflow.com/questions/7597742/what-is-the-purpose-of-looper-and-how-to-use-it)

* [http://habrahabr.ru/post/142256/](http://habrahabr.ru/post/142256/)
* https://blog.mindorks.com/android-core-looper-handler-and-handlerthread-bd54d69fe91a 

* [пример с HandlerThread, Handler, Looper](http://developer.android.com/guide/components/services.html#CreatingStartedService)
Кажется, что передавая Looper полученный из worker потока (handlerThread.getLooper) в конструктор Handler'a, мы заставляем обрабатывать в порядке очереди сообщения, отправленные из UI потока в хэндлер, в worker потоке, которому принадлежит Looper.  


HandlerThread

Handy class for starting a new thread that has a looper. The looper can then be used to create handler classes. Note that start() must still be called.


Тогда наверное, при создании хэндлера в Activity, когда мы хотим посылать в активити сообщения из worker потока. Хэндлер берет Looper из Activity, из UI Thread, и соответственно выполняет полученные сообщения по очереди в UI Thread;

"внутри лупера для каждого потока, который запросил у него какой то метод, создается очередь сообщений. Если посмотреть чуть ниже, то это класс МсжКью, представляет собой наполовину Java наполовино нативную очередь сообщений. Он как раз таки обрабатывает объекты Message" - с Droidcoin'a


### Solution with Handler in Present Project

```java

        handler = new Handler() {
            @Override
            public void handleMessage(Message msg) {
                parseQueueAnswer((String) msg.obj);
            }
        };

    //запускаем в приложении поток, который каждые 10сек вызывает метод getQueueOfCalls(), который в свою
    // на onCoplete отправляет сообщение Handler'у, который уже работает с основным потоком UI
    private void setQueweCallsDataToDrawer() {
        int interval = 10000;
        int delay = 10000;
        timer = new Timer();
        checkQueweTimerTask = new TimerTask() {
            @Override
            public void run() {
                getQueueOfCalls();
            }
        };
        timer.schedule(checkQueweTimerTask, delay, interval);
    }

    private void getQueueOfCalls() {
        if(Helper.isNetworkConnected(getApplicationContext()))
        {
            PresentClient.getInstance().getQueue(this, new OperationCallback<String>() {

                @Override
                protected void onCompleted(String result) {
                    Message msg = Message.obtain();
                    msg.obj = result;
                    msg.setTarget(handler);
                    msg.sendToTarget();
                }

            });
        }
    }
```