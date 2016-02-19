Actions define the flow of the application once they have been fired. How it is exactly triggered the action depends of the name assigned to the field. By default, if the name doesn't contain a keyword to one of the 3 action types, then it is assumed that the action is a layout ID and it is executed in the OnClick event, but if such ID is not found, the action is treated as initiated by a method or a Firable Action.

Actions in DecleX are initiated by: 

1. The User Interface
2. Events
3. Existing Methods 

There's a set of available actions in DecleX

* [Enhanced Activities](#eactivity)
* [Enhanced Fragments](#efragment)
* [Events](#event)
* [Models](#model)
* [Android Components](#acomponent)

### Action Parameters

Action parameters are passed directly in a string. When an action accept more than one parameter, this can be provided in the same string separating each parameter by "$" or by "->".

### Available Actions

>All the examples below will use a field named "btnAction", so it is assumed that in the visual interface exists a button with that Id that will fire the actions once the user click it.


<a name="eactivity">**Enhanced Activities**</a>

Any enhanced activity can be used in an action. The Activity will be automatically opened when the action is fired:
```java
@Action
MainActivity btnAction;
```

If the activity has any extra argument, it can be provided in the annotation:
```java
@EActivity(R.layout.activity_login)
public class EnhancedActivity extends Activity {

    @Extra
    int age;

}
```

```java
@Action("age=25")
EnhancedActivity btnAction;
```

When starting activities, you can specify Flags (represented by the `setFlag()` function in the Activity Intent), and action (represented by the `setAction()` function in the Activity Intent)

To provide any of these argument use the "flags" keyword, or "action" keyword. You should separate several parameters by the symbol "$" or "->"

```java
@Action("age=25 $flags=Intent.FLAG_ACTIVITY_CLEAR_TOP")
EnhancedActivity btnAction;
```

<a name="efragment">**Enhanced Fragments**</a>

Any enhanced fragment can be used in an action. The Fragment will be automatically shown when the action is fired. It is assumed the current activity contains a Layout to hold the fragment with ID `R.id.container`

```java
@Action
MainFragment btnAction;
```

If the fragment has any extra argument, it can be provided in the annotation:
```java
@EFragment(R.layout.activity_login)
public class EnhancedFragment extends Activity {

    @FragmentArg
    int age;

}
```
```java
@Action("age=25")
EnhancedFragment btnAction;
```


<a name="event">**Events**</a>

Any event can be fired with an action

```java
@Event MyEvent event;

@Action
MyEvent btnAction;
```

If the event has any extra argument, it can be provided in the annotation:

```java
@Event("message: String") MyEvent event;

@Action("message=\"Hello world!\"")
MyEvent btnAction;
```


<a name="model">**Models**</a>

Models can be Loaded and Put with an action. You should provide the field name of the model:

```java
@Model
User user;

@Action("user")
GetModel btnAction;
```
```java
@Model
User user;

@Action("user")
PutModel btnAction;
```
```java
@Model
User user;

@Action("user")
GetAndPutModel btnAction;
```

You can provide also "query" and "orderBy" parameter for the injection process

```java
@Model
List<User> users;

@Action("query = age > 20 -> orderBy = name DESC -> users")
GetModel btnAction;
```

>Important! The "query" and "orderBy" parameters should be provided before the field name.

<a name="acomponent">**Android Components**</a>

*Toast*

Toast can easily be shown by an action:

```java
@Action("Hello World!")
Toast btnAction;
```

*AlertDialog and ProgressDialog*

Alert and Progress Dialogs can be easily constructed and displayed by an action:

```java
@Action("message=\"Hello World\"")
AlertDialog btnAction;

@Action("message=\"Saving Data...\"")
ProgressDialog btnAction;
```

You can assign any Android Component to an existing variable using the symbol "="

```java
Dialog dialog;

@Action("message=\"Hello World\" -> =dialog")
AlertDialog btnAction;
```

And you can also assign to a "virtual variable" using the symbol ":" in order to be used later in another action

```java
@Action("message=\"Hello World\" -> :dialog")
AlertDialog btnAction;
```
