Events are generated using the @Event annotation

```java
@Event SomethingHappened event;
```

This will create the SomethingHappened event class inside the enclosing class package. 

For adding fields to the generated event, a string should be supply to the annotation, indicating the field name and field class, ex: fieldName: String
```java
@Event("fieldName: String") SomethingHappened event;
``` 

Manually events can be also created:

```java
@UseEvents
@EBean
public class SomethingHappened {
    String fieldName;
}
```

For each of the fields of an event class, a setter will be generated. This setter will return the instance of the event itself.

### Dispatching events ###

Events can be dispatched using the post method in the generated class:
```java
SomethingHappened_.post();
```

To initialize the events fields, you should use the extended syntax to dispatch the event:
```java
SomethingHappened_.create("fieldName value").postEvent();
//OR
SomethingHappened_.create().setFieldName("fieldName value").postEvent();
```

### Catching events ###

To catch an event in any Enhanced Component, the component should be annotated with @UseEventBus. The event can be catched in an method named "on" + "event class name". Optionally you can pass as parameters to this method, the fields of the event, or the event class itself

```java
@UseEventBus
@EActivity(R.layout.activity_answers)
public class MyActivity extends Activity {

    void onSomethingHappened(String fieldName) {
        
    }

}
```


**Example:**

* [Events and Models Example](Events and Models Example) (Read first [Events and Actions in Model Injection](Events and Actions in Model Injection))

**See also:**

* [Events and Actions in Model Injection](Events and Actions in Model Injection)
