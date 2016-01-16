**Как понял:**

* Есть протокол IP/TCP - отвечающий за адресацию в сети.

* 192.168.x.x адреса зарезервированы за локальными сетями (т.e. это адрес в локальной сети)
* Узнать свой локальный ip можно через cmd  [link](http://www.idomik.ru/articles/903-local-ip-adress.html)
* Узнать свой внешний ip можно через какой-ниубдь сервис в Интернете (напр. [http://2ip.ru/](http://2ip.ru/) )
* Внешний ip обычно динамический (генерируется, не постоянный), но может быть и статическим (постоянным)
* Статический ip предоставляется как отдельная платная услуга провайдера Интернета. 

* NAT (Network Address Translation) подменяет локальный ip на внешний, и наоборот. Своего рода переходник-трансформатор.

* Порой (например для установления VoIP связи) нужно отправить свой внешний ip. Для того, чтобы его выяснить, существуют **STUN-сервера**  (компьютер из локалки посылает STUN-серверу пакет, тот его получает и отправляет обратно, запихнув внутрь адрес и номер порта, с которых он их получил)

* VoIP-клиент может включать в себя реализацию клиента STUN, который отправляет запрос серверу STUN. Затем сервер STUN отправляет клиенту обратно информацию о том, каков внешний адрес маршрутизатора NAT, и какой порт открыт на NAT для приема входящих запросов обратно во внутреннюю сеть.

* Firewall (Брандмауер) - сетевой экран - Программное или аппаратное средство для контроля и фильтрации сетевых соединений. Реализует набор правил, определяющих условия прохождения пакетов из одной части в другую.

**Links**
* [Что такое STUN и зачем он нужен?](http://mt-ftc.ru/stati/2012-12-03-09-25-57/chto-takoe-stun-i-zachem-on-nuzhen)
* [МАЛОИЗВЕСТНЫЕ ПОДРОБНОСТИ РАБОТЫ NAT](http://www.cyberguru.ru/networks/network-security/nat-details-page2.html)
* [STUN Wiki](https://ru.wikipedia.org/wiki/STUN)

### NAT PROXY
* [Что такое прокси?](http://2ip.ru/article/proxy/)
* [Прокси-сервер](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%BE%D0%BA%D1%81%D0%B8-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80)
* [http://www.youtube.com/watch?v=ZUIKfNX8tA4](http://www.youtube.com/watch?v=ZUIKfNX8tA4)
* http://www.youtube.com/watch?v=_Y_-CTLyxgU
* http://www.smart-soft.ru/ru/products/Traffic-Inspector/Features/Internet-Access-NAT-Proxy-VPN/
* http://citforum.ru/internet/webservers/proxy_faq/



### RTSP (Real Time Streaming Protocol)
* [RTSP Wiki](https://ru.wikipedia.org/wiki/RTSP)
* используется при работе с медиа-данными, предоставляя клиенту возможность выполнения команд, таких как «Старт», «Стоп», etc
* Большинство серверов RTSP используют для передачи данных RTP
* Напр:
```java
private void init() {
        VideoView vidView = (VideoView)findViewById(R.id.myVideo);
        String vidAddress = "rtsp://r2---sn-4g57kuek.c.youtube.com/CiILENy73wIaGQki2oE9To5TMBMYDSANFEgGUgZ2aWRlb3MM/0/0/0/video.3gp";

        //http://gdata.youtube.com/feeds/mobile/videos/VIDEO_ID метод открытого YouTube api, 
//который возвращает много данных о видео, в т.ч. картинки-placeholder'ы, rtsp ссылку, описание и.т.д.
        //и в VideoView поидее надо проигрывать rtsp, но у меня там только звук идет почему-то (исли вместо видио картинка, то картинка пока
        // зывается, а видео нет, хз       

        Uri vidUri = Uri.parse(vidAddress);
        vidView.setVideoURI(vidUri);
        vidView.start();
    }
```
* https://github.com/fyhertz/libstreaming (судя по всему стриминг с андроида, а не на андроид)
* http://www.androidhive.info/2014/06/android-streaming-live-camera-video-to-web-page/ (с дроида на веб стран)

* [Stackoverflow одни rtsp стримятся, другие нет. (сетевые проблемы)](http://stackoverflow.com/questions/6503977/problem-with-android-streaming-with-rtsp)



### RTP (Real-time Transport Protocol)
* [RTP Wiki](https://ru.wikipedia.org/wiki/RTP)

### WebRTC (web real-time communications)
* [WebRTC Wiki](https://ru.wikipedia.org/wiki/WebRTC)

### RSS
* [RSS reader](https://github.com/nerdability/AndroidRssReader)
* [create your own RSS reader](http://www.androidpit.com/java-guide-2-program-your-own-rss-reader)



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