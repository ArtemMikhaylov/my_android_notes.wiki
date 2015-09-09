* [http://loopj.com/android-async-http/](http://loopj.com/android-async-http/)
* [https://github.com/loopj/android-async-http](https://github.com/loopj/android-async-http)
* [issue with depricated HttpClient](https://github.com/loopj/android-async-http/issues/830)

### Behaviour on server no response (timeout)
```java
 //when server no response (timeout):  errorResonse == null, headers == null,
                // throwable =  java.net.SocketException: sendto failed: EPIPE (Broken pipe), statusCode = 0
                @Override
                public void onFailure(int statusCode, Header[] headers, Throwable throwable, JSONObject errorResponse) {
                    if (errorResponse != null) Log.e(LOG_TAG, "SOme onFailUre: " + errorResponse.toString());
                    callback.notifyError(new ServerError(statusCode, errorResponse));
                }
```


### Status code 200, onFailure
когда статус ответа 200, но Response does not contain any data., то вызывается onFailure. Видимо это связано с тем, что JsonHttpResponseHandler ожидает json, и выбрасывает org.json.JSONException: Response cannot be parsed as JSON data.   Если есть необходимость обрабатывать status 200 without response data, то возможно поможет использование другого ResponseHandler'a 

### Upload file
```java
//filePath is: "/storage/emulated/0/Hemdal/img/photo_1436457564616.jpg" ,  uri.getPath(); 
File photo = new File(filePath);
try {
  params.put("img", photo);
} catch (FileNotFoundException ex) {
   Log.e(LOG_TAG, "file not found");
   ex.printStackTrace();
   callback.notifyError(new ServerError("file not found"));
   return;
}
```

### Upload array of files
* [http://stackoverflow.com/questions/6243051/how-to-pass-an-array-within-a-query-string](http://stackoverflow.com/questions/6243051/how-to-pass-an-array-within-a-query-string)

```java
            if (args.getParcelableArrayList("photoUriList") != null) {
                ArrayList<Uri> photoUriList = args.getParcelableArrayList("photoUriList");
                for (int i = 0; i < photoUriList.size(); i++) {
                    File photo = new File(photoUriList.get(i).getPath());
                    try {
                        params.put("photo[" + i + "]", photo);
                    } catch (FileNotFoundException ex) {
                        Log.e(LOG_TAG, "file not found");
                        ex.printStackTrace();
                        callback.notifyError(new ServerError("file not found"));
                        return;
                    }
                }
            }
```

### Upload json
```java
params.put("json", jsonObject.toString());
```

### Download file
```java
File file = HemdalFileSystem.createApkToUpdateFile();

if (file != null) {
     MyHttpClient.getInstance(this).getClient().get(url, new FileAsyncHttpResponseHandler(file) {

                @Override
                public void onSuccess(int statusCode, Header[] headers, File file) {

                }

                @Override
                public void onProgress(long bytesWritten, long totalSize) {
                    super.onProgress(bytesWritten, totalSize);
                }

    });
} else {
    Log.e(LOG_TAG, "MyFileSystem.createApkToUpdateFile() returns null");
    MyHelper.showToast(this, "Smth went wrong with file system");
}
```

### Cookie

* [http://stackoverflow.com/questions/17843788/asynchttpclient-and-request-cookies](http://stackoverflow.com/questions/17843788/asynchttpclient-and-request-cookies)

```java
client = new AsyncHttpClient();
//has to be done, before any requests. Тогда содержание заголовка Set-Cookie: будет сохранятся в client, 
//и затем отправляться каждый раз в последующих запросах, без необходимости каких-либо доп действий.
PersistentCookieStore myCookieStore = new PersistentCookieStore(context);
client.setCookieStore(myCookieStore);                
```
To handle current cookie
```java
//AsyncHttpClient client = ...
HttpContext httpContext = client.getHttpContext();
CookieStore cookieStore = (CookieStore) httpContext.getAttribute(ClientContext.COOKIE_STORE);
List<Cookie> listCookies = cookieStore.getCookies();
String strListCookie = listCookies.toString();
cookieStore.clear(); 
```
```java
public static void writeCookiesToLog(AsyncHttpClient client) {
        HttpContext httpContext = client.getHttpContext();
        CookieStore cookieStore = (CookieStore) httpContext.getAttribute(ClientContext.COOKIE_STORE);
        List<Cookie> listCookies = cookieStore.getCookies();
        String strListCookie = listCookies.toString();
        Log.d(LOG_TAG, "writeCookiesToLog: " + strListCookie);
    }
```

### Headers
```java
client.addHeader("Content-Type", "application/x-www-form-urlencoded");
```
добавленные таким образом заголовки затем можно увидеть на дебаге `client -> clientHeaderMap`

```java
 public void onSuccess(int statusCode, Header[] headers, ...

 private void logResponseHeaders(Header[] headers) {
        for (int i = 0; i < headers.length; i++) {
            Log.d(LOG_TAG, "response header: " + "name " + headers[i].getName() + ", value " + headers[i].getValue());
        }
    }
```
Как посмотреть все request заголовки  вообще не понятно, вызов внутри ResponseHandlera метода `getRequestHeaders()` возвращает пустой массив. Возможно стоит глянуть в сторону:

http://stackoverflow.com/questions/3246792/how-to-enable-logging-for-apache-commons-httpclient-on-android

http://stackoverflow.com/questions/4945097/how-to-enable-the-http-logs-in-android

http://stackoverflow.com/questions/12364555/how-i-can-i-display-all-the-http-headers-when-using-the-defaulthttpclient