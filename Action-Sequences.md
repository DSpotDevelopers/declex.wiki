>Information! Action Sequences shows a way to easily implement a sequence of actions, it improve also the performance of the overall action, but the Actions in this way can be difficult to understand specially when adding several control structures, in such case we recommend to use our [Enhanced Action Sequences Syntax](Enhanced Action Sequences)

To execute an action after another (depending of the weather was successful the previous action), it is used a Sequences of Actions.

The general form of a Sequence is:

```java
@Action({"parameters action 1", "parameter action 2", ..., "parameter action N"})
S'N'<Action1, Action2, ..., Action'N'> actionFieldName;
```

Here `N` represents the number of actions used... Right now DecleX supports up to 5 actions in the sequence. See that the parameters for the Action1 are passed the first in the Parameters of the Annotation, then the parameters for the Action2 an so on.

### Sequence Control

In Sequences you can end the conditionals with `??` or `!?`, this will give access to a IF...ELSE structure with the condition. 

* `??` This will Execute the current action if the condition is satisfied, if not, it'll execute the second action.
* `!?` This will Execute the current action if the condition is satisfied, if not, it'll execute the second action. But with the difference that after executing the current action, if it's successful, the next action will be executed as well.

You can also execute java code before or after the sequence is started, or make logical tests adding action starting with the symbol "#". This can be very useful to access variable that are not available inside the sequences.

```java
@Action({
   "#;event.performOperation();",
   "#event.isSuccessful()??",
   "Everything is OK",
   "Something were wrong"
})
S2<Toast, Toast> onShowToast;
```

### Firing Sequences

Sequences can also be fired with the `fire()` method.

```java
@Model
Data data;

@Action({"data", "finish();"})
S2<PutModel, MainActivity> sequence;

public void someMethod() {
    sequence.fire();
}
```

**Example**

* [Action Sequences Example](Action Sequences Example)