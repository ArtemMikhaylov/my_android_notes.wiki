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