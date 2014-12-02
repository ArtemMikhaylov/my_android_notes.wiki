* [**Supporting Multiple Screens**](http://developer.android.com/guide/practices/screens_support.html)
* [**Metrics and Grid**](http://developer.android.com/design/style/metrics-grids.html)
* [**Dashboards statistic Screens**](http://developer.android.com/about/dashboards/index.html#Screens)
* [Training Supporting Different Screens](http://developer.android.com/training/basics/supporting-devices/screens.html)
* [Training / Designing for Multiple Screens](http://developer.android.com/training/multiscreen/index.html)
* [guide / Dimension](http://developer.android.com/guide/topics/resources/more-resources.html#Dimension)

* http://stackoverflow.com/questions/15847556/display-getsize-vs-dispaly-getwidth
*http://grepcode.com/file/repository.grepcode.com/java/ext/com.google.android/android/2.2_r1.1/android/util/TypedValue.java?av=f
* http://startandroid.ru/ru/uroki/vse-uroki-spiskom/38-urok-7-layout-parametry-dlja-view-elementov.html
* http://startandroid.ru/ru/uroki/vse-uroki-spiskom/10-kontent/pamjatka/40-edinitsy-izmerenija-chem-otlichaetsja-dp-dip-ot-px-screen-density.html

**Page navigation**
* [Razreshenie screen, desteny coef. android, dp, px, different folders for res](https://github.com/ArtemMikhaylov/myGuide/wiki/Screen,-Display,-Metrix,-px-dp#razreshenie-screen-desteny-coef-android-dp-px-different-folders-for-res)
* [Theory, Razreshenie, Glubina cveta](https://github.com/ArtemMikhaylov/myGuide/wiki/Screen,-Display,-Metrix,-px-dp#theory-razreshenie-glubina-cveta)
* [Formats](https://github.com/ArtemMikhaylov/myGuide/wiki/Screen,-Display,-Metrix,-px-dp#formats)
* [RGB](https://github.com/ArtemMikhaylov/myGuide/wiki/Screen,-Display,-Metrix,-px-dp#rgb)

### Razreshenie screen, desteny coef. android, dp, px, different folders for res

1. **Разрешение экрана - напр. 480px на 800px** т.е это прямоуголник экрана, картинка с разрешением 480*800px займет весь экран и при этом не будет ни сжата на растянута. **РАЗМЕР ЭКРАНА В ПИКСЕЛЯХ - ЭТО НЕ ФИЗИЧЕСКИЙ РАЗМЕР ЭКРАНА.**  (Galaxy S4 1920x1080)

2. **Физический размер экрана** измеряется в дюймах (диагональ)
         Google выделяет small, normal, large, xlarge 

3. **Плотность экрана** - количество пикселей на единицу длины. Обычно измеряется в dpi – dots
per inch (точек на дюйм). Android также ранжирует все многообразие значений плотности по
группам: ldpi, mdpi, hdpi, xhdpi. Каждой группе соответствует свое значение `коэф. Screen Density`, через который `dp `переводится в `px`:

- low (ldpi) = 0,75
- medium (mdpi) = 1
- tv (tvdpi) = 1,33
- high (hdpi) = 1,5
- extra high (xhdpi) = 2

Т.е. если View указан размер в 100dp, то на устройстве плотностью hdpi его ширина будет  100 х 1,5 = 150px

Density не дает масштабирования абсолютно пропорциального разнице в разрешениях экрана. Погрешность есть, но она невелика и является вполне приемлемой платой за способность приложения «сохранять форму» на разных устройствах.

**Для указания ширины, высоты и отступов View-элементов используются различные единицы измерения (ЕИ)**:

`dp` или `dip `- Density-independent Pixels (!Это не `dpi`). Абстрактная ЕИ, позволяющая приложениям выглядеть аналогично на экранах c разными разрешениями. Именно разрешениями, а не размерами! Если в 1-ый экран в 2 раза больше 2-го (у обоих одна и та же плотность, а значит один и тот же dp коэф). То кнопка на первном экрани будет такого же размера как на 2-ом в абсолютной величине, и она будет на 1-ом в два раза больше по отношению к размеру экрана, чем на 2-ом. Есле же плотность второго экрана будет в 2 раза меньше чем 1-го. То кнопка указанная в px, в абсолютном размере на 2-ом экране будет в 2 раза больше.    

`sp `- Scale-independent Pixels. This is like the dp unit, but it is also scaled by the user's font size preference

`pt` - 1/72 дюйма, определяется по физическому размеру экрана. Эта ЕИ из типографии.

`px `– пиксел, не рекомендуется использовать т.к. на разных экранах приложение будет выглядеть по-разному.

`mm `– миллиметр, определяется по физическому размеру экрана

`in `– дюйм, определяется по физическому размеру экрана.  1 in = 25,4 mm и 1 in = 72 pt

**Drawable resources for different screen densities** locates in different folders:
- drawable-hdpi
- drawable-mdpi   etc.

Это необходимо для более качественного отображения изображений. (т.к. если использовать один ресурс напр 100*100px, и указать его размер как 100*100dp, то в случае xhdpi это изображение будет растянуто на 200*200px, что может повлечь за собой ухудшение четкости изображения).

 
### Theory, Razreshenie, Glubina cveta

**Разреше́ние**— величина, определяющая количество точек (элементов растрового изображения) на единицу площади (или единицу длины). `//т.е. гурбо говоря разрешение - это плотность`
 Соответственно, чем выше разрешение экрана, тем больше точек отображается на той же площади и тем менее зернистой и более качественной будет ваша картинка. [Вики](http://ru.wikipedia.org/wiki/%D0%A0%D0%B0%D0%B7%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5_(%D0%BA%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D0%BD%D0%B0%D1%8F_%D0%B3%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B0))

Высокое разрешение изображения при малом размере плоскости отображающего устройства не позволит вывести на него всё изображение, либо при выводе изображение будет «подгоняться», например для каждого отображаемого пиксела будут усредняться цвета попадающей в него части исходного изображения.

Разрешением экрана монитора обычно называют размеры получаемого на экране изображения в пикселах: 800×600, 1024×768, 1280×1024, подразумевая разрешение относительно физических размеров экрана, а не эталонной единицы измерения длины, такой как 1 дюйм. Для получения разрешения в единицах ppi данное количество пикселов необходимо поделить на физические размеры экрана, выраженные в дюймах. 

**Глубина́ цве́та** (ка́чество цветопереда́чи, би́тность изображе́ния) — термин компьютерной графики, означающий объём памяти в количестве бит, используемых для хранения и представления цвета при кодировании одного пикселя растровой графики или видеоизображения.
Часто выражается единицей бит на пиксел (англ. bits per pixel, bpp).  [Подробнее](http://ru.wikipedia.org/wiki/%D0%93%D0%BB%D1%83%D0%B1%D0%B8%D0%BD%D0%B0_%D1%86%D0%B2%D0%B5%D1%82%D0%B0_%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D0%BE%D0%B9_%D0%BF%D0%B0%D0%BB%D0%B8%D1%82%D1%80%D1%8B)

### Formats

`.PNG` format;  24-битный - с поддержкой прозрачности 

### RGB

**RGB**(аббревиатура английских слов Red, Green, Blue — красный, зелёный, синий) — аддитивная цветовая модель, как правило, описывающая способ синтеза цвета для цветовоспроизведения.
В HTML используется #RrGgBb-запись, называемая также шестнадцатеричной: каждая координата записывается в виде двух шестнадцатеричных цифр, без пробелов (см. цвета HTML). Например, #RrGgBb-запись белого цвета — #FFFFFF.

Цвет представлен классом `android.graphics.Color`
ARGB цвет. Четыре числа в формате ARGB, по одному для каждого канала(Alpha, Red, Green, Blue).
Alfa канал задает прозрачность. 



