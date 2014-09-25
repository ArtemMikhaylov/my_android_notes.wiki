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

### Solution Loaders UNFO  

```java
public abstract class BaseLoader<T> extends Loader<T> {
    protected int errorCode;
    protected String errorMessageFromServer;
    protected T undeliveredResult;

    public BaseLoader(Context context) {
        super(context);
    }

    /** обалочка для он deliverResult(); т.к. он не отправляет результат, если связанный фрагмент не в started состоянии
     *  нам нужно вернуть резултат, когда фрагмент вернется в состояние started (см onStartLoading()) */
    protected void sendResult(T res) {
        if(isStarted()) {          //возвращает флаг, cтартован ли связанный фрагмент (флаг проставляется при выполнении onStartLoading()  onStopLoading())
            deliverResult(res);
        } else {
            undeliveredResult = res;
        }
    }

    @Override
    protected void onStartLoading() {
        super.onStartLoading();
        if (undeliveredResult != null) {
            deliverResult(undeliveredResult);
            undeliveredResult = null;
        }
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
    ....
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

```java
public abstract class BaseGetDataLoader<T> extends BaseLoader<ArrayList<T>> {
    protected boolean isFirstStart;
    protected boolean isLoadingFromServer;

    public BaseGetDataLoader(Context context,  boolean isLoadingFromServer) {
        super(context);
        this.isLoadingFromServer = isLoadingFromServer;
        isFirstStart = true;
    }

    /** необходимо выгрузить данные при первом старте связанного фрагмента */
    @Override
    protected void onStartLoading() {
        super.onStartLoading();
        if(isFirstStart) {
            isFirstStart = false;
            forceLoad();
        }
    }

    @Override
    public void forceLoad() {
        super.forceLoad();
        if(isLoadingFromServer) {
            getDataFromServer();
        } else {
            getDataFromDB();
        }
    }

    protected void getDataFromDB() {
        ArrayList<T> data = requestToDB();
        if(data.size() < 1) {
            getDataFromServer();
        } else {
            deliverResult(data);
        }
    }

    private void getDataFromServer() {
        if(UnfoHelper.isNetworkConnected(getContext())) {
            requestToServer();
        } else {
            errorCode = ERR_INTERNET_IS_NEEDED;
            deliverResult(requestToDB());
        }
    }

    protected abstract void requestToServer();

    protected abstract ArrayList<T> requestToDB();
}
```

Пример реализации BaseGetDataLoader
```java
public class GetSpeakersLoader extends BaseGetDataLoader<Speaker> {
    public static String GET_SPEAKERS = "get_reporters";

    public GetSpeakersLoader(Context context, boolean isLoadingFromServer) {
        super(context, isLoadingFromServer);
    }

    @Override
    protected void requestToServer() {
        RequestParams params = new RequestParams();
        params.put("action", GET_SPEAKERS);
        params.put("lang", getLangParam());

        UnfoHttpClient.getInstance().getClient().get(API, params, new AsyncHttpResponseHandler() {

            @Override
            public void onSuccess(String s) {
                Log.d(LOG_TAG, s);
                if(isSuccess(s)) {
                    parseSpeakers(s);
                } else {
                    errorCode = ERR_FROM_SERVER;
                    sendResult(DataSource.getAllSpeakers());
                }
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                if(s != null) Log.e(LOG_TAG + LOG_LOADER, "requestForSpeakers onFailuer: " + s);
                errorCode = ERR_REQUEST_FAILURE;
                sendResult(DataSource.getAllSpeakers());
            }
        });
    }

    @Override
    protected ArrayList<Speaker> requestToDB() {
        return DataSource.getAllSpeakers();
    }

    private void parseSpeakers(final String string) {
        new AsyncTask<String, Void, ArrayList<Speaker>>() {

            @Override
            protected ArrayList<Speaker> doInBackground(String... strings) {
                ArrayList<Speaker> speakers = new ArrayList<Speaker>();
                try {
                    speakers = Speaker.createReportersFromJson(strings[0]);
                } catch (Exception e) {
                    e.printStackTrace();
                }
                return speakers;
            }

            @Override
            protected void onPostExecute(ArrayList<Speaker> result) {
                sendResult(result);
            }

        }.execute(string);
    }

}
```

```java
public abstract class BaseSimpleRequestLoader extends BaseLoader<Boolean> {

    public BaseSimpleRequestLoader(Context context) {
        super(context);
    }

    @Override
    public void forceLoad() {
        super.forceLoad();
        if(UnfoHelper.isNetworkConnected(getContext())) {
            requestToServer();
        } else {
            errorCode = ERR_INTERNET_IS_NEEDED;
            sendResult(false);
        }
    }

    protected abstract void requestToServer();

}
```

Пример реализации BaseSimpleRequestLoader
```java
public class AddSpeechLoader extends BaseSimpleRequestLoader {
    public static final String ADD_PLAN = "add_plan";
    private Speech speech;
    private User user;

    //лучше в конструктор передовать Bundle args, и уже здесь разбирать, тогда меньше кода в Activity
    public AddSpeechLoader(Context context, Speech speech, User user) {
        super(context);
        this.speech = speech;
        this.user = user;
    }

    @Override
    protected void requestToServer() {
        RequestParams params = new RequestParams();
        params.put("action", ADD_PLAN);
        if(user != null)
            params.put("session_id", user.getSession());
        params.put("id_event", String.valueOf(speech.id));

        UnfoHttpClient.getInstance().getClient().get(API, params, new AsyncHttpResponseHandler() {

            @Override
            public void onSuccess(String s) {
                Log.d(LOG_TAG, s);
                if(isSuccess(s)) {
                    speech.my_event = 1;
                    Speech.updateSpeech(speech);
                    sendResult(true);
                } else {
                    errorCode = ERR_FROM_SERVER;
                    sendResult(false);
                }
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                if(s != null) Log.e(LOG_TAG, "requestAddSpeechToSchedule onFailuer: " + s);
                errorCode = ERR_REQUEST_FAILURE;
                sendResult(false);
            }
        });
    }

}
```

Сторона Activity

```java
public class BaseActivity extends ActionBarActivity implements LoginRequiredDialog.OnClickListener {
   ...
    public void handleErrorOfLoading(BaseLoader loader) {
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
                exit();
                break;
            case ERR_FROM_SERVER:
                if(loader.getErrorMessageFromServer() != null && !TextUtils.isEmpty(loader.getErrorMessageFromServer())) {
                    Message msg = new Message();
                    msg.what = SIMPL_DIALOG;
                    msg.obj = loader.getErrorMessageFromServer();
                    showingDialogsHandler.sendMessage(msg);
                } else
                    Toast.makeText(this, getResources().getString(R.string.error), Toast.LENGTH_LONG).show();
                break;
        }
    }

    public Handler showingDialogsHandler = new Handler() {   //баг андроидовский, при вызове DialogFragment на onLoadFinised приложение падает
        @Override
        public void handleMessage(Message msg) {
            switch (msg.what) {
                case SIMPL_DIALOG:
                    showSimpleDialog((String) msg.obj);
                    break;
            }
        }
    };
...
}
```

Фрагмент использующий GetDataLoader
```java
public class SpeakersFragment extends BaseFragment implements SwipeRefreshLayout.OnRefreshListener, LoaderManager.LoaderCallbacks<ArrayList<Speaker>> {
    private ListView speakersList;
    private SearchView searchView;
    private ArrayList<Speaker> data;
    private SpeakersAdapter adapter;
    private Comparator<MemberOrSpeaker> comparator;
    private int currentListPosition;
    private int comporatorId;
    private String searchQuery;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setHasOptionsMenu(true);
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_members, null);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        initUI(savedInstanceState);
        setListeners();
        initLoader();
    }

    private void initUI(Bundle savedInstanceState) {
        mActionBar.setTitle(R.string.reporters);
        swipeLayout = (SwipeRefreshLayout) getView().findViewById(R.id.swipe_container);
        setPullToRefresh(this);
        speakersList = (ListView) getView().findViewById(R.id.members_list);
        if(savedInstanceState != null) {
            swipeLayout.setRefreshing(savedInstanceState.getBoolean(KEY_IS_REFRESHING));
            currentListPosition = savedInstanceState.getInt(KEY_CURRENT_LIST_POSITION);
            setComparator(savedInstanceState.getInt(KEY_COMPORATOR_ID));
            searchQuery = savedInstanceState.getString(KEY_SEARCH_QUERY);
        }
    }

    private void setListeners() {
        speakersList.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
                Intent detail = new Intent(mActivity, DetailMember.class);
                detail.putExtra("reporter", data.get(i));
                startActivity(detail);
            }
        });
    }

    private void initLoader() {
        Bundle bundle = new Bundle();
        bundle.putBoolean(KEY_IS_LOADING_FROM_SERVER, false);
        getLoaderManager().initLoader(GET_SPEAKERS_LOADER, bundle, this);
    }

    @Override
    public Loader<ArrayList<Speaker>> onCreateLoader(int i, Bundle bundle) {
        Log.d(LOG_TAG + LOG_LOADER, "ReportersFragment onCreateLoader");
        final GetSpeakersLoader loader = new GetSpeakersLoader(getActivity(), bundle.getBoolean(KEY_IS_LOADING_FROM_SERVER));
        if(swipeLayout != null) swipeLayout.setRefreshing(true);
        return loader;
    }

    @Override
    public void onLoadFinished(Loader<ArrayList<Speaker>> loader, ArrayList<Speaker> reporters) {
        data = reporters;
        showSpeakers();
        if(swipeLayout != null) swipeLayout.setRefreshing(false);
        mActivity.handleErrorOfLoading((BaseLoader) loader);
    }

    @Override
    public void onLoaderReset(Loader<ArrayList<Speaker>> arrayListLoader) {
    }

    @Override
    public void onRefresh() {
        Bundle bundle = new Bundle();
        bundle.putBoolean(KEY_IS_LOADING_FROM_SERVER, true);
        getLoaderManager().restartLoader(GET_SPEAKERS_LOADER, bundle, this);   //метод restartLoader создает новый экземпляр лоадера
        currentListPosition = 0;
    }

    private void showSpeakers() {
        if(comparator == null) setComparator(comporatorId);
        if(comparator != null) Collections.sort(data, comparator);
        if(adapter == null) {
            adapter = new SpeakersAdapter(mActivity, data);
            speakersList.setAdapter(adapter);
        } else {
            adapter.setArray(data);
            adapter.notifyDataSetChanged();
        }
        filterBySearchViewQueryAfterRefreshing();
        speakersList.setSelection(currentListPosition);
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
                showSpeakers();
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
            outState.putInt(KEY_CURRENT_LIST_POSITION, speakersList.getFirstVisiblePosition());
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
        return SPEAKERS;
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

**Много разовых запросов (не загрузка данных, а выполнение запросов) **
```java
private void initLoaders() {
        LoaderManager loaderManager = getSupportLoaderManager();
        loaderManager.initLoader(ADD_SPEECH_LOADER, null, this);
        loaderManager.initLoader(DEL_SPEECH_LOADER, null, this);
        loaderManager.initLoader(MARK_SPEECH_LOADER, null, this);
    }

 @Override
    public Loader<Boolean> onCreateLoader(int id, Bundle args) {
        Loader<Boolean> loader = null;
        switch (id) {
            case ADD_SPEECH_LOADER:
                loader = new AddSpeechLoader(context, speech,DataSource.getCurrentUser());
                break;
            case DEL_SPEECH_LOADER:
                loader = new DelSpeechLoader(context, speech);
                break;
            case MARK_SPEECH_LOADER:
                if (args != null)
                    loader = new MarkSpeechLoader(context, speech, args.getInt(KEY_RATING), args.getString(KEY_COMMENT));
                else
                    loader = new MarkSpeechLoader(context, speech);
                break;
        }
        return loader;
    }

    @Override
    public void onLoadFinished(Loader<Boolean> loader, Boolean result) {
        if (result) {
            switch (loader.getId()) {
                case ADD_SPEECH_LOADER:
                    speech.my_event = 1;
                    isSpeechInMySchedule = true;
                    setVisibilitiesDependsOnEventInScheduleOrNot();
                    break;
                case DEL_SPEECH_LOADER:
                    speech.my_event = 0;
                    isSpeechInMySchedule = false;
                    setVisibilitiesDependsOnEventInScheduleOrNot();
                    break;
                case MARK_SPEECH_LOADER:
                    btnRate.setBackgroundResource(R.drawable.orange_button);
                    speech.my_rating = ((MarkSpeechLoader) loader).getMark();
                    break;
                default:
                    break;
            }
        } else {
            handleErrorOfLoading((BaseLoader) loader);
        }
        getLoaderManager().destroyLoader(loader.getId());  //не нужно получать результат разовых действий при каждом повороте экрана
        if (progressDialog != null && progressDialog.isShowing()) progressDialog.dismiss();
    }

    @Override
    public void onLoaderReset(Loader<Boolean> loader) {
    }

    private void executeLoader(int loaderId, Bundle args) {
        progressDialog = ProgressDialog.show(context, getResources().getString(R.string.request_to_the_server), getResources().getString(R.string.please_wait), true, true);
        switch (loaderId) {
            case ADD_SPEECH_LOADER:
                getSupportLoaderManager().restartLoader(ADD_SPEECH_LOADER, null, this).forceLoad();
                break;
            case DEL_SPEECH_LOADER:
                getSupportLoaderManager().restartLoader(DEL_SPEECH_LOADER, null, this).forceLoad();
                break;
            case MARK_SPEECH_LOADER:
                getSupportLoaderManager().restartLoader(MARK_SPEECH_LOADER, args, this).forceLoad();
                break;
            default:
                progressDialog.dismiss();
                break;
        }
    }
```