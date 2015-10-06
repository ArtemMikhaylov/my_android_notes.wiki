**References сложные графич элементы, код, реализации**
* [Раскраска для Андроид (цвета, onTouch, onMeasure, onDraw)](http://habrahabr.ru/post/254797/)
* [На вкус и цвет 2 – не RGB единым](http://habrahabr.ru/post/254895/)




* [Еще одна Змейка не в 30 строк на Android (Canvas, Surface)](http://habrahabr.ru/post/246817/)

Всего существует два способа реализации рисования на холсте (Canvas):

1. в основном потоке программы, в котором запускается активность, вы создаете собственный компонент View, затем вызываете метод `invalidate()` и обрабатываете создание графики в методе обратного вызова `onDraw()`;
(статичная картинка или не слишком динамичная анимация.)

2.  в отдельном потоке через объект ```SurfaceView```(подойдет, если планируете рисовать что-то тяжелое и динамичное)

```java
public class MainActivity extends Activity {

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(new DrawView(this));
  }

  class DrawView extends View {

    public DrawView(Context context) {
      super(context);
    }
    
    @Override
    protected void onDraw(Canvas canvas) {
      canvas.drawColor(Color.GREEN);
    }    
  }  
}
```



Любой цвет в Android содержит свойство прозрачности (альфа-канал). Указать его можно при создании описывающей цвет переменной, используя методы argb() и parseColor():

```java
// Делаем цвет красным и наполовину прозрачным
int opacity = 127;
int intColor = Color.argb(opacity, 255, 0, 0);
int parsedColor = Color.parseColor("#7FFF0000");
```

Но мы можем задать прозрачность уже существующего объекта Paint с помощью метода setAlpha():

```java
int opacity = 127;
myPaint.setAlpha(opacity);
```

Класс Path
Класс Path формирует множественный контур геометрических путей, состоящих из прямых линейных сегментов, квадратичных и кубических кривых. Для установки точек и перемещения линий (или кривых) используются методы moveTo() и lineTo(). Например, с помощью класса Path можно нарисовать пятиконечную звезду:

```java
Path p = new Path(); 
p.moveTo(50, 0); 
p.lineTo(25, 100); 
p.lineTo(100,50); 
p.lineTo(0,50); 
p.lineTo(75,100); 
p.lineTo(50,0); 

ShapeDrawable d = new ShapeDrawable(new PathShape(p, 100, 100)); 
d.setIntrinsicHeight(100); 
d.setIntrinsicWidth(100); 
d.getPaint().setColor(Color.YELLOW); 
d.getPaint().setStyle(Paint.Style.STROKE); 
```
```java
canvas.drawColor(Color.GREEN);  //закрашивает канву цветом

invalidate ()     //метод View // Вызываете его и он в свою очередь вызовет onDraw.
invalidate (int l, int t, int r, int b)  //перерисовывает только часть по координатам
```

### Links

* [stackoverflow drawing-in-a-fragment-in-android](http://stackoverflow.com/questions/23280685/drawing-in-a-fragment-in-android)

[http://developer.alexanderklimov.ru/android/views/surfaceview.php](http://developer.alexanderklimov.ru/android/views/surfaceview.php)