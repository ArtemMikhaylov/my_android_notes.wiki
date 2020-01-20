**Links**
* [На вкус и цвет 2 – не RGB единым](http://habrahabr.ru/post/254895/)


```java
int color = 0x222962;  //вариант шестнатиричного числа, представляющего цвет (не возможно передать через json)
String color = "#ffeac801"; //строковое представление шестнацитиричного формата цвета 
```
```java
int color = Color.parseColor("#ffaf1117") //преобразование из строкового значения в интовое
```
Or manually. You need to change `#` to `0x`, and if first two letters representing alpha channel is missing, place there `ff` or `FF` (which is equivalent).  'FF' - equals alpha 255, meaning 100% opacity. And that's it.

устанавливаем цвет для actionbar'a
```java
getSupportActionBar().setBackgroundDrawable(new ColorDrawable(Color.parseColor("#ffaf1117")));
getSupportActionBar().setDisplayShowTitleEnabled(false);
getSupportActionBar().setDisplayShowTitleEnabled(true);
```
```java
tvProject.setTextColor(0x222962);

        Drawable mDrawable = getResources().getDrawable(R.drawable.donate_circle_btn);
        mDrawable.setColorFilter(new PorterDuffColorFilter(0x222962, PorterDuff.Mode.MULTIPLY));
        if(android.os.Build.VERSION.SDK_INT < android.os.Build.VERSION_CODES.JELLY_BEAN) {
            btnDonateOne.setBackgroundDrawable(mDrawable);
        } else {
            btnDonateOne.setBackground(mDrawable);
        }
```

**Set collor to ProgressBar**
```java
progressBar.getIndeterminateDrawable().setColorFilter(
        Color.parseColor(getResources().getString(R.color.colorPrimary)), PorterDuff.Mode.MULTIPLY);
```