**LInks**
* [Flickr API в Android App. Авторизация](http://habrahabr.ru/post/249961/)
* [Пример использования Fabric (Twitter Kit) в Android Studio](http://habrahabr.ru/post/248667/)
* [Авторизация через Google в Android и проверка токена на сервере](http://habrahabr.ru/post/229039/)
* [Внутренняя ошибка при авторизации google+. Нужно заполнить consent screen в консоли!!! ](http://stackoverflow.com/questions/15762904/an-internal-error-occurred-with-integration-of-google-plus-login)

**See Also**
* [Get App Key Programmaticaly](https://github.com/ArtemMikhaylov/my/wiki/Keytool,-Authorisation#get-app-key-programmaticaly)

### ASNE Library
* [https://github.com/gorbin/ASNE](https://github.com/gorbin/ASNE)

SocialNetworkManager extends Fragment, видимо так сделано, что бы как-то коррелировать с жизненным циклом активити.

Однако судя по всему помимо общего интерфейса, можно напрямую взаимодействовать с sdk конкретной соц-сети. Токены хранятся в Preferences.  По сути сами SocialNetwrk'и являются оболочками, общими интерфейсами, методы которых реализуют взаимодействие с соц-сетями через sdk этих соц-сетей. 

### Instagram

* [Instagram api, follow user](http://instagram.com/developer/endpoints/relationships/)

### VK
* [VK api (groups.invite кстати нету в vk sdk под android)](https://vk.com/dev/groups.invite)