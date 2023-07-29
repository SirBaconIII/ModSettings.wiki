Mod Settings supports every unity IMGUI control except for scrollbars. More info on each control is available in the [Unity docs](https://docs.unity3d.com/Manual/gui-Controls.html).

# Label
A Non-interactive bit of text.

2 Constructors:  

`Label(string text)`   
Used when the text won't change

`Label(FieldInfo dynamicText)`  
Used when the text will change, like for a display for the value of a slider. dynamicText can be any type that supports the .ToString() function.

# Button
Runs a method when clicked.

2 Constructors:

`Button(string text, MethodInfo buttonMethod)`  
text is for the text displayed on the button, button method is the method that the button will run when clicked

`Button(string text, MethodInfo buttonMethod, object[] methodParameters)`  
Used when the method the Button runs has parameters, passes in methodParameters as the paramaters.

# RepeatButton
Identical to the Button, but runs the method on every frame

2 Constructors:

`RepeatButton(string text, MethodInfo buttonMethod)`  
text is for the text displayed on the button, button method is the method that the button will run when clicked

`RepeatButton(string text, MethodInfo buttonMethod, object[] methodParameters)`  
Used when the method the RepeatButton runs has parameters, passes in methodParameters as the paramaters.

# TextField
A simple, single line text field. Used for string values.

1 Constructor:

`TextField(FieldInfo field)`  
field is the text inside of the TextField. field will be changed through the TextField. The variable that field represents must be of type string.

# TextArea
Identical to TextField, but supports multiple lines

1 Constructor:

`TextArea(FieldInfo field)`  
field is the text inside of the TextArea. field will be changed through the TextArea. The variable that field represents must be of type string.

# Toggle
A checkbox with an on/off state. Used for bool values.

1 Constructor:

`Toggle(FieldInfo field, string name)`  
field is the value that will be changed depending on the toggle. The variable that field represents must be of type bool.
name is the text that will be displayed next to the toggle checkbox

# Toolbar
A row of buttons