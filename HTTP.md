* [Типы HTTP-запросов и философия REST](http://habrahabr.ru/post/50147/)
* [https://ru.wikipedia.org/wiki/HTTP](https://ru.wikipedia.org/wiki/HTTP)
* http://www.4stud.info/web-programming/protocol-http.html
* http://stackoverflow.com/questions/5416038/uploading-image-to-server-in-multipart-along-with-json-data-in-android
* http://www.huyng.com/posts/under-the-hood-an-http-request-with-multipartform-data/
* http://stackoverflow.com/questions/30556605/org-apache-http-httpentity-is-deprecated-how-to-solve-this-error-in-android-s
* http://stackoverflow.com/questions/29150184/httpentity-is-deprecated-on-android-now-whats-the-alternative
* http://stackoverflow.com/questions/21582453/multipart-request-using-retrofit-1-8-0-not-working
* http://stackoverflow.com/questions/29680158/how-to-send-multipart-form-data-with-retrofit
* https://github.com/koush/ion
* https://github.com/koush/AndroidAsync


**Page navigation**
* [authorisation](https://github.com/ArtemMikhaylov/my/wiki/HTTP#authorisation)

### HTTP itself

```txt
POST /send-message.html HTTP/1.1
User-Agent: curl/7.21.2 (x86_64-apple-darwin)
Host: localhost:8080
Accept: */*
Content-Length: 1143
Expect: 100-continue
Content-Type: multipart/form-data; boundary=----------------------------83ff53821b7c

------------------------------83ff53821b7c
Content-Disposition: form-data; name="img"; filename="a.png"
Content-Type: application/octet-stream

?PNG

IHD?wS??iCCPICC Profilex?T?kA?6n??Zk?x?"IY?hE?6?bk
Y?<ߡ)??????9Nyx?+=?Y"|@5-?M?S?%?@?H8??qR>?׋??inf???O?????b??N?????~N??>?!?
??V?J?p?8?da?sZHO?Ln?}&???wVQ?y?g????E??0
 ??
   IDAc????????-IEND?B`?
------------------------------83ff53821b7c
Content-Disposition: form-data; name="foo"

bar
------------------------------83ff53821b7c--
```



**Headers**
```txt
User-Agent: curl/7.21.2 (x86_64-apple-darwin)
Host: localhost:8080
Accept: */*
Content-Length: 1143
Expect: 100-continue
Content-Type: multipart/form-data; boundary=----------------------------83ff53821b7c
```

**body with payloads inside (body messages, body parts, entities, bodies, whatever they call it)**
```txt
------------------------------83ff53821b7c
Content-Disposition: form-data; name="img"; filename="a.png"
Content-Type: application/octet-stream

?PNG

IHD?wS??iCCPICC Profilex?T?kA?6n??Zk?x?"IY?hE?6?bk
Y?<ߡ)??????9Nyx?+=?Y"|@5-?M?S?%?@?H8??qR>?׋??inf???O?????b??N?????~N??>?!?
??V?J?p?8?da?sZHO?Ln?}&???wVQ?y?g????E??0
 ??
   IDAc????????-IEND?B`?
------------------------------83ff53821b7c
Content-Disposition: form-data; name="foo"

bar
------------------------------83ff53821b7c--
```
http://stackoverflow.com/questions/14551194/how-are-parameters-sent-in-an-http-post-request

http://www.youtube.com/watch?v=PjJbfYfDsX4
https://play.google.com/store/apps/details?id=jp.co.taosoftware.android.packetcapture


```txt
GET /send-message.html?created=1382938293&author=dfsdlfkds HTTP/1.1
```
`?created=1382938293&author=dfsdlfkds`  - query string parametrs is part of url for GET

Wiht POST, it's different

It looks like with POST and at least if content type is `application/x-www-form-urlencoded`. Then query strings parameters placed to body as Form data. [How are parameters sent in an HTTP POST request?](http://stackoverflow.com/questions/14551194/how-are-parameters-sent-in-an-http-post-request). 

If `Content-Type:multipart/form-data`,  

and we using asyncHttpClient loopj
```java
params.put("photo", photoFile);
params.put("created", "someStringHere");
client.post(url, params, ...
```
then `Content-Type:multipart/form-data` will be set automatically, and "created" parameter will be placed in body how it shown below

```txt
-------razdelitel
Content-Disposition: form-data; name="created"
Content-Type: text/plain; charset=UTF-8

someStringHere
------razdelitel
```

if we add only strings parameters
```java
params.put("created", 234234234);
params.put("text", "fjdslfjsd");
post(url, params, ...
```
then content type sets to `application/x-www-form-urlencoded`, and string params adds to body like one solid part and only part, body itself
```java
text=gdfffgff&created=1440512409626
```



### Status Code:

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

[Список кодов состояния HTTP](https://ru.wikipedia.org/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA_%D0%BA%D0%BE%D0%B4%D0%BE%D0%B2_%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D1%8F_HTTP)

**Note:** Если был создан ресурс, то серверу следует вернуть ответ 201 (Created) с указанием URI нового ресурса в заголовке Location.

### Authorisation
### Basic access authentication
* http://en.wikipedia.org/wiki/Basic_access_authentication

HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it doesn't require cookies, session identifier and login pages. Rather, HTTP Basic authentication uses static, standard HTTP headers... 

### HTTP cookie ("JSESSIONID")

header при ответе с сервера
```http
Set-Cookie: JSESSIONID=446F6C5531147FBAC680307ECB1E523E; Domain=.phonematica.com; Path=/ 
```
Нужно сохранить эти куки, и передавать в последующих запросах. Видимо если куки удовлетворяют сервер, то в ответе не будет приходить Set-Cookie заголовок. Возможно, если сервер захочет изменить куки клиента, тогда вновь вернется заголовок Set-Cookie, и куки на клиенте нужно будет переписать.  

В AsyncHttpClient все это делается автоматически [см. здесь](https://github.com/ArtemMikhaylov/my/wiki/AsyncHttpClient#cookie)