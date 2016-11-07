Actions permit to write easy to understand and clean code in java, adding simplicity to the code, and writing effectively much less code than with any library that can be created by any traditional method.

## Using Actions

Action language can be used with any method or field annotated with:

* @Action
* @AfterInject, @AfterViews (only for fields)
* @Click, @LongClick, @Touch, @ItemClick, @ItemLongClick, @ItemSelect, @CheckedChange, @FocusChange, @EditorAction

To access easily to the actions, it is recommended to include the Action model statically:

```java
import static com.dspot.declex.Action.*;
```

## Actions in Fields

When annotating fields, an action can be executed immediately after the field element is triggered.

The field name can be:

###A method

```java
@Action
$FragmentLogin onCreate;
```

###The id of an element in the layout

```java
@Click
$MainActivity btnLogin;

@LongClick
$InformationFragment btnLogin; 
```

###An event
```java
@Action
$EventReceivedFragment onMessageReceived;
```

##Parameters for the Actions in Fields

Parameters can be specified, assigning to the field the action constructor:

```java
@Click
$MainActivity btnLogin = $MainActivity().extraParam("Cool!");
```

##Actions in methods

The actions in methods are a powerful and the most efficient way to describe an action to be executed after a specific event is triggered.

The action language permits to get rid of the verbose java code involved in the listeners. Using If's statements to select the event, the actions permit to improve the code, make it look better, and speed up the development in Java.

>Ex.: How to display an alert dialog to the user, go to a different fragment if "OK" button is pressed, or show a Toast to the user if the "Cancel" button is pressed.

```java
@Click
void btnLogout() {
    $AlertDialog().title("My Application").message("Are you sure you want to exit?").
                  .positiveButton("OK").negativeButton("Cancel");

    if ($AlertDialog.NegativeButtonPressed) {
        $Toast("You decided to continue in the app");
    }

    if ($AlertDialog.PositiveButtonPressed) {
        $LoginActivity();
        finish();
    }
}
```

>Ex.: Showing a list of countries to the user to select, and displaying the selected country in the user interface.

```java
@Click
void btnSelectCountry(TextView selectedCountry) {
    String[] countries = new String[]{"United State", "France", "England", "China", "Japan"};
    $AlertDialog().items(countries);

    if ($AlertDialog.ItemSelected) {
        int $position = 0;
        selectedCountry.setText(countries.get($position));
    }
}
```

## Action Rules and features

The actions are commanded by a set of very simple rules and includes several features.

### Actions are sequences

All the actions are a sequence of statements, that is triggered by the Action identifier. 

>Ex.: Ask to the user if he wants to send some information to the server, if so, do this information in a background thread, and then show a toast back to the user (this should be done in the Main Thread). 
>In this example, is seen that each action is executed only after the previous action has concluded, the method enters in background after the user presses "Yes", then the information is sent to the server, after this operations concludes, it goes to the Main Thread (UIThread), and shows a toast to the user.

```java
@Model
Information info;

@Action
void sendInfo() {
    $AlertDialog().message("Want to send the information")
        .positiveButton("Yes").negativeButton("No");

    if ($AlertDialog.NegativeButtonPressed) {
        $Toast("It was canceled");
    }

    $Background();
    $PutModel(info);

    $UIThread();
    $Toast("Information sent to the server");
}
```

### Actions can be executed in parallel

Sometimes, is required to executed to actions in parallel, for this, a block of code can be always opened, the block of codes restrict the actions to within their limits.. 

>Ex.: Send information in parallel to a server

```java
@Action
void sendInfo() {
    $AlertDialog().message("Press continue to send all the information").positiveButton("Continue");
    
    {
        $Background();
        $PutModel(info1);
        $Toast("The information number 1 has been sent");
    }

    {
        $Background();
        $PutModel(info2);
        $Toast("The information number 2 has been sent");
    }
}
```

### Any variable can be injected using the "$" symbol:

If a value is needed from within the context, the dollar sign can be used to injected, for instance, to access to the variables of a normal java listener (like the position of the item that was selected). 

>Ex.: Accessing to the model of a List Populator:

```java
@Model
@Populator
List<User_> users;

@ItemClick
void usersItemClicked() {
    User_ $model = null;
    $Toast("The selected user was {$model.getName()}");
}
```

### Formatted Syntax

The [Formatted Syntax](Formatted Syntax) can be used in most of the methods in actions that accepts a String as parameter.

Ex.:

```java
@Action
void showInformation(String information) {
    $AlertDialog().message("The received information is {information}");
}
```

### Actions Limitations

* Actions can be used only in the method body, code blocks, and blocks withing If's statements.
* If's statements should be declared in blocks, { }, as well as the `else` clause.
* Anonymous classes are not supported in Action methods, so you should not use listeners or instantiate an anonymous class in the method body.

**See Also:**

* [Built-In Actions](Built-In Actions)
* [Programming Actions](Programming Actions)
