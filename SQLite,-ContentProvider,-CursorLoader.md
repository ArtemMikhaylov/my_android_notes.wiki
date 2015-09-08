**See Also**
* [ORM, ORMLite](https://github.com/ArtemMikhaylov/my/wiki/ORM,-ORMLite)

**Links**
* [**jgilfelt/android-sqlite-asset-helper** библиотека, рекомендуют ее использовать для работы со sqlite](https://github.com/jgilfelt/android-sqlite-asset-helper)
* [Способы хранения данных в Android (SharedPref, SQLite, File System: простые примеры)](http://habrahabr.ru/post/245417/)
* [SQLite на Android (очень хорошая вводная информация)(есть пример с переводом image в байтовый массив)](http://alfalavista.ru/index.php/2013-06-18-22-25-47/373-sqlite-android)
* [**Android SQLite database and content provider - Tutorial (Vogella)**](http://www.vogella.com/tutorials/AndroidSQLite/article.html)
* [Android. Особенности работы с SQLite.](http://www.enterra.ru/blog/android_issues_with_sqlite/)
* [Realm видимо какая-то nosql библиотека](http://realm.io/news/realm-for-android/)

**Page navigation**
* [ContentValues](https://github.com/ArtemMikhaylov/my/wiki/SQLite#contentvalues)
* [execSQL, insert, delete, update](https://github.com/ArtemMikhaylov/my/wiki/SQLite#execsql-insert-delete-update)
* [query](https://github.com/ArtemMikhaylov/my/wiki/SQLite#query)
* [rawQuery](https://github.com/ArtemMikhaylov/my/wiki/SQLite#rawquery)
* [Sample of changing db structure onUpgrade](https://github.com/ArtemMikhaylov/my/wiki/SQLite#sample-of-changing-db-structure-onupgrade)
* [DataBase Transactions](https://github.com/ArtemMikhaylov/my/wiki/SQLite#database-transactions)
* [Cursor](https://github.com/ArtemMikhaylov/my/wiki/SQLite#cursor)
* [Some Architecter thinking](https://github.com/ArtemMikhaylov/my/wiki/SQLite#some-architecter-thinking)
* [SQLite clear](https://github.com/ArtemMikhaylov/my/wiki/SQLite#sqlite-clear)
* [ContentProvider](https://github.com/ArtemMikhaylov/my/wiki/SQLite#contentprovider)
* [CursorLoader](https://github.com/ArtemMikhaylov/my/wiki/SQLite#cursorloader)
* [Add filled sqlite db to app](https://github.com/ArtemMikhaylov/my/wiki/SQLite,-ContentProvider,-CursorLoader#adding-filled-sqlite-db-in-android-app)

Для таблиц лучше сразу создавать отдельные классы, где будут помещены все константы (названия полей, sql заросы)
```java
public class SomeTable {
  public static final String TABLE_TODO = "todo";
  public static final String COLUMN_ID = "_id";
  public static final String COLUMN_CATEGORY = "category";
  public static final String COLUMN_SUMMARY = "summary";
  public static final String COLUMN_DESCRIPTION = "description";

  // Database creation SQL statement
  private static final String SOME_TABLE_CREATE = "create table " 
      + TABLE_TODO
      + "(" 
      + COLUMN_ID + " integer primary key autoincrement, " 
      + COLUMN_CATEGORY + " text not null, " 
      + COLUMN_SUMMARY + " text not null," 
      + COLUMN_DESCRIPTION
      + " text not null" 
      + ");";

  public static void onCreate(SQLiteDatabase database) {
    database.execSQL(DATABASE_CREATE);
  }

  public static void onUpgrade(SQLiteDatabase database, int oldVersion,
      int newVersion) {
    Log.w(TodoTable.class.getName(), "Upgrading database from version "
        + oldVersion + " to " + newVersion + ", which will destroy all old data");
    database.execSQL("DROP TABLE IF EXISTS " + TABLE_TODO); 
    onCreate(database);
  }
} 
```

To create and upgrade a database in your Android application you create a subclass of the `SQLiteOpenHelper` class 
```java
public class TodoDatabaseHelper extends SQLiteOpenHelper {
  private static final String DATABASE_NAME = "todotable.db";
  private static final int DATABASE_VERSION = 1;

  public TodoDatabaseHelper(Context context) {
    super(context, DATABASE_NAME, null, DATABASE_VERSION);
  }

  @Override
  public void onCreate(SQLiteDatabase database) {
    SomeTable.onCreate(database);
  }

  // Method is called during an upgrade of the database,
  // e.g. if you increase the database version
  @Override
  public void onUpgrade(SQLiteDatabase database, int oldVersion,
      int newVersion) {
    SomeTable.onUpgrade(database, oldVersion, newVersion);
  }
}
 
```
Перед взаимодействием с БД необходимо получить доступ к ней. The `SQLiteOpenHelper` class provides the `getReadableDatabase()` and `getWriteableDatabase()` methods to get access to an `SQLiteDatabase` object; either in read or write mode.  А после взаимодействия обязательно закрыть доступ. 

```txt
Вызов метода getWritableDatabase() может завершиться неудачно из-за проблем с полномочиями или нехваткой места на диске, поэтому лучше предусмотреть откат к методу getReadableDatabase().
```

Здесь пример инкапсулирования открытия закртия доступа через класс DB (DataSource, whatever). 
```java
public class DataSource {
    private DBHelper dbHelper;
    private SQLiteDatabase sqLiteDatabase;

    public void open(Context context) {
        dbHelper = new DBHelper(context);
        sqLiteDatabase = dbHelper.getWritableDatabase();
    }

    public void close() {
        if (dbHelper != null) dbHelper.close();
    }
}
```
Открытие/закрытие обычно делается в onCreate/onDestroy или (onCreate +) onResume/onPause

Далее через `SQLiteDatabase` можно работать с базой:

### ContentValues
```java
//ассоциативный массив с именами столбцов и значениями, которые им соответствуют.
ContentValues contentValues = new ContentValues();
contentValues.put(COLUMN_POSITION, position);
contentValues.clear(); //cтоит использовать этот метод в циклах с заполнением записей, чтобы не плодить объекты ContentValues
```
### execSQL, insert, delete, update
```java
//allows to execute an SQL statement directly// that is NOT a SELECT or any other SQL statement that returns data.
void execSQL (String sql)   //void execSQL (String sql, Object[] bindArgs)
```
```java
long rowId = sqLiteDatabase.insert(TABLE_NAME, null, contentValues); //returns -1 if an error occurred
```
```java
int delete (String table, String whereClause, String[] whereArgs)
int clearCount = sqLiteDatabase.delete(TABLE_NAME, null, null); //удаляем все записи
int delCount = sqLiteDatabase.delete("mytable", "id = " + id, null); //// удаляем по id
```
```java
int update (String table, ContentValues values, String whereClause, String[] whereArgs)
int updCount = sqLiteDatabase.update("mytable", contentValues, "id = ?", new String[] { id }); // обновляем по id
```
### query
`query()` provides a structured interface for specifying the SQL query. [startandroid пример](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/76-urok-36-sqlite-podrobnee-pro-metod-query-uslovie-sortirovka-gruppirovka.html)
```java
sqLiteDataBase.query(table, columns, selection, selectionArgs, groupBy, having, orderBy)
 //список полей, которые мы хотим получить  (то, что обычно перечисляется после слова SELECT в SQL запросе)
String[] columns = null;  //так же здесь можно указать функцию (SUM, MIN, MAX, COUNT) //напр count(*) as Count - кол-во запесей будет выведено как Count
String selection = null;  //строка условия WHERE
String[] selectionArgs =  null;    //массив аргументов для selection. В selection можно использовать знаки ? , которые будут заменены этими значениями.
String groupBy = null;    //группировка 
String having = null;     //использование условий для агрегатных функций//фильтр для группировки
String orderBy = null;		//сортировка 

//получаем все данные
Cursor cursor = sqLiteDataBase.query("mytable", null, null, null, null, null, null);

selection = "people > ?";      //назначаем параметру selection (то, что после WHERE в SQL) значение по полю people > ?
selectionArgs = new String[] {strPeople};     //назначаем параметру selectionArgs аргумент для параметра selection

columns = new String[] {"region", "sum(people) as people"};   //выводим поля region и сумму по полю people как people 
groupBy = "region";   //группируем по значеиям поля регион. Т/о сумма расчитывается отдельно для каждой группы
having = "sum(people) > " + strRegionPeople; //фильтр для группировки

//есть реализация с дополнительными параметрами:
limit // - строковый параметр, указывается в формате [offset], rows. Т.е. если в query в качестве limit передать 
// строку "5" -  то запрос выдаст только пять первых записей. Если же передать "3,5", то запрос выдаст пять
 //записей, начиная с четвертой (НЕ с третьей).
distinct  // -  это boolean-параметр, удаление дубликатов. Может быть true или false.
```
### rawQuery
```java
//это сырой запрос, как есть, т.е. пишется строка запроса, как это обычно делается в SQL
public Cursor rawQuery (String sql, String[] selectionArgs)
String sqlQuery = "select PL.name as Name, PS.name as Position, salary as Salary "
        + "from people as PL "
        + "inner join position as PS "
        + "on PL.posid = PS.id " 
        + "where salary > ?";
cursor = sqLiteDataBase.rawQuery(sqlQuery, new String[] {"12000"});

//подобный запрос, но с использованием query
String table = "people as PL inner join position as PS on PL.posid = PS.id";
String columns[] = { "PL.name as Name", "PS.name as Position", "salary as Salary" }; 
String selection = "salary < ?";
String[] selectionArgs = {"12000"};
cursor = db.query(table, columns, selection, selectionArgs, null, null, null);
```

`SQLiteQueryBuilder ` is a convenience class that helps to build SQL queries. [see here](http://www.vogella.com/tutorials/AndroidSQLite/article.html)


### Sample of changing db structure onUpgrade
```java
public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
	if(oldVersion == 1 && newVersion == 2) {
```
[пример.](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/79-urok-39-onupgrade-obnovljaem-bd-v-sqlite.html) . Интересные запросы из него
```java
db.execSQL("alter table people add column posid integer;");
db.update("people", contentValues, "position = ?", new String[] {position_name[i]});
db.execSQL("create temporary table people_tmp ("
+ "id integer, name text, position text, posid integer);");
db.execSQL("insert into people_tmp select id, name, position, posid from people;");
db.execSQL("drop table people;");
```

### DataBase Transactions
БД-транзакция используется при работе с данными по принципу «все или ничего». Т.е., например, вам нужно вставить пачку данных. Но вставить надо так, чтобы или все вставилось или ничего не вставилось. 

Транзакция при открытии ставит блокировку на базу.
```java
db.beginTransaction();
try{
…  // do some stuff
   db.setTransactionSuccessful(); //записываем транзакцию
} finally {
   db.endTransaction();  //в любом случае закрываем транзакцию
}
```

### Cursor

```java
getCount() //gets the number of elements of the resulting query 
//o move between individual data rows, you can use
boolean moveToFirst() //This method will return false if the cursor is empty
moveToNext()
isAfterLast() //to check if the end of the query result has been reached
getColumnIndexOrThrow(String) // get the column index for a column name of the table
getLong(columnIndex) //getString(columnIndex), etc 
close() //needs to be closed 
```
Каждый раз, когда вы редактируете очередное значение из базы данных, нужно вызывать метод `refreshQuery()` для всех курсоров, которые имеют отношение к редактируемой таблице.

Вывод таблицы в `StringBuilder`
```java
Cursor cursor = sqLiteDataBase.query("mytable", null, null, null, null, null, null);
if(cursor != null){
	if(cursor.moveToFirst()){
		Log.d(LOG_TAG, title + ". " + cursor.getCount() + " rows");
		StringBuilder sb = new StringBuilder();
		do{
			sb.setLength(0);
			for(String columnName : cursor.getColumnNames()){
				sb.append(columnName + " = " +cursor.getString(cursor.getColumnIndex(columnName)) + "; ");
					}
			Log.d(LOG_TAG, sb.toString());
		} while (cursor.moveToNext());
```
или так, взято с volega
```java
while (cursor.moveToNext()) {
      String displayName = cursor.getString(cursor
          .getColumnIndex(ContactsContract.Data.DISPLAY_NAME));
      contactView.append("Name: ");
      contactView.append(displayName);
      contactView.append("\n");
}
```
### Cursor and SimpleCursorAdapter
```java
 String from[] = { "name", "email" };
 int to[] = { android.R.id.text1, android.R.id.text2 };
 SimpleCursorAdapter adapter = new SimpleCursorAdapter(this, android.R.layout.simple_list_item_2, cursor, from, to);
ListView lvContact = (ListView) findViewById(R.id.lvContact);
lvContact.setAdapter(adapter);
```

### Some Architecter thinking
По идее методы по работе с таблицей (вставка, апдейт, запрос, и пр.) правельнее разместить в классе таблицы. Но так же могут быть методы, которые нельзя будет отнести к одной конкретной таблице (например если надо получить сджоиный какой-то курсор), тогда получается нужен класс типа DataSource, в котором будут прописаны эти методы. 
Этот класс может так же инкапсулировать работу с SQLiteOpenHelper'om (как во многих примерах, через методы open(), close()). Насколько я понимаю, необходимо работать с одним объектом SQLiteDataBase, поэтому в методы таблицы нужно передовать этот объект параметром. Тогда метод open() из DataSource должен возвращать объект SQLiteDataBase видимо. Так же встает вопрос, какими должны быть методы? статическими или динамическими? (у нас с Лехой все методы по работе с БД были статическими, однако во всех примерах, которые я видел, эти методы динамические). Если методы динамические, то можно рассмотреть вариант вызова всех методов по работе с БД через DataSource, тогда open() не должен ничего возвращать, а сам класс DataSource будет хранить в себе ссылку на SQLiteDataBase, а при вызов методов из таблиц будет проходить как то так: `DataSource.getPersonTable.getPersonById(id)`. DataSource тогда должен хранить ссылки на объекты таблиц, и возвращать их (по необходимости создавая, и передавая в них объект SQLiteDataBase). Тогда при закрытии нужно будет обнулять все ссылки, чтобы лишние объекты не держались в памяти.   (К/того, возможно сам Helper должен быть синглтоном, дабы не допостить изменение несколькими потоками, либо возможно просто нужно использовать DB транзакции, если с базой работают несколько потоков). 





### SQLite clear
```В создаваемых таблицах базы данных поле _ID должно иметь тип INTEGER PRIMARY KEY AUTOINCREMENT. Описатель AUTOINCREMENT является необязательным. Часто в других примерах идентификатор создаётся вручную, смотрите как вам удобнее.```

**Исключение дубликатов в полях Базы Данных** то есть поддержка уникальных полей. Например можно сделать чтобы Города в списке не повторялись, а если будет попытка добавления города с таким же именем, то поле перезапишется. В данном примере COLUMN_CITY уникальное поле  (взято [отсюда](http://habrahabr.ru/post/245417/))
```java
private static final String DATABASE_CREATE = "create table "
    + TABLE_CITIES + "(" + COLUMN_ID
    + " integer primary key autoincrement, " + COLUMN_CITY + " text not null, 	UNIQUE(" + COLUMN_CITY + ") ON CONFLICT REPLACE);";
```

* COUNT - производит номера строк или не-NULL значения полей которые выбрал запрос. 
* SUM - производит арифметическую сумму всех выбранных значений данного пол. 
* AVG - производит усреднение всех выбранных значений данного пол. 
* MAX - производит наибольшее из всех выбранных значений данного пол. 
* MIN - производит наименьшее из всех выбранных значений данного пол.

* `sum(people) as people`  это означает, что суммируются все значения пипл, а само поле результата будет названо пипл. Если не назвать никак, наименование может быть непредсказуемым в данном случае.
* `SELECT COUNT (*)`  Чтобы подсчитать общее число строк в таблице, используйте функцию COUNT со звездочкой вместо имени пол, как например в следующем примере, вывод из которого показан на Рисунке 6.4:

```sql
SELECT table3.room_number FROM table1 INNER JOIN table2 USING(user_id) INNER JOIN table3 USING(phone_id) WHERE table1.username = 'qux'
```
//выбрать(`select`) поле `room_number` таблицы `table3 `(`table3.room_number`) из таблицы `table1 `(`FROM table1`) объединенной с таблицей `table2` (`INNER JOIN table2`) используя общее поле `user_id `(`USING (user_id)`) которая объединена с таблицей `table3 `используя общее поле `phone_id `где значение по полю `table1.username = ‘qux’`; 

С помощью оператора `USING `мы указываем поле по которому будут связаны таблицы. Его использование возможно только если поля имеют одинаковое название. В противном случае необходимо использовать `ON`, так как показано ниже:

```sql
SELECT table3.room_number FROM table1 INNER JOIN table2 ON table1.user_id = table2.user_id INNER JOIN table3 ON table2.phone_id = table3.phone_id WHERE table1.username = 'qux';
```

### ContentProvider
* [Создаем свой ContentProvider](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/166-urok-101-sozdaem-svoj-contentprovider.html)
* [See also: uri (Intent theme)](https://github.com/ArtemMikhaylov/my/wiki/Intent,-PendingIntent,-%D0%9F%D1%80%D0%B5%D0%B4%D0%B0%D1%87%D0%B0-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%BE%D0%B2,-%D1%81%D1%81%D1%8B%D0%BB%D0%BE%D0%BA-%D0%BC%D0%B5%D0%B6%D0%B4%D1%83-%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B8%D1%82%D0%B8#uri-intent-theme)
* [See Also: parse URL (Uri)](https://github.com/ArtemMikhaylov/my/wiki/Server-Client,-WebView,-HTML,-XML,-JSON#url-parsing)
* [ContentProvider android developers](http://developer.android.com/reference/android/content/ContentProvider.html)

`Content Provider` – это способ расшарить для общего пользования данные вашего приложения. Обычно это данные из БД. При работе с провайдером используется `Uri` - `content://<authority>/<path>/<id>`. С помощью Uri система понимает, какой именно провайдер нужен, c какими данными необходимо работать и с какой конкретно записью.
```java
"content://ru.startandroid.provider.AdressBook/contacts/7"
"content://" //- это стандартное начало для адреса провайдера.
"ru.startandroid.provider.AdressBook/" //– это authority. Определяет провайдера (если проводить аналогию с базой данных, то это имя базы).
"contacts/" //– это path. Какие данные от провайдера нужны (таблица). Может быть составным ("contacts/phones")
"7" //– это ID (ID записи). может быть не указан, значит будем работать со всеми записями из path
```
A content provider must be declared in the AndroidManifest.xml file
```xml
<provider
            android:authorities="de.vogella.android.todos.contentprovider"
            android:name=".contentprovider.MyTodoContentProvider"
            android:exported="true"/>
```
**Thread Safety** [look here](http://www.vogella.com/tutorials/AndroidSQLite/article.html)

Для обработки различных Uri запросов удобно использовать [UriMatcher](http://developer.android.com/reference/android/content/UriMatcher.html)

```java
private static final UriMatcher uriMatcher;
  static {
    uriMatcher = new UriMatcher(UriMatcher.NO_MATCH);
    uriMatcher.addURI(AUTHORITY, CONTACT_PATH, URI_CONTACTS);
    uriMatcher.addURI(AUTHORITY, CONTACT_PATH + "/#", URI_CONTACTS_ID);
  }
```
`UriMatcher `– это что-то типа парсера. В методе `addURI `мы даем ему комбинацию: `authority`, `path `и константа. Причем, мы можем использовать спецсимволы: * - строка любых символов любой длины, # - строка цифр любой длины. На вход провайдеру будут поступать Uri, и мы будем сдавать их в UriMatcher на проверку `uriMatcher.match(uri)`. Если Uri будет подходить под комбинацию authority и path, ранее добавленных в addURI, то UriMatcher вернет константу из того же набора: authority, path, константа.

В принципе `Provider `еще одна прослойка над DB, методы обертки. `Activity `из данного или сторонних приложений работают через `ContentProvider`, а он уже в свою очередь через `DataSource`. 

Your content provider must implement several methods. In case you do not support certain methods its good practice to `throw `an `UnsupportedOperationException()`. Methods: 
```java
//здесь обычно получается экземпляр DBHelper'a (или DataSource)
public boolean onCreate()  //Returns true if the provider was successfully loaded, false otherwise
//projection - столбцы, selection - условие, selectionArgs – аргументы для условия, sortOrder – сортировка
public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder)  
public String getType(Uri uri) //returns the MIME type of data in the content provider
public Uri insert(Uri uri, ContentValues values)   //Returns The URI for the newly inserted item     
public int delete(Uri uri, String selection, String[] selectionArgs) //Returns The number of rows affected.
public int update(Uri uri, ContentValues values, String selection, String[] selectionArgs)  //Returns the number of rows affected
```
В методах `insert`, `delete`, `update`, `query ` в примерах получается getWritableDataBase(), и производятся соответствующие действия (однако не вижу, чтоб где-либо закрывалось соединение с БД). Единственная отличительная особенность от обычной работы с БД:
```java
// просим ContentResolver уведомлять этот курсор об изменениях данных в CONTACT_CONTENT_URI
cursor.setNotificationUri(getContext().getContentResolver(), uri); //перед возвратом курсора в методе query
//в конце методов insert, update, delete уведомляем ContentResolver, что данные по адресу uri изменились
getContext().getContentResolver().notifyChange(uri, null);  // Система посмотрит, не зарегистрировано ли 
//слушателей на этот Uri. Увидит, что мы регистрировали курсор, и даст ему знать, что данные обновились.
```
Полную реализацию можно посмотреть [здесь ](http://www.vogella.com/tutorials/AndroidSQLite/article.html) или [здесь](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/166-urok-101-sozdaem-svoj-contentprovider.html)

 В `Activity` //из примера с ListView и SimpleCursorAdapter (без лоадера)
```java
final Uri CONTACT_URI = Uri.parse("content://ru.startandroid.providers.AdressBook/contacts");
...
Cursor cursor = getContentResolver().query(CONTACT_URI, null, null, null, null);
startManagingCursor(cursor); // курсор мы передаем в Activity на управление
...
Uri newUri = getContentResolver().insert(CONTACT_URI, cv);
...
Uri uri = ContentUris.withAppendedId(CONTACT_URI, 2);
int cnt = getContentResolver().update(uri, cv, null, null);
...
int cnt = getContentResolver().delete(uri, null, null);
```
### Requst for contacts through ContentProvider
[взято отсюда (Vogela)](http://www.vogella.com/tutorials/AndroidSQLite/article.html)
```java
private Cursor getContacts() {
    // Run query
    Uri uri = ContactsContract.Contacts.CONTENT_URI;
    String[] projection = new String[] { ContactsContract.Contacts._ID,
        ContactsContract.Contacts.DISPLAY_NAME };
    String selection = ContactsContract.Contacts.IN_VISIBLE_GROUP + " = '"
        + ("1") + "'";
    String[] selectionArgs = null;
    String sortOrder = ContactsContract.Contacts.DISPLAY_NAME
        + " COLLATE LOCALIZED ASC";

    
    return managedQuery(uri, projection, selection, selectionArgs,
        sortOrder);
}
```
Проверка запроса полей
```java
private void checkColumns(String[] projection) {
    String[] available = { TodoTable.COLUMN_CATEGORY,
        TodoTable.COLUMN_SUMMARY, TodoTable.COLUMN_DESCRIPTION,
        TodoTable.COLUMN_ID };
    if (projection != null) {
      HashSet<String> requestedColumns = new HashSet<String>(Arrays.asList(projection));
      HashSet<String> availableColumns = new HashSet<String>(Arrays.asList(available));
      // check if all columns which are requested are available
      if (!availableColumns.containsAll(requestedColumns)) {
        throw new IllegalArgumentException("Unknown columns in projection");
      }
    }
  }
```

### CursorLoader
* [See also: Loaders](https://github.com/ArtemMikhaylov/my/wiki/Loaders)

CursorLoader extends AsyncTaskLoader<Cursor>

`CursorLoader `по умолчанию заточен на работу с `ContentProvider`:
```java
CursorLoader(Context context, Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder)
//uri — The URI for the content to retrieve
//projection — A list of which columns to return. Passing null will return all columns
//selection — A filter declaring which rows to return, formatted as an SQL WHERE clause 
//selectionArgs — You may include ?s in the selection, which will be replaced by the values from selectionArgs
//sortOrder — How to order the rows, formatted as an SQL ORDER BY clause (excluding the ORDER BY itself)
```
CursorLoader содержит так сетеры/геттеры для каждого отдельного параметра (`setProjection(String[] projection)`, и т.д.)

Так же CursorLoader хэнделит следующие моменты:
* закрывает старый курсор при успешном получении нового
* закрывает курсор при уничтожении лоадера (т.е. и при выходе из приложения)
* при переходе в состояние «стартован» проверяет метку, которую ставит Observer и запускает работу, если данные изменились
* при переходе в состояние «стартован» стартует работу, если еще не было получено никаких результатов (например при первом запуске).


```java
public class MyActivity extends ListActivity implements LoaderManager.LoaderCallbacks<Cursor> {
...
 getLoaderManager().initLoader(0, null, this); //работаем как с обычным лоадером (restartLoader, forceLoad, etc)
 adapter = new SimpleCursorAdapter(this, R.layout.todo_row, null, from, to, 0);
 setListAdapter(adapter);
...


@Override
  public Loader<Cursor> onCreateLoader(int id, Bundle args) {
    CursorLoader cursorLoader = new CursorLoader(this, CONTENT_URI, projection, null, null, null);
    return cursorLoader;
  }

  @Override
  public void onLoadFinished(Loader<Cursor> loader, Cursor data) {
    adapter.swapCursor(data);
  }

  @Override
  public void onLoaderReset(Loader<Cursor> loader) {    
    adapter.swapCursor(null);  // data is not available anymore, delete reference
  }
```


**Custom CursorLoader**

Если мы работаем с БД не через провайдер. То нужно создать наследник CursorLoader'a, и в методе `loadInBackground()` реализовать логику получения курсора.  Посмотреть реализацию можно [здесь](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/278-urok-136-cursorloader.html)

### Adding filled sqlite db in android app
* [Как добавить в приложение готовую базу SQLite ](http://vlad8.com/tech/android-add-existing-own-database/)
* [Использование базы данных с приложением Android*](https://software.intel.com/ru-ru/android/articles/using-a-database-with-your-android-app)
* [Как подключить уже готовую и заполненную базу данных SQLite в Android?](http://hashcode.ru/questions/300596/%D0%BA%D0%B0%D0%BA-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B8%D1%82%D1%8C-%D1%83%D0%B6%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%83%D1%8E-%D0%B8-%D0%B7%D0%B0%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%BD%D1%83%D1%8E-%D0%B1%D0%B0%D0%B7%D1%83-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-sqlite-%D0%B2-android)


### Other links
* [Кастомные функции SQLite Android или своя LOWER_FNC()](http://habrahabr.ru/post/252823/)