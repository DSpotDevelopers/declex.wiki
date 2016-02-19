Actions define the flow of the application once it has been fired. How it is exactly triggered the action depends of the named that has been assigned to the field. By default, if the name doesn't contain a keyword to one of the 3 action types, then it is assumed that the action is a layout ID and it is executed in the OnClick event, but if such ID is not found, the action is treated as initiated by a method or a Firable Action.

Actions in DecleX are initiated by: 

1. User Interface
2. Events
3. Existing Methods 


### Available Actions

All the examples below will use the field named "btnAction", so it is assumed that in the visual interface exists a button with that Id that will fire the actions once the user click it.


**Enhanced Activities**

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


**Enhanced Fragments**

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


**Events**

Any event can be fired with an action

```java
@Event MyEvent event;

@Action
MyEvent btnAction;
```

**Models**
GetModel
PutModel
GetAndPutModel

**Android Components**
AlertDialog
ProgressDialog
Toast