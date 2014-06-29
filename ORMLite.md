* [http://ormlite.com/](http://ormlite.com/)
* [ORM в Android c помощью ORMLite](http://habrahabr.ru/post/143431/)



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