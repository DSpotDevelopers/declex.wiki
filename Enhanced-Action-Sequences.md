>IMPORTANT!! THIS FEATURE IS NOT PROGRAMMED YET, IT'S INTENDED TO SUPPORT NORMAL ACTIONS IN A WAY THAT GIVES TO THE PROGRAMMER MORE CONTROL OVER THE EXECUTION OF THE ACTION ITSELF. IT CAN BE ALSO EASIER TO UNDERSTAND FOR PROGRAMMERS.

Enhanced Action Sequences are implemented annotating a Method with @Action. They permit a higher control of the action, as well as an easier understanding of the control structures.

The name of the method should follow the same rules explained in [Action Types](Action Types). Each Action have to be passed in the parameter with an `EAction` object:

```java
@Action
void btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {

}
```

### EAction Object

This is `EAction` class:

```java
public abstract class EAction<T> {
    public boolean runOnUiThread;

    public T action;
    public Controller<T> controller;

    public EAction<?> next;

    public abstract void run();

    public void run(EAction eAction) {
        next = eAction;
        this.run();
    }
}
```

EAction object has a set of fields that simplify the control of the overall action.

>`action`: Represents the action itself, it can be used to initialize parameters of the action:
```java
@Action
void btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {
    toast.action.setMessage("Hello World!");
}
```
***
`controller`: Represents the controller object that can be used to dynamically change the action behavior
```java
@Action
void btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {
    toast.controller = new Controller<Toast>() {
        @Override
        public void before(Toast toast) {
            if (isSuccessful) {
                toast.setText("Action OK");
            } else {
                toast.setText("Action ERROR");
            }
        }
    };
}
```
***
`next`: Represents the next `EAction1 that's going to be executed. Setting this parameter can change the flow of the Sequence. You can also set to null if you want to avoid executing more actions
```java
@Action
void btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {
    toast.controller = new Controller<Toast>() {
        @Override
        public void before(EAction<Toast> toast) {
            if (isSuccessful) {
                toast.action.setText("Action OK");
            } else {
                toast.action.setText("Action ERROR");
                toast.next = null; //This will avoid to start the MainActivity
            }
        }
    };
}
```
***
`runOnUiThread`: If set to true, the action will be executed on the Ui Thread.
```java
@Action
void btnAction(EAction<PutModel> $model, EAction<Toast> toast) {
    toast.runOnUiThread = true;
    toast.controller = new Controller<Toast>() {
        @Override
        public void before(Toast toast) {
            if (model.isSaved()) {
                toast.setText("Model has been saved");
            } else {
                toast.setText("Model couldn't be saved");
            }
        }
    };
}
```
***
`run(), run(EAction)`: This methods run the action itself, if an `EAction` is passed like parameter, then this will set the `next` parameter for the next action to execute.
```java
@Action
void btnAction(EAction<PutModel> $model, EAction<Toast> toast) {
    toast.action.setText("Saving object");
    toast.run();   
>
    toast.runOnUiThread = true;
    toast.controller = new Controller<Toast>() {
        @Override
        public void before(Toast toast) {
            if (model.isSaved()) {
                toast.setText("Model has been saved");
            } else {
                toast.setText("Model couldn't be saved");
            }
        }
    };
}
```

### Injecting Needed Parameters

Any variable at which the original Action has accessed can be injected directly into the Action Method.

>In this example, `parent` variable an `model` are injecting when clicking over a list view item. See [Action Types: On Item Clicked](Action Types#itemclicked)

```java
@Action
void listViewItemClicked(
    EAction<DetailActivity_.IntentBuilder_> activity, 
    ListView parent, User model
) {
    activity.action.user(model);
}
```

### Action Parameters

All the structures explained in [About Flow Control](About Flow Control) are totally applicable to the Enhanced Actions.

```java
@Model
User currentUser;

@Action({"finish();", "user=currentUser -> finish();"})
boolean btnAction(EAction<SignUpActivity> signUpActivity, EAction<MainActivity> mainActivity) {
    signUpActivity.next = null;  //This will avoid executing mainActivity if signUpActivity goes back.

    if (isRegistered) return mainActivity;
    return signUpActivity;
}
```

### Controller<Model> Object

This is `Controller` base class:

```java
public class Controller<A> {
    public boolean breakFlow;

    public void before() {

    };

    public void before(A action) {

    };


    public void before(EAction<A> eAction) {

    };

    public void after() {

    };

    public void after(A action) {

    };


    public void after(EAction<A> eAction) {

    };
}

```

Any of the methods can be override depending of what parameter is needed in the code. All "before" methods are executed before executing the Action, all "after" methods, after the execution. Setting `breakFlow=true` in any method will halt completely the execution of the action.

### Result of the Action

The result of the Action can be used to control the start of the action itself. If the action function returns a boolean, returning `false` will stop cancel the execution of the Action:

```java
@Action
boolean btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {
    if (isReady) return true;

   return false;
}
```

If `EAction` is returned, it will be used to start the Action execution:


```java
@Action
EAction btnAction(EAction<SignUpActivity> signUpActivity, EAction<MainActivity> mainActivity) {
    signUpActivity.next = null;  //This will avoid executing mainActivity if signUpActivity goes back.

    if (isRegistered) return mainActivity;
    return signUpActivity;
}
```
