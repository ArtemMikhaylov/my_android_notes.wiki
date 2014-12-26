### Fragments

* [Documentation guide fragments](http://developer.android.com/guide/components/fragments.html)
* [fragments-lifecycle startandroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/174-urok-104-android-3-fragments-lifecycle.html)
* [StackOverFlow Fragment Detached From Activity](http://stackoverflow.com/questions/11631408/android-fragment-getactivity-sometime-returns-null)
* [Klimov Fragments](http://developer.alexanderklimov.ru/android/theory/fragments.php)

Чтобы в старой версии `Android` использовать фрагменты из `Support Library`, нам необходимо использовать не стандартное `Activity`, а также из библиотеки – `android.support.v4.app.FragmentActivity`.
`FragmentActivity` использует метод `getSupportFragmentManager` (а не `getFragmentManager`) для получения `FragmentManager`.

LiviCycle
```java
onAttach(Activity activity)  //фрагмент прикреплен к Activity и получает ссылку на него. В дальнейшем мы всегда можем получить ссылку на Activity, вызвав метод getActivity()
onCreate(Bundle savedInstanceState)  //это аналог метода onCreate у Activity, но здесь мы пока не имеет доступа к UI-элементам
View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)
onActivityCreated(Bundle savedInstanceState)  //о том, что Activity создано и можно работать с UI-элементами
onStart()
onResume()
onPause()
onStop()
onDestroyView()  //View, которое мы создавали в onCreateView, более недоступно
onDestroy()  //аналог метода onDestroy у Activity
onDetach()  //фрагмент отсоединен от Activity


```

```java

Смотрим логи:

Fragment1 onAttach
Fragment1 onCreate
Fragment1 onCreateView
Fragment2 onAttach
Fragment2 onCreate
Fragment2 onCreateView
MainActivity onCreate
Fragment1 onActivityCreated
Fragment2 onActivityCreated
MainActivity onStart
Fragment1 onStart
Fragment2 onStart
MainActivity onResume
Fragment1 onResume
Fragment2 onResume

Жмем кнопку назад – закрываем приложение:

Fragment1 onPause
Fragment2 onPause
MainActivity onPause
Fragment1 onStop
Fragment2 onStop
MainActivity onStop
Fragment1 onDestroyView
Fragment1 onDestroy
Fragment1 onDetach
Fragment2 onDestroyView
Fragment2 onDestroy
Fragment2 onDetach
MainActivity onDestroy

```

```java
public static class ExampleFragment extends Fragment {
    @Override   //аналог метода setContentView у Activity
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.example_fragment, container, false);
       //return inflater.inflate(R.layout.fragment2, null) ;
    }
}
```

The `container` parameter passed to `onCreateView()` is the parent `ViewGroup` (from the activity's layout) in which your fragment layout will be inserted. The `savedInstanceState` parameter is a `Bundle` that provides data about the previous instance of the fragment

Note: If your fragment is a subclass of `ListFragment`, the default implementation returns a `ListView` from `onCreateView()`, so you don't need to implement it.

There are two ways you can add a fragment to the activity layout:

1) Declare the fragment inside the activity's layout file

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <fragment android:name="com.example.news.ArticleListFragment"
            android:id="@+id/list"
            android:layout_weight="1"
            android:layout_width="0dp"
            android:layout_height="match_parent" />
    <fragment android:name="com.example.news.ArticleReaderFragment"
            android:id="@+id/viewer"
            android:layout_weight="2"
            android:layout_width="0dp"
            android:layout_height="match_parent" />
</LinearLayout>
```

2) Or, programmatically add the fragment to an existing ViewGroup

```java
FragmentManager fragmentManager = getFragmentManager()
FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
ExampleFragment fragment = new ExampleFragment();
fragmentTransaction.add(R.id.fragment_container, fragment);  //first argument is the ViewGroup in which the fragment should be placed
fragmentTransaction.commit();
```

```java
//Fragment findFragmentById (int id)    //принимает id компонента fragment (если фрагмент статический) или id контейнера (если динамический).
fragmentManager.findFragmentById() // (for fragments that provide a UI in the activity layout) 
// Fragment findFragmentByTag (String tag)
fragmentManager.findFragmentByTag() // (for fragments that do or don't provide a UI).
popBackStack()  //Pop fragments off the back stack (simulating a Back command by the user)
void addOnBackStackChangedListener (FragmentManager.OnBackStackChangedListener listener) //Register a listener for changes to the back stack

fragmentTransaction. FragmentTransaction add (int containerViewId, Fragment fragment, String tag)
fragmentTransaction. FragmentTransaction add (Fragment fragment, String tag)
fragmentTransaction. FragmentTransaction remove (Fragment fragment)
fragmentTransaction. FragmentTransaction replace (int containerViewId, Fragment fragment, String tag)
//replaces whatever fragment (if any) is currently in the layout container identified by the R.id.fragment_container ID
fragmentTransaction. FragmentTransaction replace (int containerViewId, Fragment fragment)
fragmentTransaction. FragmentTransaction addToBackStack (String name) //name - An optional name for this back stack state, or null.


// For each fragment transaction, you can apply a transition animation, by calling setTransition() before you commit.
FragmentTransaction setTransition (int transit)

fragmentTransaction.commit() //to apply the transaction to the activity

View listView = getActivity().findViewById(R.id.list);

//Likewise, your activity can call methods in the fragment by acquiring a reference to the Fragment from FragmentManager, using findFragmentById() or findFragmentByTag().

//Методы Fragment
public View getView ()  //returns The fragment's root view, or null if it has no layout.
public final Activity getActivity ()  //Return the Activity this fragment is currently associated with
public final boolean isAdded ()  //Return true if the fragment is currently added to its activity.
```

Взаимодействие с activity и между собой через activity, используя listener

```java

public static class FragmentA extends ListFragment {

    OnArticleSelectedListener mListener;
    ...
    @Override
    public void onAttach(Activity activity) {
        super.onAttach(activity);
        try {
            mListener = (OnArticleSelectedListener) activity;
        } catch (ClassCastException e) {
            throw new ClassCastException(activity.toString() + " must implement OnArticleSelectedListener");
        }
    }
    ...    

    ...
    // Container Activity must implement this interface
    public interface OnArticleSelectedListener {
        public void onArticleSelected(Uri articleUri);
    }
    ...

    ...
    @Override
    public void onListItemClick(ListView l, View v, int position, long id) {
        // Append the clicked item's row ID with the content provider Uri
        Uri noteUri = ContentUris.withAppendedId(ArticleColumns.CONTENT_URI, id);
        // Send the event and Uri to the host activity
        mListener.onArticleSelected(noteUri);
    }
    ...
}


public class MyActivity extends ActionBarActivity implements OnArticleSelectedListener {

```
### не очень важные пояснения
If you add multiple changes to the transaction (such as another add() or remove()) and call addToBackStack(), then all changes applied before you call commit() are added to the back stack as a single transaction and the Back button will reverse them all together.

However, you can also use a fragment to provide a background behavior for the activity without presenting additional UI.

To add a fragment without a UI, add the fragment from the activity using add(Fragment, String) (supplying a unique string "tag" for the fragment, rather than a view ID). This adds the fragment, but, because it's not associated with a view in the activity layout, it does not receive a call to onCreateView(). So you don't need to implement that method.

Supplying a string tag for the fragment isn't strictly for non-UI fragments—you can also supply string tags to fragments that do have a UI—but if the fragment does not have a UI, then the string tag is the only way to identify it. If you want to get the fragment from the activity later, you need to use `findFragmentByTag()`.

### Пересоздание фрагментов, поворот экрана

Фрагменты, так же как и Activity могут сохранять данные при своем пересоздании, например при смене экрана. Для записи используется метод `onSaveInstanceState`. А прочесть данные можно из `Bundle` в методах `onCreate`, `onCreateView` или `onActivityCreated`.

А чтобы при пересоздании сохранить сам объект класса `Fragment`, используйте метод `setRetainInstance`. Если передать в него true, то при пересоздании фрагмента не будут вызваны методы onDestroy и onCreate, и не будет создан новый экземпляр класса Fragment.  (`setReainInstance` не используется с Loader'ами, и не работает при использовании getChildFragmentManager'a)

### Adding items to the Action Bar

### Fragment in Fragment in Fragment ...

**Проблема** если фрагменты во фрагментах, то обращение идет к предыдущему фрагменту, вмемсто текущего.

Чтобы такого не было, нужно во фрагментах для управления вложенными фрагментами вызывать не `getFragmentManager()`  а  `getChildFragmentManager()`


**NOTE:** Атрибут `onClick` в элементе фрагмента, который мы привыкли использовать для кнопки, здесь не прокатит. Указанный в этом атрибуте метод, будет вызван в `Activity`, а не в фрагменте.

**ATTANTION NOTE**  `onActivityResult` срабатывает сначала в  хостовом `activity`, и только затем во фрагменте !!!  Поэтому ВАЖНО, чтобы `onActivityResult` в хостовом `Activity` вызывал родительские метод,  чтоб тот запустил метод во фрагменте. А так же это нужно учитывать для того, чтобы не делать какие-либо лишние действия. То же самое касается `onOptionsItemSelected`

**ATTANTION NOTE Using TABs** 
```java
//у fragmentTransaction не нужно вызывать commit()  !!!
@Override
    public void onTabSelected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
```  

### ATTANTION  AsynkTask in Fragment, and getActivity or getResourses

Also is good practice in fragments before getActivity() call if (isAdded), this allow avoid NPE in fragments, when fragment detached from activity.

```java
@Override
public void onTaskComplete(List<Feed> result) {

    progress.setVisibility(View.GONE);
    progress.setIndeterminate(false);
    list.setVisibility(View.VISIBLE);

    if (isAdded()) {

        adapter = new FeedAdapter(getActivity(), R.layout.feed_item, result);
        list.setAdapter(adapter);
        adapter.notifyDataSetChanged();
    }

}
```

If we open fragment and push task and then press back fast to return in previous activity, when task will finish, it trying to access to activity in postExecety calling getActivity() method, but activity already detached . If this block not exists
```java
if (isAdded())
```
application crashes.


### ListFragment note
устанавливаем надпись в центр, если ничего не загрузится.
```java
setEmptyText(getResources().getString(R.string.error));
```

### Tabs, ViewPager

[AndroidDevelopers Creating Swipe Views with Tabs](http://developer.android.com/training/implementing-navigation/lateral.html)

**NOTE onResume() , setUserVisibleHint(boolean isVisibleToUser)** 

`onResume` срабатывает сразу и у текущего фрагмента, и у обоих соседних. Хотя к активити added только текущий.
есть метод в фрагменте 
```java
//судя по всему срабатывает при каждой смене позиции фрагмента в пэйджере
@Override
    public void setUserVisibleHint(boolean isVisibleToUser) {
        super.setUserVisibleHint(isVisibleToUser);
//isVisibleToUser true if this fragment's UI is currently visible to the user (default), false if it is not.
```

### FragmentPagerAdapter  vs FragmentStatePagerAdapter

**ЕСЛИ ВЫЛЕТАЕТ !!! НУЖНО ПОПРОБОВАТЬ ПОМЕНЯТЬ ОДИН НА ДРУГОЙ**
ХЗ, чисто эксперементально использую тот, с которым не вылетает, то один то другой


**issue** вылетает с таким логом при повороте экрана в TimePlanner, если использовать  `FragmentStatePagerAdapter`.  Там `ViewPager` в nested фрагменте. который соответственно не `setRetainInstance`, 
родительский  `fragment` `setRetainInstance(true)`

```xml
Process: com.divergent.timeplanner, PID: 358
    java.lang.RuntimeException: Unable to start activity ComponentInfo{com.divergent.timeplanner/com.divergent.timeplanner.activities.MainActivity}: java.lang.NullPointerException
            at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2305)
            at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2363)
            at android.app.ActivityThread.handleRelaunchActivity(ActivityThread.java:3924)
            at android.app.ActivityThread.access$1000(ActivityThread.java:161)
            at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1271)
            at android.os.Handler.dispatchMessage(Handler.java:102)
            at android.os.Looper.loop(Looper.java:157)
            at android.app.ActivityThread.main(ActivityThread.java:5356)
            at java.lang.reflect.Method.invokeNative(Native Method)
            at java.lang.reflect.Method.invoke(Method.java:515)
            at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:1265)
            at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1081)
            at dalvik.system.NativeStart.main(Native Method)
     Caused by: java.lang.NullPointerException
            at android.support.v4.app.FragmentManagerImpl.getFragment(FragmentManager.java:579)
            at android.support.v4.app.FragmentStatePagerAdapter.restoreState(FragmentStatePagerAdapter.java:211)
            at android.support.v4.view.ViewPager.onRestoreInstanceState(ViewPager.java:1286)
            at android.view.View.dispatchRestoreInstanceState(View.java:13632)
            at android.view.ViewGroup.dispatchRestoreInstanceState(ViewGroup.java:2832)
            at android.view.ViewGroup.dispatchRestoreInstanceState(ViewGroup.java:2838)
            at android.view.View.restoreHierarchyState(View.java:13610)
            at android.support.v4.app.Fragment.restoreViewState(Fragment.java:449)
            at android.support.v4.app.FragmentManagerImpl.moveToState(FragmentManager.java:964)
            at android.support.v4.app.FragmentManagerImpl.moveToState(FragmentManager.java:1121)
            at android.support.v4.app.FragmentManagerImpl.moveToState(FragmentManager.java:1103)
            at android.support.v4.app.FragmentManagerImpl.dispatchActivityCreated(FragmentManager.java:1901)
            at android.support.v4.app.FragmentActivity.onStart(FragmentActivity.java:567)
            at android.app.Instrumentation.callActivityOnStart(Instrumentation.java:1189)
            at android.app.Activity.performStart(Activity.java:5436)
            at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2278)
            at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2363)
            at android.app.ActivityThread.handleRelaunchActivity(ActivityThread.java:3924)
            at android.app.ActivityThread.access$1000(ActivityThread.java:161)
            at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1271)
            at android.os.Handler.dispatchMessage(Handler.java:102)
            at android.os.Looper.loop(Looper.java:157)
            at android.app.ActivityThread.main(ActivityThread.java:5356)
            at java.lang.reflect.Method.invokeNative(Native Method)
            at java.lang.reflect.Method.invoke(Method.java:515)
            at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:1265)
            at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1081)
            at dalvik.system.NativeStart.main(Native Method)
```

### NavigationDrawer

[Creating a navigation drawer  android developers](https://developer.android.com/training/implementing-navigation/nav-drawer.html)

**DrawerLayout exists only in support v4**

[You need use support v4 anyways, if you want use Navigation Drawer or ViewPager](http://stackoverflow.com/questions/20240581/android-what-is-equivalent-class-of-drawerlayout-when-not-using-support-library)

```java
boolean isDrawerOpen = drawerLayout.isDrawerOpen(GravityCompat.START);
```
Note: ProjectX and TimePlanner solution about navigation drawer, menu items, and adapter.
(там используется свой адаптер и айтемы, по сути это необходимо, только если item'ы более сложные
, чем просто наименование пункта меню (например с картинкой), в остальных случаях подойдет ArrayAdapter)


### Drawer stutter of closing animation 

[Discussion on Habrahabr](http://habrahabr.ru/post/220835/)

**Android guide**  [link](https://developer.android.com/reference/android/support/v4/widget/DrawerLayout.html)

`DrawerLayout.DrawerListener can be used to monitor the state and motion of drawer views. Avoid performing expensive operations such as layout during animation as it can cause stuttering; try to perform expensive operations during the STATE_IDLE state.`  - щито это значит?() Видимо что тяжелые операции нужно проводить когда Drawer в состоянии покоя.

**Solution 1**  Закрываем с небольшой задержкой, дав время создаться фрагменту

```java
private void closeDrawerWithDelay() {
        new Handler().postDelayed(new Runnable() {

            @Override
            public void run() {
                mDrawerLayout.closeDrawers();
            }
        }, 300);
    }
```

**Solution 2**  Создаем фрагмент после закрытия drawer'a

```java
    private class DrawerItemClickListener implements ListView.OnItemClickListener {
        @Override
        public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
            mPosition = position;
....

public void onDrawerClosed(View view) {
                getActionBar().setTitle(mTitle);
                invalidateOptionsMenu(); // creates call to onPrepareOptionsMenu()
                selectItem(mPosition);
            }
```