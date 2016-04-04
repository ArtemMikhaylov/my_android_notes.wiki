## Network

### OkHttp
* [okhttp An HTTP & SPDY client for Android and Java applications](http://square.github.io/okhttp/)
* [OkHttp + Retrofit (Rus lang)](http://derevyanko.blogspot.ru/2014/02/rest-android-3-square.html)


### Others
* [loopj AsyncHttpClient](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AsyncHttpClient)
* http://square.github.io/retrofit/
* [Robospice](https://github.com/stephanenicolas/robospice) (пытается учитывать ЖЦ активити)    [видео с Droidcoin]https://youtu.be/HOem7pqpZbc?t=26m41s   


## Instead of android Loaders
* [Chronos](https://github.com/RedMadRobot/Chronos)  [Droidcoin](https://youtu.be/HOem7pqpZbc?t=29m20s)

* [Использование android.os.Binder для организации асинхронного взаимодействия в Андроиде](http://habrahabr.ru/post/274635/)  See [Binder](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#binder) . Если кратко, то смысл в следующем: есть класс `ActivityRecord`, который работает с конкретной активити, ссылку на него имеет активити и ассинхронные процессы в ней запущенные. Процессы колбэчат свой результат именно через этот класс, который содержит в себе ссылку на спаренное `activity`. Ссылка на `visibleActivity `устанавливается в `null `на `onStop()`, если приходят колбэки, то они ждут пока не прицепится `Activity `на `onStart()`. Объект ActivityRecord в случае завершения тредов держится в памяти судя по всему за счет держащего его Binder'a. `Activity `же в свою очередь при восстановлении получает ссылку на объект `ActivityRecord `благодаря механизму `onSaveInstanceState `и возможности передавать ссылку на объект в `Bundle `через `Binder`. (See also [Binder](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Intent,-PendingIntent,-Objects-through-activity,-Uri,-Binder#binder))

## Others

### RxJava
RxJava – Reactive Extensions for the JVM – a library for composing asynchronous and event-based programs using observable sequences for the Java VM.
* https://github.com/ReactiveX/RxJava
* https://github.com/ReactiveX/RxAndroid
* [Android. Пару слов об MVP + rxJava](http://habrahabr.ru/post/252903/)
* [Грокаем* RxJava, часть первая: основы](http://habrahabr.ru/post/265269/)
* [Грокаем RxJava, часть вторая: Операторы](http://habrahabr.ru/post/265583/)
* [Грокаем RxJava, часть третья: Реактивность с пользой](http://habrahabr.ru/post/265727/)
* [Грокаем RxJava, часть четвертая: Реактивный Android](http://habrahabr.ru/post/265997/)
* [RxJava. Борьба с вызовами суровой действительности](http://habrahabr.ru/post/267243/)
* [Как сделать самоподгружаемый RecyclerView с помощью RxJava](http://habrahabr.ru/post/268991/)
* [Пагинация списков в Android с RxJava. Часть II](http://habrahabr.ru/post/271875/)
* [Intro to RxJava](http://habrahabr.ru/company/e-Legion/blog/272459/)
* https://realm.io/docs/java/latest/#rxjava
* http://blog.danlew.net/2014/09/15/grokking-rxjava-part-1/
* https://github.com/JakeWharton/RxBinding
* https://github.com/tbruyelle/RxPermissions
* https://github.com/evant/rxloader 

### Gson
* [Gson шпаргалка для Map, List и Array](http://habrahabr.ru/post/253266/)

### Intresting or/and usefull libraries
* https://github.com/foughter/AndroidInstagramPhotoViewer
* https://github.com/mvinceable/instagram