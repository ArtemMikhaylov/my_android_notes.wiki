### NavigationDrawer

[Creating a navigation drawer  android developers](https://developer.android.com/training/implementing-navigation/nav-drawer.html)

**DrawerLayout exists only in support v4**

[You need use support v4 anyways, if you want use Navigation Drawer or ViewPager](http://stackoverflow.com/questions/20240581/android-what-is-equivalent-class-of-drawerlayout-when-not-using-support-library)

```java
boolean isDrawerOpen = drawerLayout.isDrawerOpen(GravityCompat.START);
```

Можно использовать андройдовскую button toogle с анимацией (см. barnabas, etc)

Но по сути в анимации нет смысла, если drawer выезжает поверх action-bar'a. Тогда можно просто ставить обычный home button, и вешать на него слушателя:
```java
 @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case android.R.id.home:    //button home
                mDrawerLayout.openDrawer(Gravity.LEFT);
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }
``` 


### Drawer stutter of closing animation 

[Discussion on Habrahabr](http://habrahabr.ru/post/220835/)

**Android guide**  [link](https://developer.android.com/reference/android/support/v4/widget/DrawerLayout.html)

`DrawerLayout.DrawerListener can be used to monitor the state and motion of drawer views. Avoid performing expensive operations such as layout during animation as it can cause stuttering; try to perform expensive operations during the STATE_IDLE state.`  - щито это значит?() Видимо что тяжелые операции нужно проводить когда Drawer в состоянии покоя.

**Solution 1**  Закрываем с небольшой задержкой, дав время создаться фрагменту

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

**Solution 2**  Создаем фрагмент после закрытия drawer'a

```java
    private class DrawerItemClickListener implements ListView.OnItemClickListener {
        @Override
        public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
            mPosition = position;
....

public void onDrawerClosed(View view) {
                getActionBar().setTitle(mTitle);
                invalidateOptionsMenu(); // creates call to onPrepareOptionsMenu()
                selectItem(mPosition);
            }
```