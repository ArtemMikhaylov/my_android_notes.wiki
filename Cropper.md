```java
 // An edge of the crop window will snap to the corresponding edge of a              //если расстояние от края обрезалки до края картинки становиться меньше данного значения, то
    // specified bounding box when the crop window edge is less than or equal to       // грань обрезалки автоматически прицепляется (подгоняется) к краю картинки
    // this distance (in pixels) away from the bounding box edge.
    private float mSnapRadius;
```

```java
private static float adjustLeft(float x, Rect imageRect, float imageSnapRadius, float aspectRatio) {

        float resultX = x;

        if (x - imageRect.left < imageSnapRadius)
            resultX = imageRect.left;               //цепляем к краю картинки

        else
        {
            // Select the minimum of the three possible values to use
            float resultXHoriz = Float.POSITIVE_INFINITY;
            float resultXVert = Float.POSITIVE_INFINITY;

            // Checks if the window is too small horizontally
            if (x >= Edge.RIGHT.getCoordinate() - MIN_CROP_LENGTH_PX)            //не даем съузить обрезалку меньше мин ширины
                resultXHoriz = Edge.RIGHT.getCoordinate() - MIN_CROP_LENGTH_PX;

            // Checks if the window is too small vertically
            if (((Edge.RIGHT.getCoordinate() - x) / aspectRatio) <= MIN_CROP_LENGTH_PX)             //не даем съузить обрезалку меньше мин высоты  (может произойти когда тянем за угол (стороны изменяются пропорц))
                resultXVert = Edge.RIGHT.getCoordinate() - (MIN_CROP_LENGTH_PX * aspectRatio);

            resultX = Math.min(resultX, Math.min(resultXHoriz, resultXVert));                   // какгого?  зачем сравнивать с двумя бесконечностями?
        }
        return resultX;
    }
```