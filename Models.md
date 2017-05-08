Models are Enhanced Beans which depends on @UseModel. The need of having a @Mode, it's to be able to pass parameters to the injection process. 

Basic usage:

```java

@UseModel
public class MyModel {

}
```

### **Models injections** ###

Once you annotate your models you can inject them in any AndroidAnnotations Enhanced Component.

Basic model injection:

```java
@Model
MyModel myModel;
```

**Parameters**:

> A parameter to the injection process, this parameters supports [Formatted Syntax](Formatted-Syntax)
```java
String query() default "";
```
***

> A parameter to the injection process, this parameters supports [Formatted Syntax](Formatted-Syntax)
```java
String orderBy() default "";
```
***

> The load of the field will be done asynchronously, in a different thread.
```java
boolean async() default false;
```
***

> The storage of the field will be done asynchronously, in a different thread.
```java
boolean asyncPut() default true;
```
***

> The field will be loaded lazily, this method generates a getter for the field, in order to be accessed, it can be done with a reference to the enhanced view, using "get" + the name of the field starting with capital letter, or you can simply load the model with the action [$LoadModel](Built-In-Actions#model-operations)
```java
boolean lazy() default false;
```
***

### **Methods after Loading and Putting a Model** ###

Inside a model, methods annotated with "@AfterLoad" and "@AfterPut" can be used to execute local code in the method after the Injection or Storing process. 

```java
@AfterLoad
void executeAfterLoad() {

}

@AfterPut
void executeAfterPut() {

}
```

From within these methods you can access to the variables that where used to Inject or Store the object, or to the Injected model, for instance:

```java
@AfterLoad
void initializeModel(Model_ model, String query) {
    //Make any operations over model depending of the provided query
}
```

### **Useful methods to manage Models** ###

 + **exists()**

After injecting a model, it is a common situation to ask if it "existed", this means it was injected from SQLite, Network, Preferences; and not that it was simply instantiated because it didn't exist before.


**Example:**

* [Models Example](Models-Example)

**See Also:**

* [Locally Stored Models](Locally-Stored-Models)
* [Server Models](Server-Models)
* [Events and Actions in Model Injection](Events-and-Actions-in-Model-Injection)
* Extensions