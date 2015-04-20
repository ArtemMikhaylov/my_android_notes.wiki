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