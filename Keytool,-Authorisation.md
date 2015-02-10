* [Android Doc singing your app](http://developer.android.com/tools/publishing/app-signing.html)
* [Startandroid Как подписать приложение. Утилиты keytool и jarsigner](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/221-urok-123-kak-podpisat-prilozhenie-utility-keytool-i-jarsigner.html)
* [Как я потерял пароль от Android keystore, но потом смог восстановить с помощью Jetbrains Idea](http://habrahabr.ru/post/245365/)
* [Flickr API в Android App. Авторизация](http://habrahabr.ru/post/249961/)

В процессе подписи и верификации участвуют закрытый/открытый ключи и сертификат. (далее все это - ключ)

IDE сама подписывает приложения debug ключом (в противном случае его не удалось бы установить на device).

Для создания ключа используется утилита [keytool](http://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html)

(чтобы добраться до `keytool` нужно попасть в `Java jdk bin` вроде бы,  чтобы на `Mac OS` попасть туда, 
нужно сначала перейти в корень диска. Но судя по всему для всех действий нужно будет находится в папке .android, в которой находится debug.keystore по умолчанию)

Файл `debug.keystore` может содержать в себе несколько ключей. Для того чтобы обратится к конкретному ключу внутри хранилища используется `alias`

[go to debug.keystor path on Mac](http://stackoverflow.com/questions/6915847/android-eclipse-where-can-i-find-the-users-user-name-android-debug-keystore-f)
Open the terminal and type cd ~/.android. Next, type open . and your Finder window will open displaying all the files there, including debug.keystore.

Посмотрим, какие ключи есть в хранилище debug.keystore. Используем команду list. С помощью параметров keystore и storepass укажем имя файла хранилища и пароль к хранилищу:

`keytool -list -keystore debug.keystore -storepass android`

Этот ключ используется IDE для подписи вашего приложения по умолчанию. Хранилище и ключ имеют одинаковый пароль - `android`.

Создание своего ключа:

```xml
keytool -genkey -keystore mykeys.keystore -storepass spassword -alias mykey1 -keypass kpassword1 -dname “CN=Dmitry Vinogradov O=StartAndroid C=RU” -validity 10000
```
хранилище - это файл и оно защищено паролем
ключ в хранилище имеет алиас и свой пароль
также ключ содержит информацию о владельце и имеет ограниченный срок действия

keystore - имя файла хранилища
storepass - пароль к хранилищу
alias - алиас создаваемого ключа
keypass - пароль к ключу
dname - информация о владельце ключа
validity - срок действия ключа (в днях)

Если указанное хранилище не существует, то оно будет создано.

Для подписи приложения ключем используется утилита `jarsigner`

```xml
jarsigner -keystore mykeys.keystore -storepass spassword -keypass kpassword1 Package1.apk mykey1
```

хранилище (keystore), пароль (storepass) к нему и пароль (keypass) к ключу. А последние два параметра – это имя APK-файла, который вы хотите подписать и алиас ключа из указанного хранилища, который вы хотите использовать для подписи.

После этого приложение будет подписано и система примет его к установке.


* [OAuth 2.0 простым и понятным языком](http://habrahabr.ru/company/mailru/blog/115163/)
* [https://vk.com/dev/auth_mobile](https://vk.com/dev/auth_mobile)
* [https://ru.wikipedia.org/wiki/OAuth](https://ru.wikipedia.org/wiki/OAuth)
* [https://ru.wikipedia.org/wiki/OpenID](https://ru.wikipedia.org/wiki/OpenID)
* [http://blog.notdot.net/2010/05/Authenticating-against-App-Engine-from-an-Android-app](http://blog.notdot.net/2010/05/Authenticating-against-App-Engine-from-an-Android-app)
* [Подключаем FB, VK, G+ в Android. Версия Light](http://habrahabr.ru/post/243411/)

* [GitHub AndroidSocialNetworks library](https://github.com/antonkrasov/AndroidSocialNetworks)

* [GitHub Android-VKontakte-SDK library](https://github.com/thest1/Android-VKontakte-SDK)

Авторизация происходит через WebViw, так что первый раз придется все равно логинится вконтакте.



* [GitHub Vkontakte, Twitter, FaceBook...  library](https://github.com/gorbin/ASNE)
* http://habrahabr.ru/post/237095/ 

http://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate

[Авторизация через Google в Android и проверка токена на сервере](http://habrahabr.ru/post/229039/)

* [Внутренняя ошибка при авторизации google+. Нужно заполнить consent screen в консоли!!! ](http://stackoverflow.com/questions/15762904/an-internal-error-occurred-with-integration-of-google-plus-login)


### Получить программно key

```java
public void printHashKey() {
   try {
      PackageInfo info = getActivity().getPackageManager().getPackageInfo("com.gorbin.androidsocialnetworksextended.asne",
      PackageManager.GET_SIGNATURES);
      for (Signature signature : info.signatures) {
         MessageDigest md = MessageDigest.getInstance("SHA");
         md.update(signature.toByteArray());
         Log.d("HASH KEY:", Base64.encodeToString(md.digest(), Base64.DEFAULT));
      }
   } catch (PackageManager.NameNotFoundException e) {
   } catch (NoSuchAlgorithmException e) {
   }
   }
```

[получаем fingerprint для android для vk or googleplus](http://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate)

