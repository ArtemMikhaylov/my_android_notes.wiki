**Page navigation**
* [DialogFragment](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Dialogs,-DialogsFragments,-Toasts#dialogfragments)
* [DialogFragmetn without dialog buttons and dialog title executed from activity](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Dialogs,-DialogsFragments,-Toasts#dialogfragmetn-without-dialog-buttons-and-dialog-title-executed-from-activity)
* [Simple dialog fragment with title msg and buttons](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Dialogs,-DialogsFragments,-Toasts#simple-dialogfragment-with-title-and-buttons)
* [DialogFragemtn wihtout title and dialogButtons executed on Fragmetn](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Dialogs,-DialogsFragments,-Toasts#dialogfragemtn-wihtout-title-and-dialogbuttons-executed-on-fragmetn)
* [Activity as dialog](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Dialogs,-DialogsFragments,-Toasts#activity-as-dialog)
* [Toasts](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Dialogs,-DialogsFragments,-Toasts#toasts)


### Dialogs

* [android dev Dialogs](http://developer.android.com/guide/topics/ui/dialogs.html)
* [Климов DialogFragment](http://developer.alexanderklimov.ru/android/dialogfragment.php)

**To avoid default dismiss behavior for AlertDialog bttons (POSITIVE NEGATIVE)**
* [http://stackoverflow.com/questions/2620444/how-to-prevent-a-dialog-from-closing-when-a-button-is-clicked](http://stackoverflow.com/questions/2620444/how-to-prevent-a-dialog-from-closing-when-a-button-is-clicked)

```java
final AlertDialog d = new AlertDialog.Builder(context)
        .setView(v)
        .setTitle(R.string.my_title)
        .setPositiveButton(android.R.string.ok, null) //Set to null. We override the onclick
        .setNegativeButton(android.R.string.cancel, null)
        .create();

d.setOnShowListener(new DialogInterface.OnShowListener() {

    @Override
    public void onShow(DialogInterface dialog) {

        Button b = d.getButton(AlertDialog.BUTTON_POSITIVE);
        b.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View view) {
                // TODO Do something

                //Dismiss once everything is OK.
                d.dismiss();
            }
        });
    }
});
```
Пример диалога по отправке комментария из RuNews
```java
private void showAddCommentDialog() {
        AlertDialog.Builder alertDialog = new AlertDialog.Builder(mActivity);
        // Setting Dialog Title
        alertDialog.setTitle("Ваш комментарий:");
        // Setting Dialog Message
//        alertDialog.setMessage("Ваш комментарий:");

        final View customView = getActivity().getLayoutInflater().inflate(R.layout.add_comment_dialog, null);
        final EditText input = (EditText) customView.findViewById(R.id.etComment);

//        final EditText input = new EditText(mActivity);
//        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(
//                LinearLayout.LayoutParams.MATCH_PARENT,
//                LinearLayout.LayoutParams.MATCH_PARENT);
//        input.setLayoutParams(lp);


        if(comment != null) input.setText(comment);
//        int maxLength = 140;
//        input.setFilters(new InputFilter[] {new InputFilter.LengthFilter(maxLength)});
        alertDialog.setView(customView);
        // Setting Icon to Dialog
//        alertDialog.setIcon(R.drawable.button_reply_red);
        // Setting Positive "Yes" Button
        alertDialog.setPositiveButton("Отправить",
                new DialogInterface.OnClickListener() {
                    public void onClick(DialogInterface dialog, int which) {
                        if (input.getText().length() > 0) {
                            mActivity.showProgressDialog();
                            sendComment(input.getText().toString());
                            dialog.cancel();
                        }

                    }
                });
        // Setting Negative "NO" Button
        alertDialog.setNegativeButton("Отмена",
                new DialogInterface.OnClickListener() {
                    public void onClick(DialogInterface dialog, int which) {
                        // Write your code here to execute after dialog
                        dialog.cancel();
                    }
                });
        AlertDialog dialog = alertDialog.create();
        dialog.getWindow().setSoftInputMode(
                WindowManager.LayoutParams.SOFT_INPUT_STATE_ALWAYS_VISIBLE); //показываем клавиатуру при появлении диалога
        dialog.show();
    }
```
```java
dialog.setCancelable(false); //To prevent dismiss dialog box on back key pressed
dialog.setCanceledOnTouchOutside(false); //To prevent dismiss dialog box on outside touch
```

### DialogFragments

Можно испльзовать `onCreateView`,  отдаваемое view при этом будет помещено в content area диалога. Видимо словно мы добавили бы его через метод `setView` принадлежащий `AlertDialog.Builder`, или через метод `setContentView `принадлежащий `Dialog`

### DialogFragmetn without dialog buttons and dialog title executed from activity
```java
import android.app.Activity;
import android.os.Bundle;
import android.support.annotation.Nullable;
import android.support.v4.app.DialogFragment;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;

import ru.hemdal.R;

public class SetStatusDialog extends DialogFragment {
    private OnStatusPickedListener listener;

    @Override
    public void onAttach(Activity activity) {
        super.onAttach(activity);
        try {
            listener = (OnStatusPickedListener) activity;
        } catch (ClassCastException e) {
            throw new ClassCastException(activity.toString() + " must implement OnStatusPickedListener");
        }
    }

    @Nullable
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.dialog_set_status, container);
        getDialog().requestWindowFeature(Window.FEATURE_NO_TITLE); //don't show dialog title
        return view;
    }

    public interface OnStatusPickedListener {
        void onStatusPicked();
    }

}
```
```java
public class WorkRequestActivity ... implements SetStatusDialog.OnStatusPickedListener

private void showSetStatusDialog() {
        SetStatusDialog dialog = new SetStatusDialog();
        dialog.setArguments(getArgsForSetStatusDialog());  //set Bundle args to dialog if needed
        dialog.show(getSupportFragmentManager(), "SetStatusDialog");
}

@Override
public void onStatusPicked() {

}
```

### Simple dialogFragment with title and buttons
```java
import android.app.Activity;
import android.app.Dialog;
import android.content.DialogInterface;
import android.os.Bundle;
import android.support.annotation.NonNull;
import android.support.v4.app.DialogFragment;
import android.support.v7.app.AlertDialog;

public class DownloadingFailedDialog extends DialogFragment {
    private OnTryToDownloadListener listener;

    @Override
    public void onAttach(Activity activity) {
        super.onAttach(activity);
        try {
            listener = (OnTryToDownloadListener) activity;
        } catch (ClassCastException e) {
            throw new ClassCastException(activity.toString() + " must implement OnTryToDownloadListener");
        }
    }

    @NonNull
    @Override
    public Dialog onCreateDialog(Bundle savedInstanceState) {
        AlertDialog.Builder builder = new AlertDialog.Builder(getActivity());
        builder.setTitle(getString(R.string.dialog_loading_failed_title))
                .setMessage(getString(R.string.dialog_loading_failed_msg))
                .setPositiveButton(getString(R.string.ok), new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {
                    }
                })
                .setNeutralButton(getString(R.string.dialog_try_again), new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {
                        if (listener != null)listener.onTryToDownloadClick();
                    }
                });
        return builder.create();
    }

    public interface OnTryToDownloadListener {
        void onTryToDownloadClick();
    }
}
```


### DialogFragemtn wihtout title and dialogButtons executed on Fragmetn
```java
import android.os.Bundle;
import android.support.annotation.Nullable;
import android.support.v4.app.DialogFragment;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;

public class QrDialog extends DialogFragment {

    @Nullable
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.dialog_qr, container);
        getDialog().requestWindowFeature(Window.FEATURE_NO_TITLE); //don't show dialog title
        view.findViewById(R.id.btnShowWorks).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                CalendarFragment callBack = (CalendarFragment) getTargetFragment ();
                if (callBack != null) callBack.showWorksOfQrCode();
                dismiss();
            }
        });
        view.findViewById(R.id.btnShowCard).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                CalendarFragment callBack = (CalendarFragment) getTargetFragment ();
                if (callBack != null) callBack.showCardOfQrCodeObject();
                dismiss();
            }
        });
        return view;
    }

}
```
```java
private void showQrDialog() {
        QrDialog dialog = new QrDialog();
        dialog.setTargetFragment(this, REQUEST_QR_DIALOG);
        dialog.show(getFragmentManager(), "QrDialog");
}
```

### Activity as dialog

```xml
<style name="AppDialogTheme" parent="Theme.AppCompat.Light.Dialog">
        <!-- Customize your theme here. -->
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:windowNoTitle">true</item>
        <item name="colorAccent">@color/colorAccent</item>
   </style>
```
```xml
<activity android:name="..."
            android:theme="@style/AppDialogTheme"/>
```

### Bug: Dialog shrinks

Sometimes some views with `layout_width="wrap_content"` makes width of dialog are randomly more narrow than it should be. To solve this issue just wrap those views with some layout with `layout_width="match_parent"`. But it's not the better approach to solve this problem. Right solution for DialogFragment is [here](http://stackoverflow.com/a/27236008/3165400) , and for Activity is [here](http://stackoverflow.com/a/26158565/3165400)

### Toasts
```java
 Toast.makeText(this, "Нажата кнопка ОК", Toast.LENGTH_LONG).show();
```
```java
private static final int LONG_DELAY = 3500; // 3.5 seconds
private static final int SHORT_DELAY = 2000; // 2 seconds
```
position http://stackoverflow.com/questions/2506876/how-to-change-position-of-toast-in-android
```java
toast = Toast.makeText(getApplicationContext(), getString(R.string.wait), Toast.LENGTH_SHORT);
toast.setGravity(Gravity.TOP, 0, 100);  
toast.show();
```
cancel http://stackoverflow.com/questions/14503727/how-can-i-show-a-toast-for-a-specific-duration
```java
toast.cancel();
```