**Page navigation**
* [WebView](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#webview)
* [URL parsing (Uri)](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#url-parsing)
* [AsyncHttpClient](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#asynchttpclient)
* [Architecture](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#architecture-rest-loaders-caching-operation-callbacks-etc)

**Links**
* [Stackoverflow android HttpClient is deprecated in api 21](http://stackoverflow.com/questions/29058727/i-need-an-option-to-httpclient-in-android-to-send-data-to-php-as-it-is-deprecate)
* [JSON](https://github.com/ArtemMikhaylov/myGuide/wiki/Server-Client,-WebView,--XML,-JSON#json)
* [RSS reader](https://github.com/nerdability/AndroidRssReader)
* [create your own RSS reader](http://www.androidpit.com/java-guide-2-program-your-own-rss-reader)

* [Типы HTTP-запросов и философия REST](http://habrahabr.ru/post/50147/)
* [https://ru.wikipedia.org/wiki/HTTP](https://ru.wikipedia.org/wiki/HTTP)

* [Превращаем html в нативные компоненты](http://habrahabr.ru/company/surfingbird/blog/242911/)

### HTTP

Status Code:

* 1xx Informational («Информационный»)

В этот класс выделены коды, информирующие о процессе передачи. В HTTP/1.0 сообщения с такими кодами должны игнорироваться. В HTTP/1.1 клиент должен быть готов принять этот класс сообщений как обычный ответ, но ничего отправлять серверу не нужно. Сами сообщения от сервера содержат только стартовую строку ответа и, если требуется, несколько специфичных для ответа полей заголовка. Прокси-серверы подобные сообщения должны отправлять дальше от сервера к клиенту.

* 2xx Success («Успех»)

Сообщения данного класса информируют о случаях успешного принятия и обработки запроса клиента. В зависимости от статуса сервер может ещё передать заголовки и тело сообщения.

* 3xx Redirection («Перенаправление»)

Коды класса 3xx сообщают клиенту что для успешного выполнения операции необходимо сделать другой запрос (как правило по другому URI). Из данного класса пять кодов 301, 302, 303, 305 и 307 относятся непосредственно к перенаправлениям (редирект). Адрес, по которому клиенту следует произвести запрос, сервер указывает в заголовке Location. При этом допускается использование фрагментов в целевом URI.

* 4xx Client Error («Ошибка клиента»)

Класс кодов 4xx предназначен для указания ошибок со стороны клиента. При использовании всех методов, кроме HEAD, сервер должен вернуть в теле сообщения гипертекстовое пояснение для пользователя.

* 5xx Server Error («Ошибка сервера»)

Коды 5xx выделены под случаи неудачного выполнения операции по вине сервера. Для всех ситуаций, кроме использования метода HEAD, сервер должен включать в тело сообщения объяснение, которое клиент отобразит пользователю.

https://ru.wikipedia.org/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA_%D0%BA%D0%BE%D0%B4%D0%BE%D0%B2_%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D1%8F_HTTP



Если был создан ресурс, то серверу следует вернуть ответ 201 (Created) с указанием URI нового ресурса в заголовке Location.

### WebView
* [Klimov WebView - создай свой браузер](http://developer.alexanderklimov.ru/android/mybrowser.php)
* [Klimov WebView](http://developer.alexanderklimov.ru/android/views/webview.php)
* [android doc WevView](http://developer.android.com/reference/android/webkit/WebView.html)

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
```java
//Так не работала кодировка, выводились иероглифы
//contentWebView.loadData(getHtmlString(post.fulltext), "text/html", "utf-8");
//так сработало, хех, забавно, но s-burger - это не тот сайт, 
contentWebView.loadDataWithBaseURL("http://s-burger.ru/", getHtmlString(getHtmlFormattedString(post.fulltext)), "text/html", "UTF-8", "");
```
```java
//text-align:justify; (выравнивание по ширине)  //text-indent:40px; (отступ абзаца(pharagraph)))
public String getHtmlString(String str) {
        String htmlString = String.valueOf(Html
                .fromHtml("<![CDATA[<body  style=\"text-align:left;color:#222222; background-color:transparent; \">" 
                        + str
                        + "</body>]]>"));
        return htmlString;
}
```
Пример из RuNews, когда пришлось парсить строку, для того, чтобы были отступы между абзацами, и первый был жирным курсивом
```java
    public String getHtmlFormattedString(String str) {
        String[] tokens = str.split("\\n");
        StringBuilder result = new StringBuilder();
        for(int i = 0; i < tokens.length; i++) {
            Log.d("myLogs", tokens[i]);
            if(i == 2) {
                result.append("<p><i><b>" + tokens[i] + "</b></i></p>");
            } else {
                result.append("<p>" + tokens[i] + "</p>");
            }
        }
        return result.toString();
    }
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

**Note:**  когда статус ответа 200, но Response does not contain any data., то вызывается onFailure. Видимо это связано с тем, что JsonHttpResponseHandler ожидает json, и выбрасывает org.json.JSONException: Response cannot be parsed as JSON data.   Если есть необходимость обрабатывать status 200 without response data, то возможно поможет использование другого ResponseHandler'a 

```java
 //when server no response (timeout):  errorResonse == null, headers == null,
                // throwable =  java.net.SocketException: sendto failed: EPIPE (Broken pipe), statusCode = 0
                @Override
                public void onFailure(int statusCode, Header[] headers, Throwable throwable, JSONObject errorResponse) {
                    if (errorResponse != null) Log.e(LOG_TAG, "SOme onFailUre: " + errorResponse.toString());
                    callback.notifyError(new ServerError(statusCode, errorResponse));
                }
```


### Architecture REST, Loaders, Caching, Operation Callbacks, etc

Лоадеры удобны тем, что хэндалят повороты экрана. Так что, пожалуй даже для разовых запросов (не по выгрузке данных) лучше использовать лоадеры. Потому что это так же обеспечивает единый интерфейс. Однако так же и рождает ряд проблем.  

Получается все запросы мы выносим в лоадеры.  Таким образом каждый лоадер локализует в себе запрос к серверу, и может использоваться многократно с разных активити и фрагментов c помощью LoaderManager'a. Так же Loader может быть использован и из Servic'a или Application класса, но обратная связь будет реалезована не через LoaderManager, а через Listener.  Главное ограничение в использовании Loader'ов, это то, что конструктор лоадера требует Context. В общем то в android приложении Context почти всегда доступен. 

Все лоадеры должны возвращать Boolean, для того, чтобы можно было использовать несколько лоадеров в одном конексте. 

handleErrorOfLoading вызывается всегда. Проверка на success актуальна в основном только для разовых запросов. Или для выгрузок, где не предусмотрено обращение в кэш. Так как такое требование может возникнуть в любой момент, то проверка на success актуальна только для разовых запросов. Т.к. в любом случае Нужно принимать выгрузку, будь она из кэша, или из сервера. К/т является ли ошибкой получение данных из кэша зависит от нас.

Паттерны загрузки (все зависит от желания заказчика, но):

1) LOADING_WITHOUT_CASHE - целесообразно, если данные обновляются относительно часто (чаще, чем раз в 5 мин)

2) LOADING_CASHE_ON_FAILURE - --//-- и мы хотим чтобы данные последней выгрузки были доступны для юзера оффлайн.

3) Если данные обновляются относительно не часто (раз в час), то для экономии интернет трафика, и увеличения скорости работы приложения, наиболее целесообразно использовать паттерн FORCE_CASHE_LOADING, однако при этом нужно обеспечить следующее:
a) дать юзеру возможность принудительно обновить данные (pullToRefresh/кнопка в actionBar'e)
b) через push уведомления дать знать приложению, когда надо обновить данные (соответствено использовать какой-то классс контроллер для этого дела, или PreferencesHelper), и с ним уже работать или через активити, или через лоадер

**Note** возможность force обновления данных нужно предоставлять юзеру при любом паттерне лоадинга.

_Размышления по поводу приоритетной загрузки из кэша и организации апдейтов (можно не читать)_

_Если не получать по умолчанию данные каждый раз с сервера, и экономик трафик юзера, и скорость работы приложения. То нужно решить в каких случаях и как нужно обновлять данные._

_Вар-ты:_

_1) Если у нас листы, и есть возможность прикрутить PullToRefresh, то можно повесить обновление на pullToRefresh._

_2) Если pullToRefresh не доступен, то можно повешать кнопку в обновить в экшн бар._

_Но так мы обязываем юзера обновлять экран. Что в большинстве случаев не правлильно._

_Дополнительно приложение должно само обновлять данные._
_Вар-ты решения:_
_1) можно сделать push уведомления, говорящие о том что данные обновились. Проставлять флаг о необходимости обновления, и направлять лоадер к серверу. (можно даже как в вк сделать подсказку об новых новостях, по нажатию на которую можно сделать подгрузку/выгрузку)_

_2) можно менять флаг при загрузке приложения_

_3) можно делать в зависимости от времени прошедшего с посл выгрузки_

_Везде можно реализовать для лоадера метод, который будет возвращать булеан, нужно ли обновлять данные. _

_Мб сделать ветку на FORCE_LOADING_FROM_CACHE_

_Но лучше наверное сделать отдельный класс контролер, по необходимости обновления для каждой выгрузки, с которым уже можно работать по усмотрению, либо завязать его на лоадер, либо на активити. _

_Но использовать только оповещательный способ так же не верно, как и использовать только форс способ. Так как на пуши нельзя положиться, а исп-ать время и перезапуск приложения вообще не круто._



АВТОРИЗАЦИЯ

1.  При удачном залогинивании в ответ приходит сесссия
2.  затем в каждом запросе, в котором нужно быть авторизованным, она отсылается и проверяется.
3. сессию можно сохранять в БД или Preferenses, если мы не хотим, чтоб user заново логинился при каждом запуске приложения.