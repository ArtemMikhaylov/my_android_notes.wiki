**Page navigation**
* [Samples](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Ordering,-Comparable,-Comparator#samples)

Чтобы отсортировать имеющийся `List`, можно использовать метод `Collections.sort()`.  Для того, чтобы объекты сортировались, они должны реализовывать интерфейс `Comparable<T>` (для него применимы обобщенные типы) .  Реализуется классами, для которых задано “естественное упорядочивание”(другими словами обеспечивает упорядочивание по умолчанию). Классы `String, Date, Integer` и другие библиотечные классы реализуют интерфейс `Comparable`, каждый по-своему. (строки сортируются в алфавитном порядке, даты – в календарном, целые числа – в числовом). `Comparable<T>` содержит один метод `int compareTo(T o)` Метод сравнивает данный объект с объектом-параметром и возвращает отрицательное целое, ноль или положительное целое, если данный объект  меньше, равен или больше указанного объекта-параметра. Т.е. `return  -1;` -  данный объект перемещается к началу списка, `return 1;`  – к концу, `return 0;` - не перемещается.

![image](http://s57.radikal.ru/i158/1401/cc/41c972ac1c70.png)

```java
"a".compareTo("b"); //returns - 1
"b".compareTo("a"); //returns 1
"a".compareTo("a"); //returns 0
```

Сортировку также можно произвести, передавая в метод `sort()` наряду со списком, объект, реализующий интерфейс `Comparator  (sort(List o, Comparator c))` . При этом методы `compareTo()`, принадлежащие элементам списка, не будут вызываться. Вместо этого будет задействован метод `int compare(Object o1, Object o2)` из `Comparator`. Метод сравнивает первый объект со вторым по той же схеме, что и `compareTo()`. В таком случае элементы списка не обязаны реализовывать `Comparable`. 

![http://s002.radikal.ru/i200/1401/ef/ed896df8ba12.png](http://s002.radikal.ru/i200/1401/ef/ed896df8ba12.png)

### References
* http://docs.oracle.com/javase/7/docs/api/java/lang/Comparable.html
* http://docs.oracle.com/javase/7/docs/api/java/util/Comparator.html
* http://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#sort(java.util.List)

### Samples

**По умолчанию String.compareTo() перемещает пустые String "" в начало, нужно чтоб в конец.** 
Решение: 
```java
public class StringComparator implements Comparator<String> {
    @Override
    public int compare(String s, String s2) {
        if(s.equals("") && !s2.equals("")) {
            return 1;
        } else if(!s.equals("") && s2.equals("")) {
            return -1;
        } else {
            return s.compareTo(s2);
        }
    }
}
```
Comparable on long time created (earlier first)
```java
@Override
    public int compareTo(Comment another) {
        if(this.created > another.created) {
            return 1;
        } else {
            return -1;
        }
    }

Collections.sort(comments);
```