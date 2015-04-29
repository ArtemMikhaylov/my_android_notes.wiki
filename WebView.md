### Fast and Simple
```xml
<WebView
        android:id="@+id/webView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
```
```java
((WebView) findViewById(R.id.webView)).loadUrl(Constants.SERVER_WITHOUT_LAST_SPLASH + protocol.imgUrl);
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