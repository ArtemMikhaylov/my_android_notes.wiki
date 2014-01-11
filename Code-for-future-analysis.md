Изучаем Java, p.561

```java
void getSongs() {
    try {
        File file = new File("SongList.txt");
        BufferedReader reader = new BufferedReader(new FileReader(file));
        String line = null;
        while((line = reader.readLine()) != null) {
            addSong(line);
        }
    } catch(Exception ex) {
        ex.printStackTrace();
    }
}

void addSong(String lineToParse) {
        String[] tokens = lineToParse.split("/");   // Nirvana/Rape Me
        songList.add(tokens[0]);
    }
```