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