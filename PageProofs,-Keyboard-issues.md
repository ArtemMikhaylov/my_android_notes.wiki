**ширина правой части фиксирована по значению(70dp напр) или по содержимому(wrap_content), а левая часть растягиваясь заполняет все оставшееся пространство**

```xml
<LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

            <Element
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_weight="1"                
                android:adjustViewBounds="true"  //для ImageView
                android:maxWidth="400dp"/>  //не работает в данной ситуации, ограничить расширение 
                                            //до неприемлимого размера так не получится
                                            //решение состоит в том, чтобы использовать дргой лэйаут для -land, -large, etc 

        <Element
            android:layout_width="150dp" //or "wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="0"
            android:maxWidth="200dp">  //можно прописать, если у нас правый элемент "wrap_content"
                                      //и он увеличивается по содержимому. Так можно избежать вытеснение 
                                      //левого элемента полностью с экрана

</LinearLayout>
```

weight не работает, если LinearLayout заключен в ScrollView !!!

### KeyBoard

To prevent keyboard from pushing view up
```xml
<activity
   ...
   android:windowSoftInputMode="adjustPan"/> 
```
To set keyboard pushing view up (also its automatically open keyboard on activity start if EditText gets focus)
```xml
<activity ...
    android:windowSoftInputMode="adjustResize"/>
```