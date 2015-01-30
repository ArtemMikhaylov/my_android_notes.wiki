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
                android:maxWidth="400dp"/>  //так можно ограничить растяжение этого элемента,
                                            //чтобы он не становился неприемлемо большим на больших экранах 

        <Element
            android:layout_width="wrap_content" //or exact value (100 dp etc.)
            android:layout_height="wrap_content"
            android:layout_weight="0"
            android:maxWidth="200dp">  //можно прописать, если у нас правый элемент "wrap_content"
                                      //и он увеличивается по содержимому. Так можно избежать вытеснение 
                                      //левого элемента полностью с экрана

</LinearLayout>
```
