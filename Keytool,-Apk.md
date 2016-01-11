**Page navigation**
* [get-app-key-programmaticaly](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Keytool,-Apk#get-app-key-programmaticaly)
* [apk](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Keytool,-Apk#apk-decompiling)

### Keytool
* [Android Doc singing your app](http://developer.android.com/tools/publishing/app-signing.html)
* [Startandroid Как подписать приложение. Утилиты keytool и jarsigner](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/221-urok-123-kak-podpisat-prilozhenie-utility-keytool-i-jarsigner.html)
* [Как я потрл парль от кэйстор, но потом смог восстановить с помощью Jetbrains Idea](http://habrahabr.ru/post/245365/)

**Пут к debag.keystore**  
[получаем fingerprint для android для vk or googleplus](http://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate)
```xml
C:\Users\Artem\.android
//получаем fingerprint for vk or googleplay (SHA1)
keytool -list -v -keystore C:\Users\Artem\.android\debug.keystore -alias androiddebugkey -storepass android -keypass android
```


**Есть ключ, но подписать не удается через IDE, Ошибка Keystore was tampered with, or password was incorrect**

Решение: подписывать через командную строку!

Cначала нужно сгенерировать <your_module_name>-unsigned.apk.  

http://developer.android.com/tools/building/building-cmdline.html#ReleaseMode

Вызываем следующую команду в AndoidStudio (дирректория проекта (не модуля, а в которой все модули))
```xml
> gradlew.bat assembleRelease
```
Затем в папке build главного модуля находим это apk, и подписываем его ключом:

Переходим в папку C ProgramFiles Java jdk bin где находятся утилиты jarsigner и keytool
и отсюда выполняем команду jarsigner

Внимание, у ключа могут быть разные разрешения, они в данном случае как и имя, обчно .keystore .jks .key
```xml
jarsigner -keystore C:\путь_к_файлу\key.keystore -storepass yourkeystorepassword -keypass yourkeypassword C:\путь_к_файлу\yourapp.apk yourkeyallias
```
apk должен находится в дерректории, где его можно менять (т.е. не в таких папках как jdk bin, иначе будет ошибка)

Если после этого попытаться загрузить apk, то гугл выдаст такую ошибку: "Архив APK-файла не оптимизирован."

Необходимо проделать следующие операции с apk:
```xml
jarsigner -verify -verbose -certs C:\путь_к_файлу\my_application.apk
```
далее перейти в папку sdk  build-tools и выполнить команду утилитой zipalign
```xml
zipalign -v 4 С:\путь_к_файлу\your_project_name-unsigned.apk С:\путь_к_файлу\your_project_name.apk
```
После этого apk можно выкладывать на google play

ВНИМАНИЕ: у key обязат нужно указывать расширение (оно может не отображаться в windows, но оно есть в любом случае)

ВНИМАНИЕ: не стоит указывать директорию готового apk при выполнении ziplign в корень C:\, потому что перекидывает apk хз куда, а не в C.

**ОБщая инфа и некоторые полезные команды, Генерация ключа**

В процессе подписи и верификации участвуют закрытый/открытый ключи и сертификат. (далее все это - ключ)

IDE сама подписывает приложения debug ключом (в противном случае его не удалось бы установить на device).

Для создания ключа используется утилита [keytool](http://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html)

чтобы добраться до `keytool` нужно попасть в `Java jdk bin` 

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

http://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate


### Get App Key Programmaticaly 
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

### APK decompiling
* утилита xml-apk-parser
* [Модификация исходного кода android-приложения с использованием apk-файла](http://habrahabr.ru/post/244457/)