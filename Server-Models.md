These models are annotated with @ServerModel, they will be automatically downloaded and uploaded to an existing REST Api, using JSON or Url Encoded Form format.

```java
@ServerModel(
        baseUrl= "http://example.com",
        get="/data"
)
@UseModel
@EBean
public class MyModel extends Model {

}
```

Parameters:
> The base url to the REST Api to be used. This parameter supports [Formatted Syntax](Formatted Syntax).
```java
String baseUrl();
``` 
***  

> A single route or a list of routes that will be accessed with HTTP GET method to download the model. This parameter supports [Formatted Syntax](Formatted Syntax).
```java
String[] get() default {""};
``` 
***  

> Headers to be passed to the routes specified in the "get" parameter.
```java
String[] getHeader() default {""};
``` 
***  

> A single route or a list of routes that will be accessed with HTTP POST method to upload the model. This parameter supports [Formatted Syntax](Formatted Syntax).
```java
String[] post() default {""};
``` 
***  

> Headers to be passed to the routes specified in the "post" parameter. This parameter supports [Formatted Syntax](Formatted Syntax).
```java
String[] postHeader() default {""};
``` 
***  

> How to Post the data, two value are available: 
* PostType.Body: Will send in the body of the POST request a JSON representing the current object.
* PostType.Fields: Will encode every field in the body of the POST request using a Form Encoded Format, similar to an HTML Form Post.

```java
ServerModel.PostType[] postType() default {ServerModel.PostType.Body};
``` 
***  

> Save the response of the request in the specified field
```java
String model() default "";
``` 
***  

> Save the response of the request in the specified model
```java
Class<?> modelClass() default Object.class;
``` 
***  

**See Also**

* [Server Models Example](Server Models Example)