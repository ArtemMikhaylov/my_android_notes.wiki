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


### Toasts
```java
 Toast.makeText(this, "Нажата кнопка ОК", Toast.LENGTH_LONG).show();
```