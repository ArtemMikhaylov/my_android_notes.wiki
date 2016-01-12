* [Maintaining Compability for material theme (android developers)](http://developer.android.com/training/material/compatibility.html#SupportLib)
* [Хабр, прилож сбербанка, стили для TextView, EditText, ActionBar](http://habrahabr.ru/company/google/blog/273945/)

To obtain material design styles and customize the color palette with the Android v7 Support Library, apply one of the Theme.AppCompat themes:

```xml
<!-- extend one of the Theme.AppCompat themes -->
<style name="Theme.MyTheme" parent="Theme.AppCompat.Light">
    <!-- customize the color palette -->
    <item name="colorPrimary">@color/material_blue_500</item>
    <item name="colorPrimaryDark">@color/material_blue_700</item>
    <item name="colorAccent">@color/material_green_A200</item>
</style>
```

Для избежание дублирования кода, для удобства управления им, гибкости, для избежания громозкости разметки. Для ПОВТОРЯЮЩИХСЯ элементов, таких как кнопки, поля заполнения, НЕОБХОДИМО ИСПОЛЬЗОВАТЬ СТИЛИ !!!  

Первая надстройка над разметкой - это стиль, и уже далее над стилем dimen'сы, color'сы etc.

В стили просто выносятся атрибуты элементов, элемент наследующий стиль, может переопределить любой атрибут.
```xml
<style name="auth_field_with_icon_and_frame_edit_text">
        <item name="android:layout_width">match_parent</item>
        <item name="android:layout_height">wrap_content</item>
        <item name="android:layout_gravity">center_vertical</item>
        <item name="android:layout_marginLeft">@dimen/login_edit_text_margin_left</item>   <!-- отступ от иконки -->
        <item name="android:padding">0dp</item>
        <item name="android:singleLine">true</item>
        <item name="android:background">#00000000</item>
        <item name="android:textColor">@color/drawer</item>
        <item name="android:textColorHint">@color/light_red</item>
        <item name="android:textCursorDrawable">@null</item>   <!-- курсор того же цвета, что и ...  -->
    </style>
```
```xml
<EditText
     style="@style/auth_field_with_icon_and_frame_edit_text"
     android:id="@+id/etEmail"
     android:hint="e-mail"
     tools:visibility="gone"/>
```
