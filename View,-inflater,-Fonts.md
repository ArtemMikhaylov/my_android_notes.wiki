**Page navigation**
* [Button](https://github.com/ArtemMikhaylov/my_android_notes/wiki/View,-inflater,-Fonts#button)
* [TextView](https://github.com/ArtemMikhaylov/my/wiki/View,-inflater,-Fonts#textview)
* [ListView](https://github.com/ArtemMikhaylov/my/wiki/View,-inflater,-Fonts#listview)
* [EditText](https://github.com/ArtemMikhaylov/my/wiki/View,-inflater,-Fonts#edittext)
* [ProgressBar](https://github.com/ArtemMikhaylov/my/wiki/View,-inflater,-Fonts#progressbar)

**references**
* [Введение в новый CoordinatorLayout](http://habrahabr.ru/post/265119/)
* [Овладение Coordinator Layout](http://habrahabr.ru/post/270121/) (крутые анимации с экшн баром как в гугловских аппах, swipe card to remove, и др)
* [Андроид — кастомные View или ToggleButton 4x4](http://habrahabr.ru/post/254527/)

### Layouts
[http://developer.android.com/reference/android/widget/RelativeLayout.LayoutParams.html](http://developer.android.com/reference/android/widget/RelativeLayout.LayoutParams.html)

http://developer.android.com/guide/topics/ui/declaring-layout.html#CommonLayouts

```xml
android:layout_gravity="bottom|right"
```

### Inflater
* [LayoutInflater doc](http://developer.android.com/reference/android/view/LayoutInflater.html)
* [startandroid inflater](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/80-urok-40-layoutinflater-uchimsja-ispolzovat.html)

```java 
public View inflate (int resource, ViewGroup root, boolean attachToRoot)
```

`resource` - ID layout-файла, который будет использован для создания `View`. Например - `R.layout.main`

`root` – родительский `ViewGroup`-элемент для создаваемого `View`. `LayoutParams` от этого `ViewGroup` присваиваются создаваемому `View`.

`attachToRoot` – присоединять ли создаваемый `View` к root. Если `true`, то `root` становится родителем создаваемого `View`. Т.е. это равносильно команде `root.addView(View)`.  Если `false` – то создаваемый View просто получает `LayoutParams` от `root`, но его дочерним элементом не становится.

```java
LayoutInflater ltInflater = getLayoutInflater();
```
or
```java
LayoutInflater inflater = (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
```
```java
View view = ltInflater.inflate(R.layout.text, null, false);        
```
```java
LayoutParams lp = view.getLayoutParams();  //если в inflate parent==null, то layoutParams вернет null "от родителя view и должен был получить LayoutParams"
```
```java
linLayout.addView(view);
```

Обратите внимание на класс элементов. В первом случае - это LinearLayout, а во втором - RelativeLayout. Т.е. метод inflate вернул нам не созданные из layout-файла View-элементы, а те, что мы указывали как root. А созданные из layout-файла View элементы он добавил в root как дочерние аналогично команде addView. Это произошло потому, что мы указали true в третьем параметре (attachToRoot) метода inflate.


```java
//перегруженный inflate  //Class LayoutInflater
public View inflate(int resource, ViewGroup root) {
       return inflate(resource, root, root != null);
 }
```

```java
item.getLayoutParams().width = LayoutParams.MATCH_PARENT;
item.setBackgroundColor(colors[i % 2]);
```
### View

```java
view.performClick();  //smulate a click
view.performLongClick ();
```

### Обработка клика через xml (только для Activity)
```xml
android:onClick="onSomeClick"
```
```java
public void onClickStart(View v) {
    //Требования к методу: public, void и на вход принимает View
}
```

### Button

* Use `android.support.v7.widget.AppCompatButton`  to be able to use `app:backgroundTint="@color/colorAccent"` for preLolipop


Typical bordless buttons
```xml
        <TextView
            android:id="@+id/btnCancel"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/cancel"            
            style="@style/Base.Widget.AppCompat.Button.Borderless" />

        <TextView
            android:id="@+id/btnSend"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/send"            
            style="@style/Base.Widget.AppCompat.Button.Borderless.Colored" />
```

### TextView
* [Text Selection](http://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0-changes.html#behavior-text-selection)
* [Text Selection хабр подробно](http://habrahabr.ru/post/271737/)
* [See Also showing text in WebView instead of TextView](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#formating-text-for-showing-in-webview-instead-of-textview)

To make one line text with ... at end
```xml
android:ellipsize="end"
android:maxLines="1"
android:singleLine="true"
```
* http://envyandroid.com/cut-off-long-lines-with-ellipsize/
* http://stackoverflow.com/questions/13313996/what-does-ellipsize-mean-in-android


`TextView `умеет выводить базовый HTML: 
```java
textView.setText(Html.fromHtml(“<b>Hello!</b>”));
```
```xml
<TextView
    android:autoLink="all"
    android:linksClickable="true" />
```
* [Stackoverflow: How do I make links in a TextView clickable?](http://stackoverflow.com/questions/2734270/how-do-i-make-links-in-a-textview-clickable)
* [StackOverFlow: Android: textview hyperlink](http://stackoverflow.com/questions/9852184/android-textview-hyperlink)

**Можно установить отсуп для каждой первой страки абзаца:**
```java
content.setText(createIndentedText(post.fulltext,80,0)); //отступ примерно 3 - 3,5 символа
...
public SpannableString createIndentedText(String text, int marginFirstLine, int marginNextLines) {
        SpannableString result=new SpannableString(text);
        result.setSpan(new LeadingMarginSpan.Standard(marginFirstLine, marginNextLines),0,text.length(),0);
        return result;
}
```

```java
//создаем доп перенос (расстояние между параграфами)
public static String addParagraphMargin(String str) {
        String result = str.replace("\n", "\n\n");
        return result;
    }
```


### EditText

* [Курсор EditText](http://stackoverflow.com/questions/11649234/change-edittext-cursor-color)
* [Кастомный ](http://devcolibri.com/4703)
* [Library to customize setError error popup (sherifelkhatib/WidgyWidgets)](https://github.com/sherifelkhatib/WidgyWidgets)

Убрать выдвижение клавиатуры при создании активити
[stackoverflow](http://stackoverflow.com/questions/1555109/stop-edittext-from-gaining-focus-at-activity-startup)
```xml
 <activity android:name=".activities.AuthActivity"
            android:windowSoftInputMode="stateHidden"
```

### ListView

```xml
<ListView ...
        android:choiceMode="singleChoice"
        android:divider="@android:color/transparent"
        android:dividerHeight="0dp"
/>
```

**Bug: не срабатывает клик на item (AdapterView.OnItemClickListener), если в item'е есть TextView c 
атрибутом android:linksClickable="true"**

[Solution on stackOverFlow](http://stackoverflow.com/questions/7959409/android-listview-doesnt-receive-onitemclick-for-textview-with-clickable-links)

To resolve this you can add `android:descendantFocusability="blocksDescendants"` you your ListView's rows layout xml. - тогда клик не обрабатывается, только если попадает на `TextView` c `android:linksClickable="true`

**Context menu for item**

```java
// добавляем контекстное меню к списку
 registerForContextMenu(lvData);
...
public void onCreateContextMenu(ContextMenu menu, View v,
      ContextMenuInfo menuInfo) {
    super.onCreateContextMenu(menu, v, menuInfo);
    menu.add(0, CM_DELETE_ID, 0, R.string.delete_record);
  }

public boolean onContextItemSelected(MenuItem item) {
    if (item.getItemId() == CM_DELETE_ID) {
      // получаем из пункта контекстного меню данные по пункту списка
      AdapterContextMenuInfo acmi = (AdapterContextMenuInfo) item
          .getMenuInfo();
...
```

### ProgressBar

* [Klimov ProgressBar](http://developer.alexanderklimov.ru/android/views/progressbar.php)

### Solutions

**UNFO объединение checkBox, и TextView, - общий клик** 
Если вешать слушатель на Layout, то при нажатии на CheckBox,  слушаетль Layout'a не отрабатывает, поэтому было использовано решение поместить layout в FrameLayout, и поверх него наложить прозрачное пустое View,  которое и принимает на себя клик)

```xml
<FrameLayout android:layout_width="match_parent" android:layout_height="wrap_content">
      <RelativeLayout
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"
                ...>

                <CheckBox .....
                          />

                <TextView ..... />

       </RelativeLayout>
        
       <View android:id="@+id/clicker" android:layout_width="match_parent" android:layout_height="match_parent"/>
                  
</FrameLayout>
```

### Fonts

[If you need to set one font for all TextViews](https://gist.github.com/artem-zinnatullin/7749076)