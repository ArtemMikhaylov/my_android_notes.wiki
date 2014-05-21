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


### EditText

[Курсор EditText](http://stackoverflow.com/questions/11649234/change-edittext-cursor-color)