**Page navigation**
* [android-materialshadowninepatch library](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Design,-material,-icons,-material-libraries#android-materialshadowninepatch--library)
* [Spinners](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Design,-material,-icons,-material-libraries#spinners)

**Links:**
* https://dribbble.com/
* http://www.nngroup.com/
* [http://materialdesignicons.com/](http://materialdesignicons.com/)
* http://www.icons4android.com/
* [https://www.iconfinder.com/](https://www.iconfinder.com/)
* [Игра с «материальными» цветами стала ещё проще](http://geektimes.ru/post/243155/)
* http://www.materialup.com/
* http://www.materialpalette.com/
* [android dev blog: Material Design on Android Checklist (можно показать дизайнеру) ](http://android-developers.blogspot.ru/2014/10/material-design-on-android-checklist.html)
* [Автоматизация ресайза PNG для iOS и Android приложений](http://habrahabr.ru/post/254177/)

**Material design libraries**

* **https://github.com/wasabeef/awesome-android-ui**

* https://github.com/navasmdc/MaterialDesignLibrary
* https://github.com/rey5137/material
* https://github.com/afollestad/material-dialogs


* [youtube видео про наиболее удачную библиотеку для floating button](http://www.youtube.com/watch?v=i_HwX5CEL6g)
* [youtube action button menu как в Evernote](http://www.youtube.com/watch?v=kiHHloCOs_Y)

### Floating button
[Google design guideline](https://www.google.com/design/spec/components/buttons-floating-action-button.html#)

### Spinners

* https://github.com/Lesilva/BetterSpinner

+ есть состояние "nothing selected", при котором в спинере показывается hint, при выборе айтема hint уходит над спиннером.
-/+ выглядит так, как будто можно там набирать текст (как EditText), но по факту нельзя (но если кругом edit text'ы, то хорошо смотрится)
- не работает onItemSelected, нужно много самому реализовывать (адаптер), чтобы заставить работать так как надо

* https://github.com/jaredrummler/Material-Spinner

- судя по всему нет состояния "nothing selected"

### Change color of icon using GIMP

1. На панели инструментов выбираем "выделение по цвету", и выдиляем иконку.
2. На панели инструментов выбираем "Плоская заливка" 
3. Ниже жмем на передний цвет, и в поле "HTML-разметка" вводим значение из <color> android
4. Заливаем выделенные области
5. Затем File -> Export as..  -> choose png / или просто файл -> перезаписать.

ATTENTION!!!  При таком подходе сильно падает качество!!! Я бы сказал неприемлемо!

[GIMP change icon color (more advanced)](http://www.benramey.com/2012/03/15/change-the-color-of-an-icon-with-gimp/)

Right way:
* Слои -> Создать слой (тип заливки слоя: прозрачный слой) ("color")
* Выделяем этот новый слой (он у нас доступен для редактирования в окне просмотра изображения (он прозрачен))
* Залеваем весь слой цветом, в который хотим покрасить иконку (На панели инструментов выбираем "Плоская заливка" , Ниже жмем на передний цвет, и в поле "HTML-разметка" вводим значение из <color> android, и заливаем полностью весь слой) (если цвет не устанавливается, то сначала Изображение->Режим->RGB) (Если заливка в принципе не работает -> двойной клик на иконку заливки, режим -> обычный)
* Далее прячем новый слой (eye button), чтобы можно было работать с нижним(исходным изображением), выделяем исходное слой
* Цвет -> Окрашивание -> Ok
* Цвет -> Инвертировать
* Создаем еще один слой ("mask"), заливаем его черным, и помещаем ниже исходного слоя
* Правой кнопкой мыши на исходный слой -> объеденить с предыдущим
* выделяем mask слой, цвет -> кривые -> поритаскиваем середину линии к верхнему краю -> ok 
* mask слой выделен,  Выделение -> Выделить всё,  Правка -> копировать
* правый клик мышки на "color" слой -> Добавить маску слоя (черный цвет полная прозрачнасть, Инвертировать маску checked)
* Правка -> Вставить
* Правый клик на плавающее выделение -> Прикрепить якорь
* выделить нужный слой, спрятать ненужный, видим результат
* Затем File -> Export as..  -> choose png / или просто файл -> перезаписать.




**OTHER LINKS**
* [10 анти-паттернов навигации в Android](http://habrahabr.ru/post/213097/)
* [Чистый Android: частые ошибки портирования с iOS](http://habrahabr.ru/company/istodo/blog/221335/)

### android-materialshadowninepatch  library

* [android-materialshadowninepatch](https://github.com/h6ah4i/android-materialshadowninepatch)

Задача стояла сделать белую кнопку на белом фоне, поэтому тень нужна была нормальная. В данной библиотеке весьма хорошо проработаны тени.
```groovy
compile 'com.h6ah4i.android.materialshadowninepatch:materialshadowninepatch:0.5.0'
``` 
Если вставлять в ShadowContainer Button, то касяки. Поэтому только TextView в качестве кнопки
```xml
<com.h6ah4i.android.materialshadowninepatch.MaterialShadowContainerView
      style="@style/btn_shadow_lay"
      app:shadowTranslationZ="2dp"
      app:shadowElevation="4dp">

       <TextView
          android:id="@+id/btnRegistration"
          style="@style/tv_btn_in_shadow_lay.main_btn"
          android:text="@string/registration"/>

</com.h6ah4i.android.materialshadowninepatch.MaterialShadowContainerView>
```
```xml
   <style name="btn_shadow_lay">
        <item name="android:layout_width">wrap_content</item>
        <item name="android:layout_height">wrap_content</item>
    </style>

    <style name="tv_btn_in_shadow_lay">
        <item name="android:layout_width">wrap_content</item>
        <item name="android:layout_height">wrap_content</item>
        <item name="android:paddingLeft">@dimen/btn_side_padding</item>
        <item name="android:paddingRight">@dimen/btn_side_padding</item>
        <item name="android:paddingTop">@dimen/btn_top_bottom_padding</item>
        <item name="android:paddingBottom">@dimen/btn_top_bottom_padding</item>
        <item name="android:layout_margin">@dimen/btn_margin_for_shadow</item>
        <item name="android:textAllCaps">true</item>
        <item name="android:textSize">16sp</item>
    </style>

    <style name="tv_btn_in_shadow_lay.main_btn">
        <item name="android:background">@drawable/main_app_btn_bkgr</item>
        <item name="android:textColor">@color/main_app_btn_text_color</item>
    </style>
```
```xml
    <!-- buttons -->
    <dimen name="shadow_translation_z">2dp</dimen>
    <dimen name="shadow_elevation">4dp</dimen>
    <dimen name="btn_side_padding">20dp</dimen>
    <dimen name="btn_top_bottom_padding">10dp</dimen>
    <dimen name="btn_margin_for_shadow">8dp</dimen>
```
Не пробовал, но можно попробовать програмно реализавать убирание тени при касании, и появление при опускании с помощью методов:
```xml
MaterialShadowContainerView shadowView =
        (MaterialShadowContainerView) findViewById(R.id.shadow_item_container);

float density = getResources().getDisplayMetrics().density;

shadowView.setShadowTranslationZ(density * 2.0f); // 2.0 dp
shadowView.setShadowElevation(density * 4.0f); // 4.0 dp
```