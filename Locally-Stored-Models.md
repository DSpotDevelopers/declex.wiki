These models are annotated with @LocalDBModel, they will be automatically loaded and stored to an SQLite databes using ActiveAndroid library.

They should extend from the class com.activeandroid.Model:

```java
@LocalDBModels
@UseModel
@EBean
public class MyModel extends Model {

}
```

Parameters:
> Assign a name to the table to be used to store in SQLite... with the empty default value, the name is generated as the plural of the word used in lowercase.
```java
String table() default "";
``` 
***  

## Parameters to the injection using @Model:

> This value is used as the Where clause for the query in ActiveAndroid. A custom query can be done also starting the text with a "select" statement.
```java
String query() default "";
```
***

> This value is used as the orderBy clause for the query in ActiveAndroid
```java
String orderBy() default "";
```
***

> Specify a default query for all the injected models, when not query is provided
```java
String defaultQuery() default "";
```
***

As an ActiveAndroid Model, you should register the Enhanced class in the Android Manifest file.

```xml
<meta-data
        android:name="AA_MODELS"
        android:value="com.example.model.MyModel_"/>
```

## Configuring the Application to use ActiveAndroid:

To configure your application to use ActiveAndroid ORM and @LocalDBModel, it is enough to add to the Application class the annotation @UseLocalDB

```java
@UseLocalDB
@EApplication
public class MyApplication extends Application {
}
```

**Example**

* [Locally Stored Models Example](Locally Stored Models Example)

**See also**

* <a href="http://www.activeandroid.com/" target="_blank">ActiveAndroid ORM</a>