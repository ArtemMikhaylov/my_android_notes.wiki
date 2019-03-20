# O - The Open/Closed Principle

[O is for Open/Closed Principle](https://academy.realm.io/posts/donn-felker-solid-part-2/)

## Example of usage

### Conditions
```java
public class Exercise extends RealmObject {
    @PrimaryKey
    private long id;

    private String learnObjectType;
    private long learnObjectId;

//    ...
}
```

### Failure 
```java
public class Exercise extends RealmObject {
//    ...

    private void deleteLearnObject(Relm realm) {
        if (learnObjectType.equals("word_picture")) {
            WordPicture pictureWord = WordPicture.findById(realm, learnObjectId);
            if (pictureWord != null && pictureWord .hasOneOrZeroOwners(realm)) {
                pictureWord.deleteCascade();
            }
        } else if (learnObjectType.equals("some_other_type")) {
            //similar code for every type. There's could be 5, or 10, or 15 types. 
            //LearnObject might have many behaviors, 
            //and each type of LearnObjet may behave differently from others 
            // all over the application                   
       }
    }
}
```

### Success
```java
public interface LearnObject {
    void deleteCascade();
    boolean hasOneOrZeroOwners(Realm realm);
}
```
```java

public class Exercise extends RealmObject {
//    ...

    private void deleteLearnObject(Relm realm) {
        LearnObject learnObject = getLearnObject(realm);
        if (learnObject != null && learnObject.hasOneOrZeroOwners(realm)) {
            learnObject.deleteCascade();
        }
    }

    public LearnObject getLearnObject(Realm realm) {
        if (learnObjectType.equals("word_picture")) {
            return WordPicture.findById(learnObjectId);
        } else if (learnObjectType.equals("pattern")) {
           //similar code    
    }
}
```

### Conclusion

We use abstraction to encapsulate the behavior of learn_objects in themselves. Therefore it will be easy to add new types of learn_objects to the application. You will have to realize the behavior of a new type in one place, in new type class itself. And the code in other places is gonna be smooth.    

Notice also, that if behavior methods, deletion, in this case, were static, then it couldn't be possible to realize 'O' principle. So, identify if the method realizes the behavior of the object, and if it does - prefer dynamic method over a static one in a first place. 