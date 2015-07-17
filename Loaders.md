**See also**
* [CursorLoader](https://github.com/ArtemMikhaylov/my/wiki/SQLite#cursorloader)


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

### BUGS, PROBLEMS

**NOTE !!! onLoadFinished calls twice using fragments** -----------------

http://stackoverflow.com/questions/11293441/android-loadercallbacks-onloadfinished-called-twice
http://stackoverflow.com/questions/14719814/onloadfinished-called-twice

Видимо андроидовский баг. Если поместить `initLoader` в `onResume`, то `onLoadFinished` срабатывает один раз(в `onCreate` , `onAvtivityCreated`  - 2 раза). Но тогда срабатывает дважды при создании фрагмента с нуля

Данный баг можно игнорировать, т.к. в большинстве случаев это приводит только к повторному установлению данных для адаптара. Или же можно решить данную проблему с помощью костылей(флагов)(приведено ниже в примере UNFO)

----------------------------

**Problem** `java.lang.IllegalStateException: Can not perform this action inside of onLoadFinished`

* https://groups.google.com/forum/#!topic/android-developers/dXZZjhRjkMk
* https://bugs.launchpad.net/collectionista/+bug/1262392
* http://stackoverflow.com/questions/22788684/can-not-perform-this-action-inside-of-onloadfinished

* [onLoadFinished AndroidDoc](https://developer.android.com/reference/android/app/LoaderManager.LoaderCallbacks.html#onLoadFinished(android.content.Loader%3CD%3E,%20D))

`public abstract FragmentTransaction beginTransaction ()`

Start a series of edit operations on the Fragments associated with this FragmentManager.

Note: A fragment transaction can only be created/committed prior to an activity saving its state. If you try to commit a transaction after `Activity.onSaveInstanceState()` (and prior to a following `Activity.onStart` or `Activity.onResume()`, you will get an error. This is because the framework takes care of saving your current fragments in the state, and if changes are made after the state is saved then they will be lost.

```java
// Uncomment this line and it will blow up
// getFragmentManager().beginTransaction().replace(R.id.main_details, fragment).commit();
    
// This will commitAllowingStateLoss is allowed from loaders
getFragmentManager().beginTransaction().replace(R.id.main_details, fragment).commitAllowingStateLoss();
```

Вообщем если комитить через commitAllowingStateLoss() исключение не выбрасывается, НО

на сколько я понял, если данный коммит поменяет состояние , то если активити будет пересоздаваться
то эти изменения будут утеряны (т.е Bundle savedState придет из сохраненного состаяния)
Другими словами если я не использую `onSaveInstanceState()`, то беспокоится не о чем.
Хотя хз...

[Fragment Transactions & Activity State Loss](http://www.androiddesignpatterns.com/2013/08/fragment-transaction-commit-state-loss.html)

**ДРУГОЕ РЕШЕНИЕ  -  ИСПОЛЬЗОВАТЬ HANDLER**

см решение для UNFO BaseActicity

* http://stackoverflow.com/questions/22788684/can-not-perform-this-action-inside-of-onloadfinished

This is a bug of android. To solve this, use a Handler to replace/add/call a Fragment inside of onLoadFinished like this:
```java
final int WHAT = 1;
Handler handler = new Handler(){
    @Override
    public void handleMessage(Message msg) {                    
        if(msg.what == WHAT) changeFragment(fragmentToLoad);            
    }
};
handler.sendEmptyMessage(WHAT);
```
`handler.post(Runnable)` works as well, and seems more concise. - comment

----------------------------------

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

