>IMPORTANT!! THIS FEATURE IS NOT PROGRAMMED YET, IT'S INTENDED TO SUPPORT NORMAL ACTIONS IN A WAY THAT GIVES TO THE PROGRAMMER MORE CONTROL OVER THE EXECUTION OF THE ACTION ITSELF. IT CAN BE ALSO EASIER TO UNDERSTAND FOR PROGRAMMERS.

Enhanced Action Sequences are implemented annotating a Method with @Action. They permit a higher control of the action, as well as an easier understanding of the control structures.

The name of the method should follow the same rules explained in [Action Types](Action Types). Each Action have to be passed in the parameter with an `EAction` object:

```java
@Action
void btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {

}
```

### EAction object

EAction object has a set of field that simplifies the control of the overall action.

>`action`: Represents the action itself, it can be used to initialize parameters of the action:
```java
@Action
void btnAction(EAction<Toast> toast, EAction<MainActivity> activity) {
    toast.action.setMessage("Hello World!");
}
```
***
>`controller`: Represents the controller object that can be used to dynamically change the action behavior:
```java
boolean isSuccessful;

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
