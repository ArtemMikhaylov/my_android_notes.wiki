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
### Open close keyboard
```java
private void showKeyboard(EditText editText) {
        InputMethodManager inputMethodManager = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
        inputMethodManager.showSoftInput(editText, InputMethodManager.SHOW_IMPLICIT);
    }
```
```java
private void hideKeyboard() {
        // Check if no view has focus:
        View view = this.getCurrentFocus();
        if (view != null) {
            InputMethodManager inputManager = (InputMethodManager) this.getSystemService(Context.INPUT_METHOD_SERVICE);
            inputManager.hideSoftInputFromWindow(view.getWindowToken(), InputMethodManager.HIDE_NOT_ALWAYS);
        }
    }
```



### To Catch back press event when keyboard is visible
```java
import android.content.Context;
import android.util.AttributeSet;
import android.view.KeyEvent;
import android.widget.EditText;

public class BackPressCatcherEditText extends EditText {
    private OnBackPressedListener listener;

    public BackPressCatcherEditText(Context context) {
        super(context);
    }

    public BackPressCatcherEditText(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    public BackPressCatcherEditText(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    public void setOnBackPressedListener(OnBackPressedListener listener) {
        this.listener = listener;
    }

    @Override
    public boolean onKeyPreIme(int keyCode, KeyEvent event) {
        if (event.getAction() == KeyEvent.ACTION_UP && keyCode == KeyEvent.KEYCODE_BACK) {
            if(listener != null) listener.onBackPressedWhenKeyboardVisible();
            return true;
        }
        return super.onKeyPreIme(keyCode, event);
    }

    public interface OnBackPressedListener {
        void onBackPressedWhenKeyboardVisible();
    }
}
```
### Listen next done key event
```java
       editText.setOnEditorActionListener(new TextView.OnEditorActionListener() {
            @Override
            public boolean onEditorAction(TextView v, int actionId, KeyEvent event) {
                if(actionId== EditorInfo.IME_ACTION_NEXT || actionId == EditorInfo.IME_ACTION_DONE){
                    //do smth
                }
                return false;
            }
        });
```