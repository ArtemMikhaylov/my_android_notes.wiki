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
// включаем поддержку JavaScript
mWebView.getSettings().setJavaScriptEnabled(true);
```
По умолчанию `WebView` не обрабатывает ссылки, поэтому, если подгружаемая страница требует обработки ссылок, `android` перенаправит нас в браузер.

Нужно переопределить класс WebViewClient и позволить нашему приложению обрабатывать ссылки
```java

```



### Requests
По сути адрес-строка в браузере - это и есть запрос, а то что показывается на экране(сайт, или xml, начало скачки файла) - это и есть ответ. 

**http протокол**

порядок параметров (sessionID=ksljfs) не важен
`http://192.168.2.165/api/CheckIn?sessionID=64597250-68c6-4d16-8a1e-55800c470152&jsonUsers={%22checkins%22:[],%22checkouts%22:[]}`












### Logic

**UNFO**

1.  При удачном залогинивании в ответ приходит сесссия
2.  затем в каждом запросе, в котором нужно быть авторизованным, она отсылается и проверяется.
3. сессию можно сохранять в БД или Preferenses, если мы не хотим, чтоб user заново логинился при каждом запуске приложения.