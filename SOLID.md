# O - The Open/Closed Principle

Failure 
```java
private void deleteLearnObject() {
    if (learnObjectType.equals("word_picture")) {
        WordPicture pictureWord = WordPicture.findById(learnObjectId);
        pictureWord.deleteCascade();
    } else if (learnObjectType.equals("pattern")) {
        //similar code    
    }
}
```

Success
```java
public interface LearnObject {
    void deleteCascade();
}

private void deleteLearnObject(Realm realm) {
    LearnObject learnObject = getLearnObject(realm);
    learnObject.deleteCascade();
}

public LearnObject getLearnObject(Realm realm) {
    if (learnObjectType.equals("word_picture")) {
        return WordPicture.findById(learnObjectId);
    } else if (learnObjectType.equals("pattern")) {
        //similar code    
    }
}
```
We use abstraction to encapsulate the behavior of learn_objects in themselves. Therefore it will be easy to add new types of learn_objects to the application. You will have to realize the behavior of a new type in one place. And the code in other places is gonna be smooth.    

Notice also, that if deletion methods were static, then it couldn't be possible to realize 'O' principle 