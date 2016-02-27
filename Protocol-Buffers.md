* https://ru.wikipedia.org/wiki/Protocol_Buffers
* https://developers.google.com/protocol-buffers/docs/javatutorial

Если кратко, то протокол вместо xml/json. Описываются proto объекты в определенном формате в .proto файле, затем утилитой protoc на основе этого файла генерится .java файл (или для других языков), с объектами. Эти объекты уже имеют гетеры/сетеры + методы по сериализации/десериализации в бинарный формат. Соответственно данные передаются в бинарном виде. Для того чтобы все это скомпилилось на android, нужно подключить jar (http://mvnrepository.com/artifact/com.google.protobuf/protobuf-java) той же версии что и утилита protoc.

Example of using protoc to generate java classes
```groovy
C:\>protoc -I=C:\NotGitProjects\TestTaskDivideNumber\app\src --java_out=C:\NotGitProjects\TestTaskDivideNumber\app\src\main\java C:\NotGitProjects\TestTaskDivideNumber\app\src\main\
proto\message.proto
```
`-I` указывал общую directory, где будет и сгенерированный `.java`  файл, и где лежит `.proto` файл.   `--java_out`  - это куда будет помещен сгенерированный `.java` файл  Далее дирректороия `.proto` файла

Так же можно отметить, что с protocol buffers хорошо дружит `GreenDao`
 