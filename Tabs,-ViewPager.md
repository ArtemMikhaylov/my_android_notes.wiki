**Page navigation**
* [Tabs](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#tabs)
* [GooglePress tabs](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#google-press-tabs)
* [GooglePlay tabs](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#google-play-tabs)
* [GoogleIO tabs](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#googleio-tabs)
* [Colors, styles, etc for google tabs](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#colors-styles-etc-for-google-tabs)
* [Tabs without swipe](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#tabs-without-swipe)
* [ViewPager](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#viewpager)
* [Old](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#old)
* [FragmetnPagerAdapter FragmentPagerStateAdapter](https://github.com/ArtemMikhaylov/my/wiki/Tabs,-ViewPager#fragmentpageradapter--vs-fragmentstatepageradapter)


### Tabs
* [stackoverflow actionmode depricated](http://stackoverflow.com/questions/26540078/use-tab-with-new-toolbar-appcompat-v7-21)
* [http://stackoverflow.com/questions/24473213/action-bar-navigation-modes-are-deprecated-in-android-l](http://stackoverflow.com/questions/24473213/action-bar-navigation-modes-are-deprecated-in-android-l)

### Google Press Tabs
Если надо как в PlayPress, чтобы выбранный таб находился по центру(хоть он первый, хоть последний), подходит библиотека: 
* [/astuetz/PagerSlidingTabStrip библиатека для табов, как в RuNews](https://github.com/astuetz/PagerSlidingTabStrip)

### Google Play Tabs
Если нужно чтобы табы были от левого края всегда. (как googleplay) тогда нужно брать примеры на android developer, добавлять классы оттуда, и реализовывать. Табы не заполняют всю ширину, если таба всего 2, то их ширина по содержимому, и они оба прижаты к левому краю.

### GoogleIO tabs
Если нужно чтоб 2 таба равномерно заполняли TabLayout, то пример googleIO
* https://github.com/google/iosched/blob/master/android/src/main/java/com/google/samples/apps/iosched/ui/widget/SlidingTabLayout.java
* https://github.com/google/iosched/blob/master/android/src/main/res/layout/activity_my_schedule_narrow.xml

В googleIO за равномерность табов отвечает метод
```java
mSlidingTabLayout.setDistributeEvenly(true);
```
### Colors, styles, etc for google tabs
```java
//color of tablayout
mSlidingTabLayout.setBackgroundColor(getResources().getColor(R.color.theme_primary)); 
//color of selected tab underline
mSlidingTabLayout.setSelectedIndicatorColors(getResources().getColor(R.color.tab_selected_strip));
```
```java
//style of text in tabview
mSlidingTabLayout.setCustomTabView(R.layout.tab_indicator, android.R.id.text1);
```
```xml
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    style="@style/TabIndicator"
    android:id="@android:id/text1"
    android:background="?android:selectableItemBackground"
    android:layout_width="wrap_content"
    android:paddingLeft="16dp"
    android:paddingRight="16dp"
    android:layout_height="48dp"
    android:gravity="center"
    android:textColor="@color/tab_text_color"
    android:textSize="12sp"
    android:textStyle="@integer/font_textStyle_medium"
    android:fontFamily="@string/font_fontFamily_medium"
    android:textAllCaps="true" />
```

### Tabs without swipe
Если нужны табы, так чтобы контент не свайпился (напр. в случае конфликтов свайпа), тогда видимо придется брать гугловские примеры, и переделывать их (передавать слушателем активити, как то заменять взаимодействие с viewpager, etc). По умолчанию, в примпре googleIO, если TabLayout'у не назанчить viewPager, то tablayout не отображается в принципе.  

### ViewPager

view pager height = wrap_content
```java
public class ViewPagerHeightWrapContent  extends ViewPager {

    public ViewPagerHeightWrapContent(Context context) {
        super(context);
    }

    public ViewPagerHeightWrapContent(Context context, AttributeSet attrs){
        super(context, attrs);
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        super.onMeasure(widthMeasureSpec, heightMeasureSpec);
        int height = 0;
        for(int i = 0; i < getChildCount(); i++) {
            View child = getChildAt(i);
            child.measure(widthMeasureSpec, MeasureSpec.makeMeasureSpec(0, MeasureSpec.UNSPECIFIED));
            int h = child.getMeasuredHeight();
            if(h > height) height = h;
        }
        heightMeasureSpec = MeasureSpec.makeMeasureSpec(height, MeasureSpec.EXACTLY);
        super.onMeasure(widthMeasureSpec, heightMeasureSpec);
    }
}
```

### Old

* [AndroidDevelopers Creating Swipe Views with Tabs](http://developer.android.com/training/implementing-navigation/lateral.html)


**NOTE onResume() , setUserVisibleHint(boolean isVisibleToUser)** 

`onResume` срабатывает сразу и у текущего фрагмента, и у обоих соседних. Хотя к активити added только текущий.
есть метод в фрагменте 
```java
//судя по всему срабатывает при каждой смене позиции фрагмента в пэйджере
@Override
    public void setUserVisibleHint(boolean isVisibleToUser) {
        super.setUserVisibleHint(isVisibleToUser);
//isVisibleToUser true if this fragment's UI is currently visible to the user (default), false if it is not.
```

### FragmentPagerAdapter  vs FragmentStatePagerAdapter

**ЕСЛИ ВЫЛЕТАЕТ !!! НУЖНО ПОПРОБОВАТЬ ПОМЕНЯТЬ ОДИН НА ДРУГОЙ**
ХЗ, чисто эксперементально использую тот, с которым не вылетает, то один то другой


**issue** вылетает с таким логом при повороте экрана в TimePlanner, если использовать  `FragmentStatePagerAdapter`.  Там `ViewPager` в nested фрагменте. который соответственно не `setRetainInstance`, 
родительский  `fragment` `setRetainInstance(true)`

```xml
Process: com.divergent.timeplanner, PID: 358
    java.lang.RuntimeException: Unable to start activity ComponentInfo{com.divergent.timeplanner/com.divergent.timeplanner.activities.MainActivity}: java.lang.NullPointerException
            at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2305)
            at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2363)
            at android.app.ActivityThread.handleRelaunchActivity(ActivityThread.java:3924)
            at android.app.ActivityThread.access$1000(ActivityThread.java:161)
            at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1271)
            at android.os.Handler.dispatchMessage(Handler.java:102)
            at android.os.Looper.loop(Looper.java:157)
            at android.app.ActivityThread.main(ActivityThread.java:5356)
            at java.lang.reflect.Method.invokeNative(Native Method)
            at java.lang.reflect.Method.invoke(Method.java:515)
            at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:1265)
            at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1081)
            at dalvik.system.NativeStart.main(Native Method)
     Caused by: java.lang.NullPointerException
            at android.support.v4.app.FragmentManagerImpl.getFragment(FragmentManager.java:579)
            at android.support.v4.app.FragmentStatePagerAdapter.restoreState(FragmentStatePagerAdapter.java:211)
            at android.support.v4.view.ViewPager.onRestoreInstanceState(ViewPager.java:1286)
            at android.view.View.dispatchRestoreInstanceState(View.java:13632)
            at android.view.ViewGroup.dispatchRestoreInstanceState(ViewGroup.java:2832)
            at android.view.ViewGroup.dispatchRestoreInstanceState(ViewGroup.java:2838)
            at android.view.View.restoreHierarchyState(View.java:13610)
            at android.support.v4.app.Fragment.restoreViewState(Fragment.java:449)
            at android.support.v4.app.FragmentManagerImpl.moveToState(FragmentManager.java:964)
            at android.support.v4.app.FragmentManagerImpl.moveToState(FragmentManager.java:1121)
            at android.support.v4.app.FragmentManagerImpl.moveToState(FragmentManager.java:1103)
            at android.support.v4.app.FragmentManagerImpl.dispatchActivityCreated(FragmentManager.java:1901)
            at android.support.v4.app.FragmentActivity.onStart(FragmentActivity.java:567)
            at android.app.Instrumentation.callActivityOnStart(Instrumentation.java:1189)
            at android.app.Activity.performStart(Activity.java:5436)
            at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2278)
            at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2363)
            at android.app.ActivityThread.handleRelaunchActivity(ActivityThread.java:3924)
            at android.app.ActivityThread.access$1000(ActivityThread.java:161)
            at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1271)
            at android.os.Handler.dispatchMessage(Handler.java:102)
            at android.os.Looper.loop(Looper.java:157)
            at android.app.ActivityThread.main(ActivityThread.java:5356)
            at java.lang.reflect.Method.invokeNative(Native Method)
            at java.lang.reflect.Method.invoke(Method.java:515)
            at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:1265)
            at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1081)
            at dalvik.system.NativeStart.main(Native Method)
```


**ATTANTION NOTE Using TABs** 
maybe it's depricated note, with actione_mode
```java
//у fragmentTransaction не нужно вызывать commit()  !!!
@Override
    public void onTabSelected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
```  