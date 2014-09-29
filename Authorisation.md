[Как подписать приложение. Утилиты keytool и jarsigner](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/221-urok-123-kak-podpisat-prilozhenie-utility-keytool-i-jarsigner.html)

в процессе подписи и верификации участвуют закрытый/открытый ключи и сертификат

* [OAuth 2.0 простым и понятным языком](http://habrahabr.ru/company/mailru/blog/115163/)
* [https://vk.com/dev/auth_mobile](https://vk.com/dev/auth_mobile)
* [https://ru.wikipedia.org/wiki/OAuth](https://ru.wikipedia.org/wiki/OAuth)
* [https://ru.wikipedia.org/wiki/OpenID](https://ru.wikipedia.org/wiki/OpenID)
* [http://blog.notdot.net/2010/05/Authenticating-against-App-Engine-from-an-Android-app](http://blog.notdot.net/2010/05/Authenticating-against-App-Engine-from-an-Android-app)

* [GitHub AndroidSocialNetworks library](https://github.com/antonkrasov/AndroidSocialNetworks)

* [GitHub Android-VKontakte-SDK library](https://github.com/thest1/Android-VKontakte-SDK)

Авторизация происходит через WebViw, так что первый раз придется все равно логинится вконтакте.



* [GitHub Vkontakte, Twitter, FaceBook...  library](https://github.com/gorbin/ASNE)
* http://habrahabr.ru/post/237095/ 

http://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate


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

**NOte** чтобы добраться до keytool нужно попасть в Java jdk bin вроде бы,  чтобы на Mac OS попасть туда, 
нужно сначала перейти в корень диска