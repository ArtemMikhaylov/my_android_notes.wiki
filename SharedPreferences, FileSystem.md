* [Способы хранения данных в Android (SharedPref, SQLite, File System: простые примеры)](http://habrahabr.ru/post/245417/)


### File System Basic

Файловая система. Можно использовать для кэширования данных из сети. URL преобразуется в имя файла
```java
String filename = URLEncoder.encode(url, «UTF-8»);
```
Проверка доступа к внешнему или внутреннему хранилищу данных и создание папки:
```java
public FileCache(Context context){
    if (android.os.Environment.getExternalStorageState().equals(android.os.Environment.MEDIA_MOUNTED))
        cacheDir=new File(android.os.Environment.getExternalStorageDirectory(),"weatherforecast");
    else
        cacheDir=context.getCacheDir();
     if(!cacheDir.exists())
        cacheDir.mkdirs();
}
```
Сохранение данных на диске по имени файла:
```java
public void putFileData(String filename, String data){
    try{
    		// Create file 
    		File f = new File(cacheDir, filename);
    		FileWriter fstream = new FileWriter(f);
    		BufferedWriter out = new BufferedWriter(fstream);
    		out.write(data);
    		//Close the output stream
    		 out.close();
    }catch (Exception e){//Catch exception if any
  		System.err.println("Error: " + e.getMessage());
    }
}
```
Чтение данных с диска по имени файла. Обратите внимание что для «склеивания» строк используется StringBuilder:
```java
public String getFileData(String filename){
    String line = new String();
    StringBuilder text = new StringBuilder();
    try{
        // Create file 
        File f = new File(cacheDir, filename);
        FileReader fstream = new FileReader(f);
        BufferedReader in = new BufferedReader(fstream);
        while ((line = in.readLine()) != null) {
            text.append(line);
            text.append('\n');
            }
  		in.close();
  	}catch (Exception e){//Catch exception if any
  		System.err.println("Error: " + e.getMessage());
  	}
    return text.toString();
}
```
### File System other samples
```java
String fileName = Environment.getExternalStorageDirectory() + "/record.3gpp";
```
```java
File outFile = new File(fileName);  
if (outFile.exists()) {
    outFile.delete();
}
```