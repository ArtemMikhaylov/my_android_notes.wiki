**Page navigation**
* [ORMLite](https://github.com/ArtemMikhaylov/my_android_notes/wiki/ORM,-ORMLite#ormlite)
* [Realm](https://github.com/ArtemMikhaylov/my_android_notes/wiki/ORM,-ORMLite#realm)
* [ActiveAndroid](https://github.com/ArtemMikhaylov/my_android_notes/wiki/ORM,-ORMLite#activeandroid)

**References**
* [Околонаучный подход выбора ORM для Android](http://habrahabr.ru/company/sebbia/blog/245299/)
* [5 лучших ORM для Android](http://habrahabr.ru/company/yotadevices/blog/242559/)
* [Android ORM Performance in 2015 (GreenDao vs ORMLite vs ActiveAndroid)](http://greenrobot.org/android/android-orm-performance-in-2015/)

### ORMLite
* [http://ormlite.com/](http://ormlite.com/)
* [ORM в Android c помощью ORMLite](http://habrahabr.ru/post/143431/)
* [Change tables](http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_4.html#Upgrading-Schema)

Download and add two jar library (core and android)   http://ormlite.com/releases/

**NOTE** если хоть что-то было изменено в БД, то обязательно нужно снести приложение с базой!!!
(если это изменение не прохэндлено конечно)

```java
    //автогенерируемый id DB,  
    @DatabaseField(generatedId = true)
    public Integer id;
    //!!! присваивается только после добавления в БД (Model.newModel(model);)
    Tag tag = new Tag(); //id-шник не назначен 
    Tag.newTag(tag);  //id-шник назначен
    id = tag.getId();  //можно получить его (без необходимости обращаться в БД)
```
**ATTENTION NOTE!!!**  модель обязательно должна иметь поле id, в противном случае при `Model.updateModel(model)` выскакивает `Exception`

* [StackOverFlow Query for id needs integer parameter](http://stackoverflow.com/questions/15543065/query-for-id-needs-integer-parameter)

The first generic parameter specifies the type of the entity and the second generic parameter specifies the type of the ID field in that entity
```java
Dao<Account, String> accountDao = getDao(Account.class);
```

http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_3.html#Building-Queries

delete records by field value
```java
    public static void deleteStepsForInstruction(String id) {
        try {
            Dao<Step, String> stepsDao = DBManager.getInstance().getHelper().getStepDao();
            DeleteBuilder deleteBuilder = stepsDao.deleteBuilder();
            deleteBuilder.where().eq("instructionId", id);
            stepsDao.delete(deleteBuilder.prepare());
        } catch (SQLException e) {
            Log.e(LOG_TAG, "deleteStepsForInstruction ex: " + e.toString());
            e.printStackTrace();
        }
    }
```
query between two values
```java
public static ArrayList<WorkRequest> getWorkRequests(CalendarDay day, long low, long high) {
        ArrayList<WorkRequest> result = new ArrayList<>();
        try {
            Dao<WorkRequest, String> dao = DBManager.getInstance().getHelper().getWorkRequestDao();
            List<WorkRequest> meetings = dao.queryBuilder().where().between("dateBegin", low, high).query();
            result.addAll(meetings);
        } catch (SQLException e) {
            Log.e(LOG_TAG, "getWorkRequests ex: " + e.toString());
            e.printStackTrace();
        }
        return result;
    }
```

### query by foreign field  (by id of foreign object)
```java
public class ScheduledWork
    @DatabaseField(foreign = true, foreignAutoRefresh = true, canBeNull = true)
    public Equipment equipment;
```
```java
Map fieldValues = new HashMap();
fieldValues.put("equipment_id", id);
```

`foreingAutoRefresh` is important thing, cause it seems like otherwise it will be model with default field values (except id), and you will need to get correct model from db manually.

### query where field_1 == value_1  or field_2 == value_2
```java
QueryBuilder<ScheduledWork, String> builder = dao.queryBuilder();
builder.where().eq("equipment_id", qrCode).or().eq("placement_id", qrCode);
builder.query();
```
### complex where query
```java
public static ArrayList<Work> getWorksByQr(String qrCode) {
        ArrayList<Work> result = new ArrayList<>();
        try {
            Pair<Long, Long> pair = DateHelper.getStartAndEndOfCurrentUnixDay();
            Dao<ScheduledWork, String> dao = DBManager.getInstance().getHelper().getScheduledWorkDao();
            QueryBuilder<ScheduledWork, String> builder = dao.queryBuilder();
            Where<ScheduledWork, String> where = builder.where();
            where.and(
                    where.between("planeDate", pair.first, pair.second),
                    where.or(
                            where.eq("equipment_id", qrCode),
                            where.eq("placement_id", qrCode)
                    ));
            List<ScheduledWork> list = builder.query();
            result.addAll(list);
        } catch (SQLException e) {
            Log.e(LOG_TAG, "getScheduledWorks ex: " + e.toString());
            e.printStackTrace();
        }
        return result;
    }
```

### Realm
* https://realm.io/
* https://realm.io/docs/java/latest/
* https://github.com/realm/realm-java

`Realm.createObject()` return a new object with all fields set to the default value. In this case, there might be a conflict with an existing object whose primary key field is the default value. To avoid this, it is suggested to create an unmanaged object, set values of the fields, and then copy it to Realm by `copyToRealm()`

```java
final MyObject obj = new MyObject();
obj.setId(42);
obj.setName("Fish");
realm.executeTransaction(new Realm.Transaction() {
    @Override
    public void execute(Realm realm) {
        // This will create a new object in Realm or throw an exception if the
        // object already exists (same primary key)
        // realm.copyToRealm(obj);

        // This will update an existing object with the same primary key
        // or create a new object if an object with no primary key = 42
        realm.copyToRealmOrUpdate(obj);
    }
});
```
 All write operations (adding, modifying, and removing objects) must be wrapped in write transactions.
```java
// Obtain a Realm instance
Realm realm = Realm.getDefaultInstance();

realm.beginTransaction();

//... add or update objects here ...

realm.commitTransaction();
```

### ActiveAndroid
**Note** Никогда не сериализуй и не передавай сериализованными модели и даже поля моделей ActiveAndroid, поведение не предсказуемо. Наткнулся на совершенно не объяснимую вещь. Переданное через Intent string поле с новым значением через какое-то время автоматически принимает значение из базы (дебажил, переменная приватная, никокго доступа из кода приложения нет, в один момент значение просто меняется на значение из базы). Да и вообще считаю что ее лучше не использовать, работает медленнее ORMLite, имеет больше ограничений (необходимость наследоваться, проблемы с передачей сериализованных объектов/полей, нельзя использовать UUID в качестве id).  