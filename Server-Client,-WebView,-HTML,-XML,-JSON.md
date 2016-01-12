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



### WebView
* [Klimov WebView - создай свой браузер](http://developer.alexanderklimov.ru/android/mybrowser.php)
* [Klimov WebView](http://developer.alexanderklimov.ru/android/views/webview.php)
* [android doc WevView](http://developer.android.com/reference/android/webkit/WebView.html)
* [Android WebView: актуальные проблемы и их решение](http://habrahabr.ru/company/mailru/blog/262167/)

See also: [Chrome Custom Tabs](https://developer.chrome.com/multidevice/android/customtabs) (The WebView is good solution if you are hosting your own content inside your app. If your app directs people to URLs outside your domain, we recommend that you use Chrome custom tabs )

```xml
<WebView
 android:id="@+id/webView"
 android:layout_width="match_parent"
 android:layout_height="match_parent">
</WebView>
```
```java
WebView webView = (WebView) findViewById(R.id.webView);
Uri data = getIntent().getData(); //For example whet call using intentFilter
webView.loadUrl(data.toString());
```
```java
//you can also load from an HTML string:
 String summary = "<html><body>You scored <b>192</b> points.</body></html>";
 webview.loadData(summary, "text/html", null);
// ... although note that there are restrictions on what this HTML can do.
 // See the JavaDocs for loadData() and loadDataWithBaseURL() for more info.
```
### Formating text for showing in WebView instead of TextView
Предварительные меры, для того, чтобы был прозрачный фон, и экран автомат не скролился к webVIew
```java
contentWebView.setBackgroundColor(0); //установить прозрач бэкграунд (в html так же надо (см ниже))
//вызов данного метода возможно так же необходим, чтобы установился бэкграунд из атрибута xml)
```
```java
contentWebView.setFocusable(false); //предотвращаем скролинг к webView, про показывании экрана
        contentWebView.setVerticalScrollBarEnabled(false);  //отключаем scroll, если webview находится в scrollview, то он не к чему
        contentWebView.setHorizontalScrollBarEnabled(false);
```


Используем кнопку back для навигации webView
```java
@Override
public boolean onKeyDown(int keyCode, KeyEvent event) {
	if ((keyCode == KeyEvent.KEYCODE_BACK) && mWebView.canGoBack()) {
		mWebView.goBack();
		return true;
	}
	return super.onKeyDown(keyCode, event);
}
```
Метод обратного вызова `onKeyDown(int, KeyEvent)` вызывается при нажатии любой кнопки в приложении

```java
// включаем поддержку JavaScript
mWebView.getSettings().setJavaScriptEnabled(true);
```
По умолчанию `WebView` не обрабатывает ссылки, поэтому, если подгружаемая страница требует обработки ссылок, `android` перенаправит нас в браузер.

Нужно переопределить класс WebViewClient и позволить нашему приложению обрабатывать ссылки
```java
webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {

                return true;  //не нуждаемся в запуске стороннего браузера, а самостоятельно загрузим контент по ссылке
            }
        });
```

Clear cokie befor load webView (for example, if we want to input password manually)
```java
//otherwise CookieManager will fall with java.lang.IllegalStateException: CookieSyncManager::createInstance() needs to be called before CookieSyncManager::getInstance()
        CookieSyncManager.createInstance(this);

        CookieManager cookieManager = CookieManager.getInstance();
        cookieManager.removeAllCookie();
```


### URL Parsing
* [See Also: uri (intent theme)](https://github.com/ArtemMikhaylov/my/wiki/Intent,-PendingIntent,-%D0%9F%D1%80%D0%B5%D0%B4%D0%B0%D1%87%D0%B0-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%BE%D0%B2,-%D1%81%D1%81%D1%8B%D0%BB%D0%BE%D0%BA-%D0%BC%D0%B5%D0%B6%D0%B4%D1%83-%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B8%D1%82%D0%B8#uri-intent-theme)
* [http://stackoverflow.com/questions/17736681/hot-to-parse-or-split-url-address-in-java](http://stackoverflow.com/questions/17736681/hot-to-parse-or-split-url-address-in-java)
```java
Uri uri = Uri.parse("https://graph.facebook.com/me/home?limit=25&since=1374196005");
String protocol = uri.getScheme();
String server = uri.getAuthority();
String path = uri.getPath();
Set<String> args = uri.getQueryParameterNames();
String limit = uri.getQueryParameter("limit");
```
* [http://developer.android.com/reference/android/net/UrlQuerySanitizer.html#parseUrl(java.lang.String)](http://developer.android.com/reference/android/net/UrlQuerySanitizer.html#parseUrl(java.lang.String))

**Exemple of parsing url to get token from vk**
```java
//http://192.168.2.165:88/
// #access_token=GWh6RvSiIGpI2E1EGK3tbsA1YTTJBs2cJd-ZC2BX_UQlOMU3epLT5088HT96YLo4sbR2u4DzDO4fRkSS8I0-5SPVquomyUiuVp2tRuvB7wmA8ez2MkTWIM0_4NbuIYMa0KarC_TB_v2D3Arm6XD0QMVAMefmO0Z7e3VtA1Vl61M_5u6tl24bznZrIQABEdqJWd_jE5rBgL-GjSviEk89dWmqNHfJSsnrQrH40s29EcxgDMCWkDi9OIDY1zTTs1KkM57kAYMrmFAUYPJKHJ4I-DCAhNlDiNnDVB_bFTtp3YI89kgNwYFBT8hk0icjxp8vrjNXcjFcdHP19lYu4ZwJxw
// &token_type=bearer&expires_in=1209600
// &state=k7aO5MGVnL0Qhc-WIxOcxxJjt53uvUbXQjyhCH1O_Uk1
//# - fragment 
webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                if(url.contains("access_token=")) {
                    String fragment = Uri.parse(url).getFragment();
                    Uri fakeUri = Uri.parse("http://localhost.ru/local?" + fragment);
                    String token = fakeUri.getQueryParameter("access_token");
                    Intent data = new Intent();
                    data.putExtra("token", token);
                    setResult(RESULT_OK, data);
                } else {
                    view.loadUrl(url);
                }
                return true;
            }
        });
```


### Requests
По сути адрес-строка в браузере - это и есть запрос, а то что показывается на экране(сайт, или xml, начало скачки файла) - это и есть ответ. 

**http протокол**

порядок параметров (sessionID=ksljfs) не важен
`http://192.168.2.165/api/CheckIn?sessionID=64597250-68c6-4d16-8a1e-55800c470152&jsonUsers={%22checkins%22:[],%22checkouts%22:[]}`



### JSON

* [Gson или «Туда и Обратно»](http://habrahabr.ru/company/naumen/blog/228279/)

### Caching JSON Data

You have two ways. Either you create a database and save all of the data there and retrieve it back when you want to. Or if the data you have is not that much and you don't want to deal with databases, then you write the json string to a text file in the memory card and read it later when you are offline.

And for the second case, every time you go online, you can retrieve the same json from your web service and over write it to the old one. This way you can be sure that you have the latest json saved to the device.


Сериализация судя по всему на android'e доступна только в SD карту.

### Fake json file on dropbox
Correct link to file to get json response
```groovy
https://dl.dropboxusercontent.com/s/jk6q901ludhyz5s/unfoSpeeches?dl=0#
```


### AsyncHttpClient




### Architecture REST, Loaders, Caching, Operation Callbacks, etc

Версионность:

Версионность api необходимо поддерживать для того, что в случае изменения взаимодействия клиент-сервер, после заливки в продакшн сервера, приложения которые не обновились еще до новой версии, работали нормально. 

Если расширение функционала api (будь то новые методы или параметры), то версию менять не надо. Т.к. эти изменения не повлияют на работу старых приложений. Но если нужно менять методы старые, то нужно менять версию api. 



Лоадеры удобны тем, что хэндалят повороты экрана. Так что, пожалуй даже для разовых запросов (не по выгрузке данных) лучше использовать лоадеры. Потому что это так же обеспечивает единый интерфейс. Однако так же и рождает ряд проблем.  

Получается все запросы мы выносим в лоадеры.  Таким образом каждый лоадер локализует в себе запрос к серверу, и может использоваться многократно с разных активити и фрагментов c помощью LoaderManager'a. Так же Loader может быть использован и из Servic'a или Application класса, но обратная связь будет реалезована не через LoaderManager, а через Listener.  Главное ограничение в использовании Loader'ов, это то, что конструктор лоадера требует Context. В общем то в android приложении Context почти всегда доступен. 


Паттерны загрузки (все зависит от желания заказчика, но):

1) LOADING_WITHOUT_CASHE - целесообразно, если данные обновляются относительно часто (чаще, чем раз в 5 мин)

2) LOADING_CASHE_ON_FAILURE - --//-- и мы хотим чтобы данные последней выгрузки были доступны для юзера оффлайн.

3) Если данные обновляются относительно не часто (раз в час), то для экономии интернет трафика, и увеличения скорости работы приложения, наиболее целесообразно использовать паттерн FORCE_CASHE_LOADING, однако при этом нужно обеспечить следующее:
a) дать юзеру возможность принудительно обновить данные (pullToRefresh/кнопка в actionBar'e)
b) через push уведомления дать знать приложению, когда надо обновить данные (соответствено использовать какой-то классс контроллер для этого дела, или PreferencesHelper), и с ним уже работать или через активити, или через лоадер

**Note** возможность force обновления данных нужно предоставлять юзеру при любом паттерне лоадинга.


АВТОРИЗАЦИЯ

1.  При удачном залогинивании в ответ приходит сесссия
2.  затем в каждом запросе, в котором нужно быть авторизованным, она отсылается и проверяется.
3. сессию можно сохранять в БД или Preferenses, если мы не хотим, чтоб user заново логинился при каждом запуске приложения.