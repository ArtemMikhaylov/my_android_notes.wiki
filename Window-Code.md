```java
public class EdgeOfWindow {
        public Rect touchArea;
    }
```

```java
//Rect methods
public void set (int left, int top, int right, int bottom)
public boolean contains (int x, int y)
public final int centerX ()
public final float exactCenterX ()
public void inset (int dx, int dy)  //видимо расширяет сужает rect //мб применить при маштабировании если 
                                    //рисовать окно rect'ом
public void offset (int dx, int dy)
public void offsetTo (int newLeft, int newTop)
public void setEmpty ()

```