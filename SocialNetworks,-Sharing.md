**LInks**
* [Flickr API в Android App. Авторизация](http://habrahabr.ru/post/249961/)
* [Пример использования Fabric (Twitter Kit) в Android Studio](http://habrahabr.ru/post/248667/)
* [Авторизация через Google в Android и проверка токена на сервере](http://habrahabr.ru/post/229039/)
* [Внутренняя ошибка при авторизации google+. Нужно заполнить consent screen в консоли!!! ](http://stackoverflow.com/questions/15762904/an-internal-error-occurred-with-integration-of-google-plus-login)

**See Also**
* [Get App Key Programmaticaly](https://github.com/ArtemMikhaylov/my/wiki/Keytool,-Authorisation#get-app-key-programmaticaly)

### Sharing
Отловить успешность операции не представляется возможным, для этого придется регистрировать юзера в приложении,
и действовать через sdk, либо парсить url в своем webView, в котором будет открыт сайт сети
* [Share Application Through Facebook, Twitter, Email, and Messaging Only](http://stackoverflow.com/questions/7089105/share-application-through-facebook-twitter-email-and-messaging-only/8950207#8950207)

* [Share Intent to open a specific app?](http://stackoverflow.com/questions/8308666/how-to-force-share-intent-to-open-a-specific-app)
```java
    public static final String URL_TO_SHARE = "http://stackoverflow.com/questions/7545254";
    public static final String FB_PACHAGE_NAME = "com.facebook.katana";
    public static final String VK_PACHAGE_NAME = "com.vkontakte.android";
    public static final String TW_PACHAGE_NAME = "com.twitter.android";

    private void share(int socialNetwrkId, String packageName) {
        Intent intent = new Intent(Intent.ACTION_SEND);
        intent.setType("text/plain");
        intent.putExtra(Intent.EXTRA_TEXT, URL_TO_SHARE);

        boolean socialAppFound = false;
        List<ResolveInfo> matches = getPackageManager().queryIntentActivities(intent, 0);
        for (ResolveInfo info : matches) {
            if (info.activityInfo.packageName.toLowerCase().startsWith(packageName)) {
                intent.setPackage(info.activityInfo.packageName);
                socialAppFound = true;
                break;
            }
        }

        // As fallback, launch sharer.php in a browser (exemple for facebook)
        if (!socialAppFound) {
            String sharerUrl = "https://www.facebook.com/sharer/sharer.php?u=" + URL_TO_SHARE;
            intent = new Intent(Intent.ACTION_VIEW, Uri.parse(sharerUrl));
        }
        startActivity(intent);
    }
```



### ASNE Library
* [https://github.com/gorbin/ASNE](https://github.com/gorbin/ASNE)

SocialNetworkManager extends Fragment, видимо так сделано, что бы как-то коррелировать с жизненным циклом активити.

Однако судя по всему помимо общего интерфейса, можно напрямую взаимодействовать с sdk конкретной соц-сети. Токены хранятся в Preferences.  По сути сами SocialNetwrk'и являются оболочками, общими интерфейсами, методы которых реализуют взаимодействие с соц-сетями через sdk этих соц-сетей. 

### Instagram

* [Instagram api, follow user](http://instagram.com/developer/endpoints/relationships/)

### VK
* [VK api (groups.invite кстати нету в vk sdk под android)](https://vk.com/dev/groups.invite)