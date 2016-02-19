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