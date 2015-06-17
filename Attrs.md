To get any attribute from xml [stackoverflow](http://stackoverflow.com/questions/8037101/how-to-get-attributeset-properties) (any view can content any attr, e.g. you can add `android:hint` to `LinearLayout`, and then decide what to do with it in your code)

```java
public FilterSpinner(Context context, AttributeSet attrs) {
    int[] attrsArray = new int[] {
                android.R.attr.hint  //0
                android.R.attr.id, // 1
                android.R.attr.background, // 2
                android.R.attr.layout_width, // 3
        };
    TypedArray ta = context.obtainStyledAttributes(atrSet, attrsArray);
    String hint = ta.getString(0 /* index of attribute in attrsArray */);
    int id = ta.getResourceId(1, View.NO_ID);
    Drawable background = ta.getDrawable(2);
    int layout_width = ta.getDimensionPixelSize(3, ViewGroup.LayoutParams.MATCH_PARENT);
    ta.recycle();        
}

```