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
onDestroyView()
onDestroy()
onDetach()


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

`

`

```java
//аналог метода setContentView у Activity
public View onCreateView(LayoutInflater inflater, ViewGroup container,Bundle savedInstanceState) {
    return inflater.inflate(R.layout.fragment2, null) ;
  }
```

### Links
* [Documentation guide fragments](http://developer.android.com/guide/components/fragments.html)
* [fragments-lifecycle startandroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/174-urok-104-android-3-fragments-lifecycle.html)