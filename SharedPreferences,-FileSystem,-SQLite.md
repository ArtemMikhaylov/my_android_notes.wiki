* [Способы хранения данных в Android (SharedPref, SQLite, File System: простые примеры)](http://habrahabr.ru/post/245417/)


```java
String fileName = Environment.getExternalStorageDirectory() + "/record.3gpp";
```
```java
File outFile = new File(fileName);  
if (outFile.exists()) {
    outFile.delete();
}
```