Events are generated @Event annotation

```java
@Event SomethingHappened event;
```

This will create the OnSomethingHappened event inside the enclosing class package. 

>For adding fields to the generated event, a string should be supply to the annotation, indicated the field name an field class, ex: fieldName: String
```java
@Event("fieldName: String") SomethingHappened event;
``` 

Manually events can be also created:

```java
@UseEvents
@EBean
public class SomethingHappened {

}
```