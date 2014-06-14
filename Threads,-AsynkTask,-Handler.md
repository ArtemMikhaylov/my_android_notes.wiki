* [Android developer Processes and Threads guide](http://developer.android.com/guide/components/processes-and-threads.html)

### Thread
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

В примере выше может возникнуть утечка памяти, как это пофиксить [здесь](http://forum.startandroid.ru/viewtopic.php?f=30&t=1870)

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

**Еще несколько способов выполнения кода в UI потоке [startandroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/148-urok-85-esche-neskolko-sposobov-vypolnenija-koda-v-ui-potoke.html)**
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


### Loader 

* [Loaders guide android developer](http://developer.android.com/guide/components/loaders.html)
* [StartAndroid Loader LoaderManager](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/274-urok-135-loader-loadermanager-asynctaskloader.html)
* [http://android.codeandmagic.org/android-fragments-saving-state-and-screen-rotation/](http://android.codeandmagic.org/android-fragments-saving-state-and-screen-rotation/)
* [http://www.androiddesignpatterns.com/2012/08/implementing-loaders.html](http://www.androiddesignpatterns.com/2012/08/implementing-loaders.html)
* [Реализация ProgressDialog и AsyncTaskLoader на фрагментах](http://habrahabr.ru/post/131560/)

Для использования с support library нужно вместо `getLoaderManager()` вызывать `getSupportLoaderManager`

```java
//параматрезированный тип - указывает, что будет возвращать лоадер
//после своей работы, c помощью вызова метода public void deliverResult (D data)
public class samplLoader extends Loader<String> {


    public samplLoader(Context context) {
        super(context);
    }

    @Override
    protected void onStartLoading() {  //вызывается при старте (onStart) Activity или фрагмента, 
        super.onStartLoading();        //к которому будет привязан Loader
    }

    @Override
    protected void onStopLoading() {   //вызывается при остановке (onStop) Activity или фрагмента, 
        super.onStopLoading();         //к которому будет привязан Loader
    }

    @Override
    protected void onForceLoad() {   //в этом методе кодим работу лоадера
        super.onForceLoad();
    }

    @Override
    protected void onAbandon() {  //метод означающий, что лоадер становится неактивным
        super.onAbandon();        //становится таковым, когда создается новый экземпляр лоадера
    }

    //  означает уничтожение лоадера, вызывается при закрытии (onDestroy) Activity 
    //или фрагмента, к которому будет привязан Loader. Не вызывается, если onDestroy 
   //был вызван, например при смене ориентации.
    @Override
    protected void onReset() {
        super.onReset();
    }
}
```

```java
public class SampleLoaderActivity extends Activity 
                         implements LoaderManager.LoaderCallbacks<String>  {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Bundle bundle = new Bundle();
        bundle.putString("MapUri", event.getMapUri());

        //получаем объект LoaderManager и создаем и возвращаем Loader (не запускаем его, 
        //просто создаем). Если лоадер существовал, то метод его и вернет, только заменит
        // колбэк-объект, который вы передаете в метод. А если лоадер не просто существовал,
        //  но и уже успел отработать, то в метод onLoadFinished отправится его последний 
        // результат. 
        getLoaderManager().initLoader(LOADER_ID, bundle, this);
       //        - ID лоадера, это необходимо, т.к. мы запросто можем использовать 
       //         сразу несколько разных лоадеров, и LoaderManager должн их различать
       //        - объект Bunlde. данные, которые хотите использовать при создании лоадера
       //        - объект, реализующий колбэк-интерфейс LoaderCallbacks. 
    }

...
        //получение лоадера с указанным ID. 
        //Если лоадер с таким ID еще не был создан, то метод вернет null
        Loader<String> loader = getLoaderManager().getLoader(LOADER_ID);

        //cоздает  новый лоадер в любом случае
        loader = getLoaderManager().restartLoader(LOADLOADER_ID, bundle, this);

        //Запускаем метод лоадера, в котором написали работу для него (запускаем лоадер)
        loader.forceLoad();
...



    //вызывается, когда требуется создать новый лоадер, например, 
    //в тот момент, когда мы выше вызываем метод initLoader.
    // На вход получает ID требуемого лоадера и Bundle с данными. 
    //Т.е. те самые объекты, что мы передавали в initLoader.
    @Override
    public Loader<String> onCreateLoader(int i, Bundle bundle) {
        Loader<String> loader = null;
        if (id == LOADER_TIME_ID)
            loader = new TimeLoader(this, args);
        return loader;
    }

    //срабатывает, когда лоадер закончил работу и вернул результат.
    // На вход приходит сам лоадер и результат его работы типа указанного в < >.
    //Вызывается методом deliverResult() в Loadere
    @Override
    public void onLoadFinished(Loader<String> stringLoader, String s) {

    }

    //срабатывает, когда LoaderManager собрался уничтожать лоадер. На вход получает лоадер.
    @Override
    public void onLoaderReset(Loader<String> stringLoader) {

    }
```

ЛОГИ вызовов
```java
TimeLoaderActivity onCreateLoader
TimeLoader constructor
TimeLoader onStartLoading
//Свернем приложение, нажав Home.
TimeLoader onStopLoading
//Снова откроем из списка последних
TimeLoader onStartLoading
//Закроем приложение кнопкой Back
TimeLoader onStopLoading
TimeLoader onReset
//Заметим, что не был вызван onLoaderReset. Он вызывается только в случае, когда хоть раз 
// были получены данные.
//при повороте экрана не onStartLoading() не onStopLoading() не вызываются


//нажмем Get time и закроем приложение кнопкой Back.
TimeLoader onForceLoad
TimeLoader AsyncTask doInBackground
TimeLoader onStopLoading
TimeLoaderActivity onLoaderReset
TimeLoader onReset
TimeLoader AsyncTask  onPostExecute
//Видим, что после onStopLoading лоадер был уничтожен. В этот раз, кстати сработал
// метод onLoaderReset, т.к. этот лоадер ранее уже получал данные. AsyncTask честно 
// отработал и вернул результат, но это уже никому не интересно, т.к. лоадер уничтожен.

//проверим работу метода restartLoader.
    //создадим лоадер, дадим ему отработать
    //а потом restaet'уем его, с новыми параметрами

1091662504 create TimeLoader
onCreateLoader: 1091662504
1091662504 onStartLoading
1091662504 onForceLoad
1091662504 doInBackground
1091662504 onPostExecute 11:08:42 после полудня
onLoadFinished for loader1091662504, result = 11:08:42 после полудня
1091662504 onAbandon
1091700592 create TimeLoader
onCreateLoader: 1091700592
1091700592 onStartLoading
1091700592 onForceLoad
1091700592 doInBackground
1091700592 onPostExecute 2013.11.04 н.э. at 23:08:56
onLoadFinished for loader1091700592, result = 2013.11.04 н.э. at 23:08:56
1091662504 onReset

//При создании второго лоадера, у первого был вызван метод onAbandon, 
//означающий, что первый лоадер становится устаревшим и более не является текущим.
// Т.е. метод getLoader уже его не вернет. Теперь текущий лоадер – 
//второй. Далее идет стандартный набор методов работы второго лоадера и когда он 
//успешно отрабатывает и возвращает результат, вызывается метод onReset первого лоадера.
// Т.е. после успешной работы второго лоадера первый лоадер уничтожается.

//Посмотрим, что будет если создать второй лоадер, пока не закончил работу первый.

1091700592 onForceLoad
1091700592 doInBackground
1091700592 onAbandon
1091713440 create TimeLoader
onCreateLoader: 1091713440
1091713440 onStartLoading
1091713440 onForceLoad
1091713440 doInBackground
1091700592 onPostExecute 2013.11.04 н.э. at 23:16:39
1091713440 onPostExecute 11:16:41 после полудня
onLoadFinished for loader 1091713440, result = 11:16:41 после полудня
1091700592 onReset

//Схема в целом та же: первый лоадер переводится в разряд старых (onAbandon) 
//при создании второго.  Но результат в onLoadFinished считается только у второго,
// т.к. он является текущим, а результат старого лоадера будет проигнорен.


//Если лоадер уже отработал и мы поварачиваем экран, и вызываем initLoader в 
//onCreate, то onLoadFinished for loader 1091713440, result = 11:16:41

//При повороте экрана у нас сработал initLoader в onCreate и вызвал 
//onLoadFinished с последним результатом текущего лоадера.
// Соответственно, если вы запустите в работу новый лоадер и пока он работает повернете  
//экран, то вам ничего не вернется, т.к. у этого лоадера еще нет результата. 
//Но как он появится, он отколбэчится в новое активити.
```

Лоадер автоматически реконектится к активити при повороте экрана
благодаря initLoader //Если лоадер существовал, то метод его и вернет, только заменит колбэк-объект, который вы передаете в метод.  соответственно если началась операция, то если активити уничтожится, когда она будет закончена, результат отколбэчится в новое активити

Loader можно и в MainActivity создавать, но при этом есть ограничение: он должен быть static. Иначе LoaderManager ругнется: "Object returned from onCreateLoader must not be a non-static inner member class". 

Лоадер можно убить вручную, использовав метод `destroyLoader`.

### Organization note 
т.к. в onFinished  возвращается и сам Loader, то может быть колбэчить ошибку
передавая resultm == null, проверяя на null в onFinished, и считывая код ошибки (или текст),
сохраненный в лоадаре.

Тогда мб обойтись без OperationCalback'ов

будет куча лоадеров, наример getEventsLoader, getReportersLoader, и т.д.
у них мб общий предок ServerLoader, в котором будут прописаны константы, коды ошибок, и т.п. 

Нужно учесть тот факт, что при каждом повороте экрана будет отрабатывать onFinished c последним результатом

Если говорить об ошибке, то можно сделать, чтоб метод, который получает ошибку из лоадера, удалял ее
в лоадэре. А в onFinished помимо проверки на null была проверка на то, есть ли ошибка, или возвращать
null, или т.п. вообщем чтобы при каждом повороте экрана потом заново ошибка не выводилась.
во всяком случае с ошибкой вопрос похэнделить можно.

Что же касается результата, то в принципе он нам и так нужен будет при каждом повороте, 
для отображения например.

Для того, чтобы первый раз вызывался forceLoad, а при поворотах нет, можно поместить вызов onCreateLoader.

Нужно не забыть о том, что в лоадер можно передавать любой набор параметров. 
Например можно сообщать ему, хотим ли мы получать данные из БД, или же мы хотим получить их с сервера.

Например логика приложения:

Как организовать:


интересно, как насчет обращения из разных активити к одному лоадеру?


### AsynkTaskLoader

рабочий код мы просто помещаем в метод `loadInBackground` (`forceLoad` переопределен, и вызывает `loadInBackground`, поэтому запуск loader'a необходимо по прежнему осуществдять через вызов `forceLoad`)


```java
public class ExemplAsynkTaskLoader extends AsyncTaskLoader<ArrayList<String>> {

    public ExemplAsynkTaskLoader(Context context) {
        super(context);
    }

    //сюда помещаем рабочий код, то, что возвращается, колбэчится в onLoadFinished
    //без необходимости вызова deliverResult 
    @Override
    public ArrayList<String> loadInBackground() {
        return null;
    }

    //У класса AsyncTaskLoader есть метод отмены: cancelLoad. Отмененный лоадер 
    // по окончании работы вызовет уже не onLoadFinished, а onCanceled в AsyncTaskLoader.
    @Override
    public void onCanceled(ArrayList<String> data) {
        super.onCanceled(data);
    }
}

AsyncTaskLoader<ArrayList<String>> loader = new SampleAsynkTaskLoader(getActivity());

//ставит задержку между двумя последовательными вызовами одного лоадера
//Т.е. вы, например, поставили эту задержку в 10 000 мсек. Далее запускаете лоадер, он отрабатывает. 
//И вы сразу пытаетесь запустить его еще раз. Но он не запустится. Он отсчитает 10 сек 
//после окончания работы последнего запуска, а потом уже снова начнет работу.
loader.setUpdateThrottle(10000);
```

### ContentObserver
* [Android Developers ContentObserver](http://developer.android.com/reference/android/database/ContentObserver.html)
* [http://pritomkumar.blogspot.ru/2013/04/use-androids-contentobserver-in-your.html](http://pritomkumar.blogspot.ru/2013/04/use-androids-contentobserver-in-your.html)

Лоадеры умеют работать с объектами `ContentObserver`. Это такой объект, который сообщит вам, что интересующие вас данные изменились и имеет смысл их снова прочесть.

У лоадера есть своя реализация этого класса: `ForceLoadContentObserver`. Когда он получает уведомление о том, что данные были изменены, он действует в зависимости от состояния лоадера: 

* если лоадер в стартованном состоянии (`onStartLoading`), то вызывается метод `forceLoad`, который должен эти новые данные считать

* если же лоадер остановлен (`onStopLoading`), то ставится метка о том, что данные были изменены и лоадер при старте может эту метку прочесть и запустить все тот же `forceLoad` для чтения данных

```java
//Создаем экземпляр ForceLoadContentObserver и эмулируем ситуацию: 
//он через 5 сек сообщит нам о том, что данные изменились.
public void observerClick(View v) {
    Loader<String> loader = getLoaderManager().getLoader(LOADER_TIME_ID);
    final ContentObserver observer = loader.new ForceLoadContentObserver();
    v.postDelayed(new Runnable() {
      @Override
      public void run() {
        observer.dispatchChange(false);
      }
    }, 5000);
  }
```
```java
  @Override
  protected void onStartLoading() {
    super.onStartLoading();
     //читаем (и одновременно сбрасываем) метку методом takeContentChanged
     //Если метка говорит, что данные были изменены (true), то запускаем работу
    if (takeContentChanged())
      forceLoad();
  }
```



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