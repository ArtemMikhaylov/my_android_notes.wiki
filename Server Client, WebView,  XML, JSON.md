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

// OR, you can also load from an HTML string:
 String summary = "<html><body>You scored <b>192</b> points.</body></html>";
 webview.loadData(summary, "text/html", null);
// ... although note that there are restrictions on what this HTML can do.
 // See the JavaDocs for loadData() and loadDataWithBaseURL() for more info.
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












### Logic

**UNFO**

1.  При удачном залогинивании в ответ приходит сесссия
2.  затем в каждом запросе, в котором нужно быть авторизованным, она отсылается и проверяется.
3. сессию можно сохранять в БД или Preferenses, если мы не хотим, чтоб user заново логинился при каждом запуске приложения.