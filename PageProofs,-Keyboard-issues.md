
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
to make keyboard shown abouve activity without any reaction from activity
```xml
android:windowSoftInputMode="adjustNothing"
```
### Open close keyboard
```java
private void showKeyboard(EditText editText) {
        InputMethodManager inputMethodManager = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
        inputMethodManager.showSoftInput(editText, InputMethodManager.SHOW_IMPLICIT);
    }
```
from dialogfragment
```java
private void showKeyboard() {
        getDialog().getWindow().setSoftInputMode(WindowManager.LayoutParams.SOFT_INPUT_STATE_VISIBLE);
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
from fragment
```java
private void hideKeyboard() {
        InputMethodManager imm = (InputMethodManager) getActivity().getSystemService(Context.INPUT_METHOD_SERVICE);
        imm.hideSoftInputFromWindow(getView().getWindowToken(), 0);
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

### Make edittext with done button
```xml
android:imeOptions="actionDone"
android:singleLine="true"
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