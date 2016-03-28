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

> Specify a default query for all the injected models, when not query is provided
```java
String defaultQuery() default "";
```
***

### Debuggin the request result

To debug or get more information of the specific request made to the server, it can be declared a static method that takes as a parameter the Response object from the server

```java
static void getResponse(Response response) {
   //Do something with the response
}
```


### Method executed when the model is successfully downloaded

When a field is injected successfully from a Server Model (it means that the information was downloaded from the Server Successfully), a method named "serverModelLoaded" is triggered. This method is totally optional.

```java
void serverModelLoaded(String query, String orderBy) {
    //Do something with the data
}
```

The string parameters "query" and "orderBy" are totally optional, so you can omit one or both of them, the only important thing is that the first parameter is the "query" passed to the @Model annotation when injecting the class, and the second is the "orderBy" parameter. 


**Example**

* [Server Models Example](Server Models Example)