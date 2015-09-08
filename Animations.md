* [Reveal для всех!](http://habrahabr.ru/post/243541/)
* [Анимации c помощью Transitions API, Transitions-everywhere library](http://habrahabr.ru/post/243363/)
* [Как мы учили кнопку плавать](http://habrahabr.ru/company/surfingbird/blog/245629/)
*[Урок 20. Анимация](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/56-urok-20-animatsija)


Создаем следующие файлы в папке res/anim:

### Animations on startActivity  and onBackPressed
On some devices (for example galaxy s3 android 4.3) there's default animation

To disable animation onBackPressed:
```java
@Override
public void onBackPressed() {
        super.onBackPressed();
        overridePendingTransition(0, 0);
}
```
To disable animation on startActivity (but after that, keyboard doesn't show up automatically !!!):
```java
intent.setFlags(Intent.FLAG_ACTIVITY_NO_ANIMATION);
```
Another approch, that doesn't have an issue with keyboard
```java
startActivityForResult(intent, REQUEST_CODE_ADD_TEXT);
overridePendingTransition(0,0);
```
If you need it for all application, than best approach is put this item in your app theme style (no issue with keyboard also):
```xml
<item name="android:windowAnimationStyle">@null</item>
```
http://stackoverflow.com/questions/6972295/switching-activities-without-animation
