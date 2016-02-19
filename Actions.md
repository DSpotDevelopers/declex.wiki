Actions define the flow of the application once they have been fired. How it is exactly triggered the action depends of the name assigned to the field. By default, if the name doesn't contain a keyword to one of the 3 action types, then it is assumed that the action is a layout ID and it is executed in the OnClick event, but if such ID is not found, the action is treated as initiated by a method or a Firable Action.

There's several structures you can use to control your actions execution:

* [Action Parameters](#action-parameters)
* [Executing java code](#executing-java-code)
* [Conditionals](#conditionals)

Actions in DecleX are initiated by: 

* [The User Interface](#the-user-interface)
* [On Events](#on-events)
* [Existing Methods](#existing-methods)

There's a set of available actions in DecleX

* [Enhanced Activities](#enhanced-activities)
* [Enhanced Fragments](#enhanced-fragments)
* [Events](#events)
* [Models](#models)
* [Android Components](#android-components)

## About Flow Control

### Action Parameters

Action parameters are passed directly in a string. When an action accept more than one parameter, this can be provided in the same string separating each parameter by "$" or by "->".

>This code reload `users` field with a new `orderBy` and `query` parameter. See [Models](#models).

```java
@Model
@Populator(R.id.item_user)
List<User> users;

@Action("orderBy=age -> query = age > 20 $users)
GetModel btnAction;
```

### Executing java code

You can execute java code in the action, this permits that you call any existing method or perform any action prior or after the action execution. If you want that the code be executed before the action, you should write: ";"+code+";". For the code to be executed after the action simply end the line with ";"

>This code will run `doSomethingBefore()` method, then will start MainActivity and will run `finish()` method. See [Enhanced Activities](#enhanced-activities)

```java
@Action(";doSomethingBefore(); -> finish();")
MainActivity btnAction;

void doSomethingBefore() {

}
```

### Conditionals

To execute the action under certain condition, you should end the logical parameter with the symbol "?"

>This code will start the activity only if startEnabled is true. See [Enhanced Activities](#enhanced-activities).

```java
boolean startEnabled;

@Action("startEnabled? -> finish();")
MainActivity btnAction;
```

In the conditional can be any valid boolean expression.

## Action Types

The name of the field used to declared the action, indicates how to initiate the action

### The User Interface

**On View Clicked**

To indicate that action will be initiate when a view is Clicked in the user interface, you should end your field name with "Clicked"

```java
@Action
MainActivity btnActionClicked;
```

In this action you have access to the variable `view` that represents the View that was clicked. This can be used for performing more operations over the View itself:

```java
@Action("view.setEnabled(false);")
MainActivity btnActionClicked;
```

>By default, if you simply write your view Id (Ex. "btnAction") it's going to be assumed that the action is initiated by a click over that view. There's also a set of other terminations that can be used for this, these are all the available terminations:
>
+ "Click"
+ "_click"
+ "Clicked"
+ "_clicked"
+ "Press"
+ "_press"
+ "Pressed"
+ "_pressed"

**On View Long Clicked**

To indicate that action will be initiate when a view is Long Clicked in the user interface, you should end your field name with "LongClicked"

```java
@Action
MainActivity btnActionLongClicked;
```

In this action you have access to the variable `view` that represents the View that was clicked. 

>There's also a set of other terminations that can be used for this, these are all the available terminations:
>
+ "LongClick"
+ "_longclick"
+ "LongClicked"
+ "_longclicked"
+ "LongPress"
+ "_longpress"
+ "LongPressed"
+ "_longpressed"


**On Item Clicked**

To indicate that an action will be initiate when an item of an AdapterView (Ex. ListView, GridView, Spinner) is Clicked in the user interface, you should end your field name with "ItemClicked"

```java
@Action
MainActivity listViewItemClicked;
```

In this action you have access to the variable `parent` that represents the AdapterView that was clicked, to the variable `view` representing the View that was clicked, the variable `position` representing the Index of the Item that was clicked, and the variable `model` representing the Model that was used to fill that item.

>In this example a ListView is populated with a list of User models, and when a User is clicked, it is passed to a ProfileActivity to show information about this user

```java
@EActivity(R.layout.activity_main)
public class MainActivity extends Activity {
    @Model
    @Populator
    List<User> users;

    @Action("user=model")
    ProfileActivity usersItemClicked;
}

@EActivity(R.layout.activity_profile)
public class ProfileActivity extends Activity {
    @Extra
    @Populator
    User_ user;
}

```

>There's also a set of other terminations that can be used for this, these are all the available terminations:
>
+ "ItemClick"
+ "_itemclick"
+ "ItemClicked"
+ "_itemclicked"
+ "ItemPress"
+ "_itempress"
+ "ItemPressed"
+ "_itempressed"

**Action Bar Menu**

To indicate that an action will be initiate when an the Menu is Clicked in the user interface, you should end your field name with "Menu"

>In this example MainActivity is started after the user press the menu with id "main"

```java
@Action
MainActivity mainMenu;
```
>There's also a set of other terminations that can be used for this, these are all the available terminations:
>
+ "Menu"
+ "_menu"
+ "MenuItem"
+ "_menuitem"

### On Events

### Existing Methods

## Available Actions

>All the examples below will use a field named "btnAction", so it is assumed that in the visual interface exists a button with that Id that will fire the actions once the user click it.


### Enhanced Activities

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

### Enhanced Fragments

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


### Events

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


### Models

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

### Android Components

**Toast**

Toast can easily be shown by an action:

```java
@Action("Hello World!")
Toast btnAction;
```

**AlertDialog and ProgressDialog**

Alert and Progress Dialogs can be easily constructed and displayed by an action:

```java
@Action("message=\"Hello World\"")
AlertDialog btnAction;

@Action("message=\"Saving Data...\"")
ProgressDialog btnAction;
```
***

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
