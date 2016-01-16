**Page navigation**
* [WebView](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#webview)
* [URL parsing (Uri)](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#url-parsing)
* [AsyncHttpClient](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#asynchttpclient)
* [Architecture](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#architecture-rest-loaders-caching-operation-callbacks-etc)

**Links**
* [Android Volley custom Loader (можно глянуть + комменты) (+логика)](http://habrahabr.ru/post/254801/)
* [Android Volley Loader. Движение в сторону библиотеки](http://habrahabr.ru/post/254989/)

**Libraries**
* [ Сравнение библиотек для выполнения асинхронных запросов  (Robospice, Retrofit, RxJava)](http://habrahabr.ru/post/252629/)

**Links**
* [Stackoverflow android HttpClient is deprecated in api 21](http://stackoverflow.com/questions/29058727/i-need-an-option-to-httpclient-in-android-to-send-data-to-php-as-it-is-deprecate)
* [JSON](https://github.com/ArtemMikhaylov/myGuide/wiki/Server-Client,-WebView,--XML,-JSON#json)
* [RSS reader](https://github.com/nerdability/AndroidRssReader)
* [create your own RSS reader](http://www.androidpit.com/java-guide-2-program-your-own-rss-reader)



* [Превращаем html в нативные компоненты](http://habrahabr.ru/company/surfingbird/blog/242911/)

### JSON

* [Gson или «Туда и Обратно»](http://habrahabr.ru/company/naumen/blog/228279/)

### Caching JSON Data

You have two ways. Either you create a database and save all of the data there and retrieve it back when you want to. Or if the data you have is not that much and you don't want to deal with databases, then you write the json string to a text file in the memory card and read it later when you are offline.

And for the second case, every time you go online, you can retrieve the same json from your web service and over write it to the old one. This way you can be sure that you have the latest json saved to the device.


### Fake json file on dropbox
Correct link to file to get json response
```groovy
https://dl.dropboxusercontent.com/s/jk6q901ludhyz5s/unfoSpeeches?dl=0#
```

### Architecture REST, Loaders, Caching, Operation Callbacks, etc

Версионность:

Версионность api необходимо поддерживать для того, что в случае изменения взаимодействия клиент-сервер, после заливки в продакшн сервера, приложения которые не обновились еще до новой версии, работали нормально. 

Если расширение функционала api (будь то новые методы или параметры), то версию менять не обязательно. Т.к. эти изменения не повлияют на работу старых приложений. Но если нужно менять методы старые, то нужно менять версию api. 

Лоадеры удобны тем, что хэндалят повороты экрана. Так что, пожалуй даже для разовых запросов (не по выгрузке данных) лучше использовать лоадеры. Потому что это так же обеспечивает единый интерфейс. Однако так же и рождает ряд проблем.  

Получается все запросы мы выносим в лоадеры.  Таким образом каждый лоадер локализует в себе запрос к серверу, и может использоваться многократно с разных активити и фрагментов c помощью LoaderManager'a. Так же Loader может быть использован и из Servic'a или Application класса, но обратная связь будет реалезована не через LoaderManager, а через Listener.  Главное ограничение в использовании Loader'ов, это то, что конструктор лоадера требует Context. В общем то в android приложении Context почти всегда доступен. 


Паттерны загрузки (все зависит от желания заказчика, но):

1) LOADING_WITHOUT_CASHE - целесообразно, если данные обновляются относительно часто (чаще, чем раз в 5 мин)

2) LOADING_CASHE_ON_FAILURE - --//-- и мы хотим чтобы данные последней выгрузки были доступны для юзера оффлайн.

3) Если данные обновляются относительно не часто (раз в час), то для экономии интернет трафика, и увеличения скорости работы приложения, наиболее целесообразно использовать паттерн FORCE_CASHE_LOADING, однако при этом нужно обеспечить следующее:
a) дать юзеру возможность принудительно обновить данные (pullToRefresh/кнопка в actionBar'e)
b) через push уведомления дать знать приложению, когда надо обновить данные (соответствено использовать какой-то классс контроллер для этого дела, или PreferencesHelper), и с ним уже работать или через активити, или через лоадер

**Note** возможность force обновления данных нужно предоставлять юзеру при любом паттерне лоадинга.