Acivic Code
```java
public static Typeface getRobotoMedium() {
        if(robotoMedium == null) {
            robotoMedium = Typeface.createFromAsset(context.getAssets(), "fonts/Roboto-Medium.ttf");
        }
        return robotoMedium;
    }
...
date.setTypeface(FrontApp.getRobotoMedium());
```
[StackOverFlow How to set default font family for entire Android app ](http://stackoverflow.com/questions/16404820/how-to-set-default-font-family-for-entire-android-app)

http://stackoverflow.com/questions/10766716/set-font-for-all-textviews-in-activity