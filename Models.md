Models are Enhanced Beans, so they should be annotated with @EBean plus the declaration to make it a model @UseModel. 


Basic usage:

```java

@UseModel
@EBean
public class MyModel {

}
```

### **Models injections** ###

Once that you annotate your models you can use them in any AndroidAnnotations Enhanced Component.

Basic model injection:

```java
@Model
MyModel myModel;
```

**Parameters**:

> A parameter to the injection process, this parameters supports [Formatted Syntax](Formatted Syntax)
```java
String query() default "";
```
***

> A parameter to the injection process, this parameters supports [Formatted Syntax](Formatted Syntax)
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

> The field will be loaded lazily, this method generate a getter for the field, in order to be accessed, it can be done with a reference to the enhanced view, using "get" + the name of the field starting with capital letter.
```java
boolean lazy() default false;
```
***

> <a name="useModel"></a>The load will be done using only the specified Model Annotation. Valid values are @UseModel, @LocalDBModel, @ServerModel
```java
Class<?> useModel() default Model.class;
```
When injecting the model, if "useModel" is not set, then the Model will be inferred in the following order:
>
1. @LocalDBModel
2. @ServerModel
3. @UseModel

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

>Important! When you are injecting a List of models, the methods afterLoad and afterPut will be called only on the first element of the list.

**Example:**

* [Models Example](Models Example)

**See Also:**

* [Locally Stored Models](Locally Stored Models)
* [Server Models](Server Models)
* Events and Actions in Model Injection
* Extensions