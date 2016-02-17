To populate a view with a model, we annotate the model injected field with @Populator. 

```java
@Model
@Populator
User user;
```

This will use the methods and fields from the model to populate the data in the user interface. In the user interface, the ID's should be assigned following one of the  next rules:

* The ID should start with the field name plus "_" plus the field or method name. Ex: user_name to populate with user.getName()
* The ID should start with the field name and then the field or method name starting with a capital letter. Ex: userName to populate with user.getName();

To access to the model fields that are Models, it can be done following the same rules... let's say that the User model has a field named "partner" that it's also an User, and you want to populate a view with the "partner" name, then you assign the id in the layout to the view to be populated as user_partner_name.

You can Populate three different views:
  1. TextView and any of its subclasses (Ex. EditText). TextViews are populated using the method "setText()", the field that is gonna to be used is automatically cast to an String if it is required.
  2. ImageView and any of its subclasses. ImageViews are populated using <a href="http://square.github.io/picasso/" target="_blank">Picasso library</a>. You can pass as parameter an URL (it'll be downloaded in background by Picasso), an File object, a resource id (ex. R.drawable.image), or a file path.
  3. AdapterView and any of its subclasses (Ex. ListView, GridView), See [Populating AdapterViews](#populating-adapterviews)

### Populating AdapterViews