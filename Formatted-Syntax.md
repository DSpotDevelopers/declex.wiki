In Declex, many parameters can be formatted, in order to include Java Code in them. For it, you should put the java code inside a `{<java code>}` block.

Let's say that we have an annotation that supports formatting in some of it's parameters, then we can pass a Formatted String, referencing several methods or fields in the code.

>Ex.  

>"The name of the user is {getUserName()}"  

This is converted to:
```java
"The name of the user is " + getUserName();
```


# Old Style

In Declex, many parameters can be formatted, in order to include Java Code in them. For it, the function String.format() is used. By rule, the string is separated by the ";" character.

Let's say that we have an annotation that supports formatting in some of it's parameters, then we can pass a Formatted String, referencing several methods or fields in the code.

>Ex.  

>"The name of the user is %s; getUserName()"  

This is converted to:
```java
String.format("The name of the user is %s", getUserName());
```


