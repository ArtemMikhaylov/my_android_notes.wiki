* [Klimov WebView - создай свой браузер](http://developer.alexanderklimov.ru/android/mybrowser.php)
* [Klimov WebView](http://developer.alexanderklimov.ru/android/views/webview.php)
* [android doc WevView](http://developer.android.com/reference/android/webkit/WebView.html)
* [Android WebView: актуальные проблемы и их решение](http://habrahabr.ru/company/mailru/blog/262167/)

See also: [Chrome Custom Tabs](https://developer.chrome.com/multidevice/android/customtabs) (The WebView is good solution if you are hosting your own content inside your app. If your app directs people to URLs outside your domain, we recommend that you use Chrome custom tabs )

```xml
<WebView
        android:id="@+id/webView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
```
```java
((WebView) findViewById(R.id.webView)).loadUrl(Constants.SERVER + protocol.imgUrl);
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


### Example from RuNews/SMU  to show html formatted string in transparent webview in scroll container (ListView, ScrollView, etc)

```xml
<WebView
    android:id="@+id/webView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">
</WebView>
```

```java
private WebView contentWebView;

contentWebView= (WebView) findViewById(R.id.contentWebView);
//set transparent bkgr (it also has to be done in html, watch below)
contentWebView.setBackgroundColor(0); //вызов данного метода возможно так же необходим, чтобы установился бэкграунд из атрибута xml)
contentWebView.setFocusable(false); //предотвращаем скролинг к webView, про показывании экрана
contentWebView.setVerticalScrollBarEnabled(false);  //отключаем scroll, если webview находится в scrollview, то он не к чему
contentWebView.setHorizontalScrollBarEnabled(false);
```

```java
//contentWebView.loadData(getHtmlString(post.fulltext), "text/html", "utf-8"); //Так не работала кодировка, выводились иероглифы
//так работает, в т.ч. если заместо яндекса напр http://s-burger.ru/
contentWebView.loadDataWithBaseURL("http://www.yandex.ru/", getHtmlString(post.fulltext), "text/html", "UTF-8", "");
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