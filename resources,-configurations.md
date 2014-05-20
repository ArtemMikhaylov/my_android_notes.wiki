```java
if(android.os.Build.VERSION.SDK_INT>=11)
```



Доступ к систем иконкам (начинаются с `ic`)

```xml
android:icon="@android:drawable/ic_menu_view"
```  

```java
if (getResources().getConfiguration().orientation
                == Configuration.ORIENTATION_LANDSCAPE) {
```