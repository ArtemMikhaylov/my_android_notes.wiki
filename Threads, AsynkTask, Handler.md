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
для 'Activity', во фрагментах 'getLoaderManager' в обоих случаях

```java
//параматрезированный тип - указывает, что будет возвращать лоадер
//после своей работы, c помощью вызова метода public void deliverResult (D data)
public class samplLoader extends Loader<String> {


    public samplLoader(Context context) {
        super(context);
    }

    @Override
    protected void onStartLoading() {  //вызывается при старте (onStart) Activity или фрагмента, 
        super.onStartLoading();        //к которому будет привязан Loader (не срабатывает при повороте экрана)
    }                                  //а так же при создании лоадера, если фрагмент(активити) уже стартован

    @Override
    protected void onStopLoading() {   //вызывается при остановке (onStop) Activity или фрагмента, 
        super.onStopLoading();         //к которому будет привязан Loader (не срабатывает при повороте экрана)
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

    ...
    if(isStarted()) //возвращает флаг, cтартован ли связанный фрагмент (флаг проставляется при выполнении onStartLoading()  onStopLoading())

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

**NOTE !!! onLoadFinished calls twice using fragments** 

http://stackoverflow.com/questions/11293441/android-loadercallbacks-onloadfinished-called-twice
http://stackoverflow.com/questions/14719814/onloadfinished-called-twice

Видимо андроидовский баг. Если поместить `initLoader` в `onResume`, то `onLoadFinished` срабатывает один раз(в `onCreate` , `onAvtivityCreated`  - 2 раза). Но тогда срабатывает дважды при создании фрагмента с нуля

Данный баг можно игнорировать, т.к. в большинстве случаев это приводит только к повторному установлению данных для адаптара. Или же можно решить данную проблему с помощью костылей(флагов)(приведено ниже в примере UNFO)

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

### Solution Loaders UNFO  

```java
public class BaseFragment extends Fragment {
.......
    protected void handleErrorOfLoading(BaseLoader loader) {
        switch (loader.getErrorCode()) {
            case 0:
                break;
            case ERR_INTERNET_IS_NEEDED:
                Toast.makeText(this, getResources().getString(R.string.required_internet_connection), Toast.LENGTH_LONG).show();
                break;
            case ERR_REQUEST_FAILURE:
                Toast.makeText(this, getResources().getString(R.string.error_loading_data), Toast.LENGTH_LONG).show();
                break;
            case ERR_SESSION_NO_EXIST:
//                callExit();
                break;
            case ERR_FROM_SERVER:
                if(loader.getErrorMessageFromServer() != null)
                    showDialog(loader.getErrorMessageFromServer());
                else
                    showDialog(getResources().getString(R.string.error));
                break;
        }
    }

}
```

**Простой пример (один лоадер по загрузке данных(всегда только с сервера))**

```java
public class EventsFragment extends BaseFragment implements SwipeRefreshLayout.OnRefreshListener, LoaderManager.LoaderCallbacks<ArrayList<Event>> {
    private ListView eventsList;
    private EventsAdapter adapter;
    private ArrayList<Event> events;

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_events, null);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        init();
        setListeners();
        getLoaderManager().initLoader(GET_EVENTS_LOADER, null, this);
    }

    private void init() {
        mActionBar.setTitle(R.string.list_of_events);
        swipeLayout = (SwipeRefreshLayout) getView().findViewById(R.id.swipe_container);
        setPullToRefresh(this);
        eventsList = (ListView) getView().findViewById(R.id.eventsList);
        adapter = new EventsAdapter(mActivity, events);
        eventsList.setAdapter(adapter);
    }

    private void setListeners() {
        eventsList.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                Intent intent = new Intent(mActivity, DetailEvent.class);
                intent.putExtra(KEY_EVENT, events.get(position));
                startActivity(intent);
            }
        });
    }

    @Override
    public void onRefresh() {
        getLoaderManager().restartLoader(GET_EVENTS_LOADER, null, this);
    }

    @Override
    public Loader<ArrayList<Event>> onCreateLoader(int id, Bundle args) {
        return new GetEventsLoader(mActivity);
    }

    @Override
    public void onLoadFinished(Loader<ArrayList<Event>> loader, ArrayList<Event> events) {
        this.events = events;
        showEvents();
        if(swipeLayout != null) swipeLayout.setRefreshing(false);
        handleErrorOfLoading((BaseLoader) loader);
    }

    @Override
    public void onLoaderReset(Loader<ArrayList<Event>> loader) {
    }

    private void showEvents() {
        if(adapter == null) {
            adapter = new EventsAdapter(mActivity, events);
            eventsList.setAdapter(adapter);
        } else {
            adapter.setData(events);
            adapter.notifyDataSetChanged();
        }
    }
}
```
```java
```java
public class BaseLoader<T> extends Loader<T> {
    protected int errorCode;
    protected String errorMessageFromServer;

    public BaseLoader(Context context) {
        super(context);
    }

    public int getErrorCode() {
        int tmpErrorCode = errorCode;
        errorCode = 0;
        return  tmpErrorCode;
    }

    public void setErrorMessageFromServer(String errorMessageFromServer) {
        this.errorMessageFromServer = errorMessageFromServer;
    }

    public String getErrorMessageFromServer() {
        String result = errorMessageFromServer;
        errorMessageFromServer = null;
        return result;
    }

    protected boolean isSuccess(String response) {
        boolean res = false;
        try {
            JSONObject jsonObject = new JSONObject(response);
            try {
                JSONObject main = jsonObject.getJSONObject("response");
                Integer result = main.getInt("result");
                if (result == 1) {
                    res = true;
                } else
                    errorMessageFromServer = main.getString("description");
            } catch (Exception ex) {
                try {
                    JSONObject err = jsonObject.getJSONObject("error");
                    errorMessageFromServer = err.getString("description");
                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
        } catch (Exception ex) {
            ex.printStackTrace();
        }
        return res;
    }
}
```
```

**Простой пример лоадера для вышеприведенного фрагмента**
```java
public class GetEventsLoader extends BaseLoader<ArrayList<Event>> {
    public static String GET_EVENTS = "get_events";
    private boolean isFirstStart;
    private ArrayList<Event> undeliveredResult;

    public GetEventsLoader(Context context) {
        super(context);
        isFirstStart = true;
    }

    /** срабатывает при onStart связанного фрагмента (кроме случая поворота экрана), или при создании лоадера(в т.ч. restartLoading()) если фрагмент уже стартован)  */
    @Override
    protected void onStartLoading() {
        super.onStartLoading();
        Log.d(LOG_TAG + LOG_LOADER, "GetEventsLoader onStartLoading. isFirstStart = " + isFirstStart);
        if(isFirstStart) {
            isFirstStart = false;
            forceLoad();
        } else if(undeliveredResult != null) {
            deliverResult(undeliveredResult);
            undeliveredResult = null;
        }
    }

    @Override
    public void forceLoad() {
        super.forceLoad();
        getEvents();
    }

    private void getEvents() {
        if(UnfoHelper.isNetworkConnected(getContext())) {
            requestForEvents();
        } else {
            errorCode = ERR_INTERNET_IS_NEEDED;
            deliverResult(new ArrayList<Event>());
        }
    }

    private void requestForEvents() {
        RequestParams params = new RequestParams();
        params.put("action", GET_EVENTS);
        params.put("lang", getLangParam());

        UnfoHttpClient.getInstance().getClient().get(API, params, new AsyncHttpResponseHandler() {

            @Override
            public void onSuccess(String s) {
                Log.d(LOG_TAG, s);
                if(isSuccess(s)) {
                    parseEvents(s);
                } else {
                    errorCode = ERR_FROM_SERVER;
                    sendResult(new ArrayList<Event>());
                }
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                if(s != null) Log.e(LOG_TAG + LOG_LOADER, "requestForEvents onFailuer: " + s);
                errorCode = ERR_REQUEST_FAILURE;
                sendResult(new ArrayList<Event>());
            }
        });
    }


    private void parseEvents(final String string) {
        new AsyncTask<String, Void, ArrayList<Event>>() {

            @Override
            protected ArrayList<Event> doInBackground(String... strings) {
                ArrayList<Event> events = new ArrayList<Event>();
                try {
                    events = Event.getEventsFromJson(strings[0]);
                } catch (Exception e) {
                    e.printStackTrace();
                }
                return events;
            }

            @Override
            protected void onPostExecute(ArrayList<Event> result) {
                sendResult(result);
            }

        }.execute(string);
    }

    private void sendResult(ArrayList<Event> res) {
        if(isStarted()) {          //возвращает флаг, cтартован ли связанный фрагмент (флаг проставляется при выполнении onStartLoading()  onStopLoading())
            deliverResult(res);
        } else {
            undeliveredResult = res;
        }
    }

}
```

**Пример решения проблемы с повторным onLoadFinished колбэком**
```java
public class ReportersFrament extends BaseFragment implements SwipeRefreshLayout.OnRefreshListener, LoaderManager.LoaderCallbacks<ArrayList<Reporter>> {
    private ListView reportersList;
    private SearchView searchView;
    private ArrayList<Reporter> data;
    private ReporterAdapter adapter;
    private Comparator<MemberOrReporter> comparator;
    private int currentListPosition;
    private int comporatorId;
    private String searchQuery;
    private boolean isFirstOnResume;
    private boolean ignoreOnLoadFinishedCall;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setHasOptionsMenu(true);
        isFirstOnResume = true;
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.members, null);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        initUI(savedInstanceState);
        setListeners();
    }

    private void initUI(Bundle savedInstanceState) {
        mActionBar.setTitle(R.string.reporters);
        swipeLayout = (SwipeRefreshLayout) getView().findViewById(R.id.swipe_container);
        setPullToRefresh(this);
        reportersList = (ListView) getView().findViewById(R.id.members_list);
        if(savedInstanceState != null) {
            swipeLayout.setRefreshing(savedInstanceState.getBoolean(KEY_IS_REFRESHING));
            currentListPosition = savedInstanceState.getInt(KEY_CURRENT_LIST_POSITION);
            setComparator(savedInstanceState.getInt(KEY_COMPORATOR_ID));
            searchQuery = savedInstanceState.getString(KEY_SEARCH_QUERY);
        }
    }

    private void setListeners() {
        reportersList.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
                UnfoHelper.currentMemberOrReporter = data.get(i);
                Intent detail = new Intent(mActivity, DetailMember.class);
                startActivity(detail);
            }
        });
    }

    /** инициализируем лоадер только при создании фрагмента (если поместить в onActivityCreated или ранее,
     * то баг с onLoadFinished, - вызывается дважды при поворотах экрана), в данном случае же хз почему
     * он вызывается дважды при создании фрагмента с нуля, чтобы не принимать два раза result используем флаг
     * ignoreOnLoadFinishedCall */
    @Override
    public void onResume() {
        super.onResume();
        if(isFirstOnResume) {
            initLoader();
            isFirstOnResume = false;
        }
    }

    private void initLoader() {
        Bundle bundle = new Bundle();
        bundle.putBoolean(KEY_IS_LOADING_FROM_SERVER, false);
        getLoaderManager().initLoader(GET_REPORTERS_LOADER, bundle, this);
    }

    /** если создание лоадера при создании фрагмента (а не в результате onRefresh), то проставляем флаг,
     * который позволит проигнорировать первый из 2-х вызовов onLoadFinished */
    @Override
    public Loader<ArrayList<Reporter>> onCreateLoader(int i, Bundle bundle) {
        Log.d(LOG_TAG + LOG_LOADER, "ReportersFragment onCreateLoader");
        if(isFirstOnResume) ignoreOnLoadFinishedCall = true;
        final GetReportersLoader loader = new GetReportersLoader(getActivity(), bundle.getBoolean(KEY_IS_LOADING_FROM_SERVER));
        if(swipeLayout != null) swipeLayout.setRefreshing(true);
        return loader;
    }

    @Override
    public void onLoadFinished(Loader<ArrayList<Reporter>> loader, ArrayList<Reporter> reporters) {
        Log.d(LOG_TAG + LOG_LOADER, "ReportersFragment onLoadFinished loader: " + loader.hashCode() + " Thread: " + Thread.currentThread() + " igonre = " + ignoreOnLoadFinishedCall);
        if(!ignoreOnLoadFinishedCall) {
            data = reporters;
            showReporters();
            if(swipeLayout != null) swipeLayout.setRefreshing(false);
            handleErrorOfLoading((BaseLoader) loader);
        } else {
            ignoreOnLoadFinishedCall = false;
        }
    }

    @Override
    public void onLoaderReset(Loader<ArrayList<Reporter>> arrayListLoader) {
    }

    @Override
    public void onRefresh() {
        Bundle bundle = new Bundle();
        bundle.putBoolean(KEY_IS_LOADING_FROM_SERVER, true);
        getLoaderManager().restartLoader(GET_REPORTERS_LOADER, bundle, this);   //метод restartLoader создает новый экземпляр лоадера
        currentListPosition = 0;
    }

    private void showReporters() {
        if(comparator == null) setComparator(comporatorId);
        if(comparator != null) Collections.sort(data, comparator);
        if(adapter == null) {
            adapter = new ReporterAdapter(mActivity, data);
            reportersList.setAdapter(adapter);
        } else {
            adapter.setArray(data);
            adapter.notifyDataSetChanged();
        }
        filterBySearchViewQueryAfterRefreshing();
        reportersList.setSelection(currentListPosition);
    }

    private void setComparator(int comparatorId) {
        this.comporatorId = comparatorId;
        switch (comparatorId) {
            case NAME_COMPORATOR:
                comparator = new NameComporator();
                break;
            case LOCATION_COMPORATOR:
                comparator = new LocationComporator();
                break;
            case COMPANY_COMPORATOR:
                comparator = new OrganizationComparator();
                break;
            default:
                break;
        }
    }

    /** при новой выгрузке необходимо вновь отфильтровать данные по SearchView query.
     * При повороте экрана сортировка пройдет в результате восстановления состояния SearchView, тк при повороте на момент onFinished searchView == null */
    private void filterBySearchViewQueryAfterRefreshing() {
        if(searchView != null && searchView.getQuery() != null && !TextUtils.isEmpty(searchView.getQuery().toString()))
            adapter.getFilter(searchView.getQuery().toString());
    }



    @Override
    public void onCreateOptionsMenu(Menu menu, MenuInflater inflater) {
        inflater.inflate(R.menu.search_sort_menu, menu);
        MenuItem searchItem = menu.findItem(R.id.action_search);
        searchView = (SearchView) MenuItemCompat.getActionView(searchItem);
        searchView.setQueryHint(getResources().getString(R.string.search));
        setSearchListener();
        restoreSearchQuery(searchItem);
        super.onCreateOptionsMenu(menu, inflater);
    }

    /** восстанавливаем состояние SearchView после поворота экрана */
    private void restoreSearchQuery(MenuItem item) {
        if(searchView != null && searchQuery != null && !TextUtils.isEmpty(searchQuery)) {
            MenuItemCompat.expandActionView(item);
            searchView.setQuery(searchQuery, false);
        }
    }

    private void setSearchListener() {
        searchView.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
            @Override
            public boolean onQueryTextChange(String s) {
                if(!TextUtils.isEmpty(s)) comporatorId = -1;   //потому что из-за взаимодействия с SearchView, когда юзер вызовет диалог сортировки, не известно как будет отсортирован список
                try {
                    adapter.getFilter(s.toString());
                } catch (Exception ex) {
                    ex.printStackTrace();
                }
                return false;
            }

            @Override
            public boolean onQueryTextSubmit(String query) {
                InputMethodManager imm = (InputMethodManager) mActivity.getSystemService(Context.INPUT_METHOD_SERVICE);
                imm.hideSoftInputFromWindow(searchView.getWindowToken(), 0);
                return false;
            }
        });
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.action_sort:
                showSortDialog();
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }

    private void showSortDialog() {
        AlertDialog.Builder dialogBuilder = new AlertDialog.Builder(mActivity);
        dialogBuilder.setTitle(R.string.sort_dialog_title);
        String[] sortItems = {getResources().getString(R.string.order_by_name), getResources().getString(R.string.order_by_city), getResources().getString(R.string.order_by_organization)};
        dialogBuilder.setSingleChoiceItems(sortItems, comporatorId, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Log.d("myLogs", "wich = " + which);
                setComparator(which);
                showReporters();
                dialog.dismiss();
            }
        });
        dialogBuilder.create().show();
    }

    /** сохраняем сортировку, статус обновления, запрос SearchView, позицию ListView */
    @Override
    public void onSaveInstanceState(Bundle outState) {
        outState.putInt(KEY_COMPORATOR_ID, comporatorId);
        outState.putBoolean(KEY_IS_REFRESHING, swipeLayout.isRefreshing());
        if(searchView != null && searchView.getQuery() != null) {
            outState.putString(KEY_SEARCH_QUERY, searchView.getQuery().toString());
            searchView.setQuery("", false); //потому что в противном случае данные, которые не попали в фильтр, куда-то пропадают в принципе  хз хз, пока так пусть будет
        }
        if(swipeLayout.isRefreshing())
            outState.putInt(KEY_CURRENT_LIST_POSITION, 0);
        else
            outState.putInt(KEY_CURRENT_LIST_POSITION, reportersList.getFirstVisiblePosition());
        super.onSaveInstanceState(outState);
    }

    /** searchView не сохраняет строку когда фрагмент уходит в бэкграунд. Фиксим это с помощью onStop() onStart() */
    @Override
    public void onStart() {
        super.onStart();
        if(searchView != null && searchQuery != null && !TextUtils.isEmpty(searchQuery))
            searchView.setQuery(searchQuery, false);
    }

    @Override
    public void onStop() {
        super.onStop();
        if(searchView != null && searchView.getQuery() != null && !TextUtils.isEmpty(searchQuery))
            searchQuery = searchView.getQuery().toString();
    }

    @Override
    public int getFragmentId() {
        return REPORTERS;
    }
}
```
**Лоадер с параметром БД или Сервер**
```java
public class GetReportersLoader extends BaseLoader<ArrayList<Reporter>> {
    public static String GET_REPORTERS = "get_reporters";
    private Context context;
    private boolean isLoadingFromServer;
    private boolean isFirstStart;
    private ArrayList<Reporter> data;

    public GetReportersLoader(Context context, boolean isLoadingFromServer) {
        super(context);
        Log.d(LOG_TAG + LOG_LOADER, "GetReportersLoader CONSTRUCTOR");
        this.context = context;
        this.isLoadingFromServer = isLoadingFromServer;
        isFirstStart = true;
    }

    /** срабатывает при onStart связанного фрагмента (кроме случая поворота экрана), или при создании лоадера (restartLoader)
     * проверяем data на случай, если выгрузка еще не закончилась, а фрагмент ушел в бэкграунд, чтобы
     * при onStart Fragment ему был отправлен результат. (при поворотах отправляется автоматически) */
    @Override
    protected void onStartLoading() {
        super.onStartLoading();
        Log.d(LOG_TAG + LOG_LOADER, "GetReportersLoader onStartLoading. isFirstStart = " + isFirstStart);
        if(isFirstStart) {
            isFirstStart = false;
            forceLoad();
        } else if(data != null) {
            deliverResult(data);
            data = null;
        }
    }

    @Override
    public void forceLoad() {
        super.forceLoad();
        Log.d(LOG_TAG + LOG_LOADER, "GetReportersLoader forceLoad. isLoadingFromServer = " + isLoadingFromServer);
        if(isLoadingFromServer) {
            getReportersFromServer();
        } else {
            getReportersFromDB();
        }
    }

    private void getReportersFromDB() {
        ArrayList<Reporter> reporters = DataSource.getAllReporters();
        if(reporters.size() < 1) {
            getReportersFromServer();
        } else {
            deliverResult(reporters);
        }
    }

    private void getReportersFromServer() {
        if(UnfoHelper.isNetworkConnected(context)) {
            requestForReporters();
        } else {
            errorCode = ERR_INTERNET_IS_NEEDED;
            deliverResult(DataSource.getAllReporters());
        }
    }

    private void requestForReporters() {
        RequestParams params = new RequestParams();
        params.put("action", GET_REPORTERS);
        //  params.put("action_id", UnfoHelper.tmp_user.id_action.toString());
        //  params.put("session_id", UnfoHelper.tmp_user.session);
        if(UnfoHelper.isRusLocation(context))
            params.put("lang", "ru");
        else
            params.put("lang", "en");

        UnfoHttpClient.getInstance().getClient().get(API, params, new AsyncHttpResponseHandler() {

            @Override
            public void onSuccess(String s) {
                Log.d(LOG_TAG, s);
                parseReporters(s);
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                if(s != null) Log.e(LOG_TAG + LOG_LOADER, "requestForReporters onFailuer: " + s);
                errorCode = ERR_REQUEST_FAILURE;
                if(isStarted()) {
                    deliverResult(DataSource.getAllReporters());
                } else {
                    data = DataSource.getAllReporters();
                }

            }
        });
    }


    private void parseReporters(final String string) {
        new AsyncTask<String, Void, ArrayList<Reporter>>() {

            @Override
            protected ArrayList<Reporter> doInBackground(String... strings) {
                ArrayList<Reporter> reporters = null;
                try {
                    reporters = Reporter.createReportersFromJson(strings[0]);
                } catch (Exception e) {
                    e.printStackTrace();
                }
                return reporters;
            }

            @Override
            protected void onPostExecute(ArrayList<Reporter> result) {
                if(isStarted()) {
                    deliverResult(result);
                } else {
                    data = result;
                }
            }

        }.execute(string);
    }

}
```