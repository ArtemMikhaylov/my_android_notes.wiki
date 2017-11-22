### Realm has no cascade deletion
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

            realm.beginTransaction();
            TestParent testParent = realm.where(TestParent.class).findFirst();
            testParent.deleteFromRealm();
            realm.commitTransaction();

            TestChild testChild = realm.where(TestChild.class).findFirst();
            if (testChild != null && testChild.isValid()) {
                //this log happens  !!!!
                Log.d("myLogs", "testChild != null && valid");
            } else {
                Log.d("myLogs", "testChild is null or not valid");
            }


        } catch (Exception ex) {
            Crashlytics.logException(ex);
            Log.e(TAG, "storeTariffRasps ex: " + ex.toString());
            ex.printStackTrace();
            if (realm != null) realm.cancelTransaction();
        } finally {
            if (realm != null) realm.close();
        }
```