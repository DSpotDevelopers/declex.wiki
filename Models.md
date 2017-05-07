Models are Enhanced Beans which depends on @UseModel. 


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

Inside a model, two methods named "afterLoad" and "afterPut" can be used to execute local code in the method after the Injection or Storing process. 

```java
void afterLoad(String query, String orderBy) {

}

void afterPut(String query, String orderBy) {

}
```

The string parameters "query" and "orderBy" are totally optional, so you can omit one or both of them, the only important thing is that the first parameter is the "query" passed to the @Model annotation when injecting the class, and the second is the "orderBy" parameter. 

if you want to use another name for your methods, you can do so, using @AfterPut and @AfterLoad annotations:

```java
@AfterLoad
void myMethodWhenLoaded(String query, String orderBy) {

}

@AfterPut
void myMethodWhenPut(String query, String orderBy) {

}
```

**Example:**

* [Models Example](Models-Example)

**See Also:**

* [Locally Stored Models](Locally-Stored-Models)
* [Server Models](Server-Models)
* [Events and Actions in Model Injection](Events-and-Actions-in-Model-Injection)
* Extensions