**Page Navigation**
* [Get current Locale](https://github.com/ArtemMikhaylov/my/wiki/Locale,-change-language#get-current-locale)
* [Changing language programatically](https://github.com/ArtemMikhaylov/my/wiki/Locale,-change-language#changing-language-programatically)

**links**
* http://snowpard-android-ru.blogspot.ru/2013/03/android.html
* http://android-helper.com.ua/multilanguage/
* http://developer.alexanderklimov.ru/android/locale.php
* http://habrahabr.ru/post/125812/

Ресурсы из каталога `res/values` считаются ресурсами по умолчанию. Они отображаются в том случае, когда система не найдет ресурсы для текущей локали устройства.

`res/values-ru/strings.xml`

Если мы захотим разделить англичан и американцев, тогда придется создавать два каталога: `res/values-en-rUK` и `res/values-en-rUS`

 удалим теперь ресурс из файла res/values/strings.xml. На устройстве выберем какой-нибудь другой язык, например, итальянский. В этом случае вы увидите что-то непонятное, скорее всего вы получите сообщение об ошибке.

Отсюда можно сделать вывод, что вам необходимо следить за ресурсами по умолчанию. 

локализовать можно не только строковые ресурсы. В разных странах принято рисовать какой-нибудь объект в соответствии со своими традициями, например, изображение почтового ящика. В этом случае вы можете создать каталог /res/drawable-de, в котором будут находиться изображения, предназначенные для немцев.

### Get current Locale
* [What is the list of supported languages/locales on Android?](http://stackoverflow.com/questions/7973023/what-is-the-list-of-supported-languages-locales-on-android)

Из УНФО (судя по всему сильно избыточный код, но работает, проверено)
```java
public static boolean isRusLocation(Context context) {
        Locale locale = context.getResources().getConfiguration().locale;
        String language = locale.getLanguage();
        if((locale.equals("русский") || locale.equals("ru") ||
                locale.equals("ru_RU") || locale.equals(new Locale("ru")) || locale.equals(new Locale("ru_RU"))
                || language.equals("русский")) || locale.getLanguage().equals("ru_RU") || language.equals("ru")) {
            return true;
        } else {
            return false;
        }
    }
```
Из Барнабаса (не проверено)
```java
//get locale param for request
public String getLocaleParam(Context context) {
        Locale locale = context.getResources().getConfiguration().locale;
        switch (locale.getLanguage()) {
            case "Ru_ru":
                return "RU";
            default:
                return "";
        }
    }
```


### Changing language programatically

There's two ways to reflect changes:

1) restart app
```java
private void restartApp() {
        Intent i = getBaseContext().getPackageManager().getLaunchIntentForPackage(getBaseContext().getPackageName() );
        i.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);
        startActivity(i);    
        this.finish();
}
```

2) everywere set text for view programatically
```java
private void updateTexts() {
   txt_hello.setText(R.string.hello_world);
```