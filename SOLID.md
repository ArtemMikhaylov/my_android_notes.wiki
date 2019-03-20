# O - The Open/Closed Principle

Failure 
```java
private void deleteLearnObject() {
    if (learnObjectType.equals("word_picture")) {
        WordPicture pictureWord = WordPicture.findById(learnObjectId);
        pictureWord.deleteCascade();
    } else if (learnObjectType.equals("pattern")) {
        //simular code    
    }
}
```

Success
```java
private void deleteLearnObject(Realm realmInTransaction) {
    LearnObject learnObject = getLearnObject(realmInTransaction);
    learnObject.deleteCascade();
}
```