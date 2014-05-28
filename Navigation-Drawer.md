### Links

[Creating a navigation drawer  android developers](https://developer.android.com/training/implementing-navigation/nav-drawer.html)

**DrawerLayout exists only in support v4**

[You need use support v4 anyways, if you want use Navigation Drawer or ViewPager](http://stackoverflow.com/questions/20240581/android-what-is-equivalent-class-of-drawerlayout-when-not-using-support-library)

Note: ProjectX solution about navigation drawer, menu items, and adapter.

* [Optimizing drawer](http://stackoverflow.com/questions/18343018/optimizing-drawer-and-activity-launching-speed)

**Solution 1**

```java
private void closeDrawerWithDelay() {
        new Handler().postDelayed(new Runnable() {

            @Override
            public void run() {
                mDrawerLayout.closeDrawers();
            }
        }, 300);
    }
```

**Solution 2**

