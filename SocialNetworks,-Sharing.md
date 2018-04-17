**LInks**
* [Flickr API в Android App. Авторизация](http://habrahabr.ru/post/249961/)
* [Пример использования Fabric (Twitter Kit) в Android Studio](http://habrahabr.ru/post/248667/)
* [Авторизация через Google в Android и проверка токена на сервере](http://habrahabr.ru/post/229039/)
* [Внутренняя ошибка при авторизации google+. Нужно заполнить consent screen в консоли!!! ](http://stackoverflow.com/questions/15762904/an-internal-error-occurred-with-integration-of-google-plus-login)
* [Как я одной кнопкой шарил разные данные в Android приложении](http://habrahabr.ru/post/255133/)

**See Also**
* [Get App Key Programmaticaly](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Keytool,-Apk#get-app-key-programmaticaly)

### Sharing
* [Android developers: Direct Share in android 6.0](http://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0.html#direct-share)
* [Smart sharing (with topics)](https://developer.android.com/about/versions/oreo/android-8.0.html#sh)

Стандартный шаринг, который по IntentFiltram предложит приложения, готовые выполнить намерение. Можно передавать не только текст (подробнее в документации)
```java
public void share() {
        Intent sendIntent = new Intent();
        sendIntent.setAction(Intent.ACTION_SEND);
        sendIntent.putExtra(Intent.EXTRA_TEXT, post.url);
        sendIntent.setType("text/plain");
        startActivity(sendIntent);
    }
```
```java
//offer only email apps
    private void sendToEmail() {
        Intent emailIntent = new Intent(Intent.ACTION_SENDTO, Uri.fromParts(
                "mailto","happymexanik@gmail.com", null));
        emailIntent.putExtra(Intent.EXTRA_SUBJECT, "Пользователь " + getResources().getString(R.string.app_name));
        startActivity(Intent.createChooser(emailIntent, "Отправка письма..."));
    }
```

**Реализация через меню экшн бара**
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:runews="http://schemas.android.com/apk/res-auto">

    <item android:id="@+id/itemShare"
        android:icon="@drawable/share"
        android:title="@string/share"
        android:showAsAction="always"
        runews:showAsAction="always"/>

</menu>
```
```java

```

### Custom Sharing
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
        if (socialAppFound) {
            startActivity(intent); 
        } else {  // As fallback, realize sharing through browser
            shareWithWebIntent(socialNetwrkId);
        }        
    }
```
По крайней мере для соц-сетей отловить успешность операции не представляется возможным, для этого придется регистрировать юзера в приложении, и действовать через sdk, либо мб парсить url в своем webView, в котором будет открыт сайт сети.

Помимо sdk, и стандартного android sharing'а, соц-сети (мб не все) предоставляют возможность выполнять намерения в браузере (как будет показано дальше, на примере шаринга). И мб даже, если запускать эти намерения в WebView, то можно распарсить ответный url, и таким образом отловить было намерение выполнино или нет.
```java
    private void shareWithWebIntent(int socialNetwrkId) {
        String shareUrl = null;
        switch (socialNetwrkId) {
            case GetMoreBonusesItem.FB:
                shareUrl = "https://www.facebook.com/sharer/sharer.php?u=" + URL_TO_SHARE;
                break;
            case GetMoreBonusesItem.TW:
                shareUrl = "https://twitter.com/intent/tweet?text=" + URL_TO_SHARE;
                break;
            case GetMoreBonusesItem.VK:
                shareUrl = "http://vkontakte.ru/share.php?url=" + URL_TO_SHARE;
                break;
        }
        Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(shareUrl));
        startActivity(intent);
    }

```
### OpenPage (Instagram)
```java
    private void openInstagramPage() {
        Uri uri = Uri.parse("http://instagram.com/_u/sburgerru");
        Intent likeIng = new Intent(Intent.ACTION_VIEW, uri);
        likeIng.setPackage("com.instagram.android");
        try {
            startActivity(likeIng);
        } catch (ActivityNotFoundException e) {
            startActivity(new Intent(Intent.ACTION_VIEW,Uri.parse("http://instagram.com/sburgerru")));
        }
    }
```
### Sharing through SMS only
```java
    private void shareThroughSMS() {
        try {
            Intent sendIntent = new Intent(Intent.ACTION_VIEW);
            sendIntent.setData(Uri.parse("sms:"));
            sendIntent.putExtra("sms_body", URL_TO_SHARE);
            startActivity(sendIntent);
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }
```

### Launch sms default app (without atached msg)
```java
if(android.os.Build.VERSION.SDK_INT >= 19) {
            String defaultApplication = Settings.Secure.getString(getContentResolver(),  SMS_DEFAULT_APPLICATION);
            PackageManager pm = getPackageManager();
            Intent intent = pm.getLaunchIntentForPackage(defaultApplication );
            if (intent != null) {
                startActivity(intent);
            }
        } else {
            Intent intent = new Intent(Intent.ACTION_MAIN);
            intent.addCategory(Intent.CATEGORY_DEFAULT);
            intent.setType("vnd.android-dir/mms-sms");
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
* [Sharing External Pages  (Web Intent)](https://vk.com/pages?oid=-17680044&p=Sharing_External_Pages)

### Twitter
* [web intent (tweet)](https://dev.twitter.com/web/tweet-button/web-intent)