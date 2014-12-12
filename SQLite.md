**See Also**
* [ORM, ORMLite](https://github.com/ArtemMikhaylov/my/wiki/ORM,-ORMLite)

**Links**
* [Способы хранения данных в Android (SharedPref, SQLite, File System: простые примеры)](http://habrahabr.ru/post/245417/)
* [SQLite на Android (очень хорошая вводная информация)](http://alfalavista.ru/index.php/2013-06-18-22-25-47/373-sqlite-android)

Исключение дубликатов в полях Базы Данных то есть поддержка уникальных полей. Например можно сделать чтобы Города в списке не повторялись, а если будет попытка добавления города с таким же именем, то поле перезапишется. В данном примере COLUMN_CITY уникальное поле  (взято [отсюда](http://habrahabr.ru/post/245417/))
```java
private static final String DATABASE_CREATE = "create table "
    + TABLE_CITIES + "(" + COLUMN_ID
    + " integer primary key autoincrement, " + COLUMN_CITY + " text not null, 	UNIQUE(" + COLUMN_CITY + ") ON CONFLICT REPLACE);";
```
### Language of SQL requests (somewhere from habr)
* COUNT - производит номера строк или не-NULL значения полей которые выбрал запрос. 
* SUM - производит арифметическую сумму всех выбранных значений данного пол. 
* AVG - производит усреднение всех выбранных значений данного пол. 
* MAX - производит наибольшее из всех выбранных значений данного пол. 
* MIN - производит наименьшее из всех выбранных значений данного пол.
