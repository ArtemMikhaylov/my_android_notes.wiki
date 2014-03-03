Чтобы в старой версии `Android` использовать фрагменты из `Support Library`, нам необходимо использовать не стандартное `Activity`, а также из библиотеки – `android.support.v4.app.FragmentActivity`.
`FragmentActivity` использует метод `getSupportFragmentManager` (а не `getFragmentManager`) для получения `FragmentManager`.

LiviCycle
```java
onAttach(Activity activity)
onCreate(Bundle savedInstanceState)
View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState)
onActivityCreated(Bundle savedInstanceState)
onStart()
onResume()
onPause()
onStop()
onDestroyView()
onDestroy()
onDetach()
```

### Links
* [Documentation guide fragments](http://developer.android.com/guide/components/fragments.html)
* [fragments-lifecycle startandroid](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/174-urok-104-android-3-fragments-lifecycle.html)