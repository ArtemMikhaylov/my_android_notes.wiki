* [Анимируем изменения размеров компонента в Android (разъезжающийся EditText)](http://habrahabr.ru/post/268889/)
* [Reveal для всех!](http://habrahabr.ru/post/243541/)
* [Анимации c помощью Transitions API, Transitions-everywhere library](http://habrahabr.ru/post/243363/)
* [Как мы учили кнопку плавать](http://habrahabr.ru/company/surfingbird/blog/245629/)
*[Урок 20. Анимация](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/56-urok-20-animatsija)
* [Что вы хотели знать про Android Animation Framework, но боялись спросить](http://habrahabr.ru/company/aviasales/blog/259639/)
* [Анимация переходов между двумя фрагментами](http://habrahabr.ru/post/270361/)  (Галерея, переход из сетки изображений в окно с подробностями с анимацией)
* [Material ProgressBar для pre-Lollipop ](http://habrahabr.ru/post/270317/)


**See also**
* [View, inflater, Fonts   (CoordinatorLayout анимации с actionbar, float btn, etc)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/View,-inflater,-Fonts)


Создаем следующие файлы в папке res/anim:

### Animations on startActivity  and onBackPressed
On some devices (for example galaxy s3 android 4.3) there's default animation

if you want to disable that animation for all app, then best approach is put this item in your app theme style
```xml
<item name="android:windowAnimationStyle">@null</item>
```
For only some activities look [here](http://stackoverflow.com/questions/6972295/switching-activities-without-animation)

**Other ways:**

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