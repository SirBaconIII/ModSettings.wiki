Mod Settings supports every unity IMGUI control except for scrollbars. More info on each control is available in the [Unity docs](https://docs.unity3d.com/Manual/gui-Controls.html).

# Label
A Non-interactive bit of text.

2 Constructors:
Label(string text)
Used when the text won't change

Label(FieldInfo dynamicText)
Used when the text will change, like for a display for the value of a slider. FieldInfo must be of type string.

# Button
Runs a method when clicked.

2 Constructor:
Button(string text, MethodInfo buttonMethod)
text is for the text displayed on the button, button method is the method that the button will run when clicked

