* [Ограничение размеров UI компонентов в Андроид. Overriding OnMeasure](http://www.pandacoder.com/overriding_onmeasure/#comment-794)

```java 
public final void measure (int widthMeasureSpec, int heightMeasureSpec)
```
Added in API level 1
This is called to find out how big a view should be. The parent supplies constraint information in the width and height parameters.

The actual measurement work of a view is performed in `onMeasure(int, int)`, called by this method. Therefore, only `onMeasure(int, int)` can and must be overridden by subclasses.

Parameters
widthMeasureSpec	Horizontal space requirements as imposed by the parent
heightMeasureSpec	Vertical space requirements as imposed by the parent

http://developer.android.com/reference/android/view/View.html#onMeasure(int,int)
```java
protected void onMeasure (int widthMeasureSpec, int heightMeasureSpec)
```

Added in API level 1
Measure the view and its content to determine the measured width and the measured height. This method is invoked by measure(int, int) and should be overriden by subclasses to provide accurate and efficient measurement of their contents.

CONTRACT: When overriding this method, you must call setMeasuredDimension(int, int) to store the measured width and height of this view. Failure to do so will trigger an IllegalStateException, thrown by measure(int, int). Calling the superclass' onMeasure(int, int) is a valid use.

The base class implementation of measure defaults to the background size, unless a larger size is allowed by the MeasureSpec. Subclasses should override onMeasure(int, int) to provide better measurements of their content.

If this method is overridden, it is the subclass's responsibility to make sure the measured height and width are at least the view's minimum height and width (getSuggestedMinimumHeight() and getSuggestedMinimumWidth()).

Parameters
widthMeasureSpec	horizontal space requirements as imposed by the parent. The requirements are encoded with View.MeasureSpec.
heightMeasureSpec	vertical space requirements as imposed by the parent. The requirements are encoded with View.MeasureSpec.