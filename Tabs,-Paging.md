Google  предлагает решение, но в нем возвращаются для страниц не фрагменты, а view.
* http://habrahabr.ru/post/236567/

https://developer.android.com/samples/SlidingTabsColors/src/com.example.android.common/view/SlidingTabLayout.html

https://developer.android.com/samples/SlidingTabsBasic/src/com.example.android.common/view/SlidingTabLayout.html


Если более 2-х табов, и нужны фрагменты, то хорошее решение:
* [jpardogo/PagerSlidingTabStrip](https://github.com/jpardogo/PagerSlidingTabStrip)
* [How to implement sliding tab navigation with multiple fragments](http://stackoverflow.com/questions/27160009/how-to-implement-sliding-tab-navigation-with-multiple-fragments)

Если таба всего два, то изображение с данной библиотекой спорно. Тогда наверное предется отказаться от фрагментов, и использовать View в качестве страниц. А все взаимодействе с LoaderManager'ом и т.п. осуществлять через хостовое активити. И использовать google sample.