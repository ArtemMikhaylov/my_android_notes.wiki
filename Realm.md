* https://realm.io/
* https://realm.io/docs/java/latest/
* https://github.com/realm/realm-java

Page Navigation
* [Realm has no cascade deletion](#realm-has-no-cascade-deletion)
* [Migrations](#Migrations)

### Realm has no cascade deletion 
At least true for realm version 4 or below, I don't remember.
```java
public class TestParent extends RealmObject {
    @PrimaryKey
    public long id;
    public TestChild testChild;
}

public class TestChild extends RealmObject {
    @PrimaryKey
    public long id;
    @LinkingObjects("testChild")
    private final RealmResults<TestParent> owners = null;

    public RealmResults<TestParent> getOwners() {
        return owners;
    }
}
```
Test shows that child is still in DB while parent was deleted. 
LinkingObjects works correctly. You may use it to decide to perform manually cascade deletion or not depending on count of owners wich maybe still have a link to the child. 
```java
        Realm realm = null;
        try {
            realm = Realm.getDefaultInstance();
            realm.beginTransaction();

            realm.delete(TestParent.class);
            realm.delete(TestChild.class);

            TestChild testChild = new TestChild();
            testChild.id = 1;

            TestChild testChildHandled = realm.copyToRealmOrUpdate(testChild);

            TestParent testParent = new TestParent();
            testParent.id = 1;
            testParent.testChild = testChildHandled;

            realm.copyToRealmOrUpdate(testParent);

            realm.commitTransaction();
        } catch (Exception ex) {
            Crashlytics.logException(ex);
            Log.e(TAG, "storeTariffRasps ex: " + ex.toString());
            ex.printStackTrace();
            if (realm != null) realm.cancelTransaction();
        } finally {
            if (realm != null) realm.close();
        }


        try {
            realm = Realm.getDefaultInstance();

            TestChild testChild = realm.where(TestChild.class).findFirst();

            //owners size = 1
            Log.d("myLogs", "owners size = " + testChild.getOwners().size());

            realm.beginTransaction();
            TestParent testParent = realm.where(TestParent.class).findFirst();
            testParent.deleteFromRealm();
            realm.commitTransaction();

            TestChild testChild1 = realm.where(TestChild.class).findFirst();
            if (testChild1 != null && testChild1.isValid()) {
                //this log happens  !!!!
                Log.d("myLogs", "testChild != null && valid");
            } else {
                Log.d("myLogs", "testChild is null or not valid");
            }

//            owners size = 0
            Log.d("myLogs", "owners size = " + testChild1.getOwners().size());


        } catch (Exception ex) {
            Crashlytics.logException(ex);
            Log.e(TAG, "storeTariffRasps ex: " + ex.toString());
            ex.printStackTrace();
            if (realm != null) realm.cancelTransaction();
        } finally {
            if (realm != null) realm.close();
        }
```
The same as previous, just shows child with link to two parents. 
Also checking performed inside transaction. Everything works correctly as expected.
```java
    public static void test() {
        Realm realm = null;
        try {
            realm = Realm.getDefaultInstance();
            realm.beginTransaction();

            realm.delete(TestParent.class);
            realm.delete(TestChild.class);

            TestChild testChild = new TestChild();
            testChild.id = 1;

            TestChild testChildHandled = realm.copyToRealmOrUpdate(testChild);

            TestParent testParent = new TestParent();
            testParent.id = 1;
            testParent.testChild = testChildHandled;

            TestParent testParent1 = new TestParent();
            testParent1.id = 2;
            testParent1.testChild = testChildHandled;

            realm.copyToRealmOrUpdate(testParent);
            realm.copyToRealmOrUpdate(testParent1);

            realm.commitTransaction();
        } catch (Exception ex) {
            Crashlytics.logException(ex);
            Log.e(TAG, "storeTariffRasps ex: " + ex.toString());
            ex.printStackTrace();
            if (realm != null) realm.cancelTransaction();
        } finally {
            if (realm != null) realm.close();
        }


        try {
            realm = Realm.getDefaultInstance();

            realm.beginTransaction();

            TestChild testChild = realm.where(TestChild.class).findFirst();

            //owners size = 2
            Log.d("myLogs", "owners size = " + testChild.getOwners().size());


            TestParent testParent = realm.where(TestParent.class).findFirst();
            testParent.deleteFromRealm();


            TestChild testChild1 = realm.where(TestChild.class).findFirst();
            if (testChild1 != null && testChild1.isValid()) {
                //this log happens  !!!!
                Log.d("myLogs", "testChild != null && valid");
            } else {
                Log.d("myLogs", "testChild is null or not valid");
            }

//            owners size = 1
            Log.d("myLogs", "owners size = " + testChild1.getOwners().size());
            
            realm.commitTransaction();

        } catch (Exception ex) {
            Crashlytics.logException(ex);
            Log.e(TAG, "storeTariffRasps ex: " + ex.toString());
            ex.printStackTrace();
            if (realm != null) realm.cancelTransaction();
        } finally {
            if (realm != null) realm.close();
        }
    }
```

### Migrations
According to [this](https://realm.io/docs/java/latest/#local-migrations) at least adding a new `Field` or `ListField` to a local RealmObject not a big deal. 