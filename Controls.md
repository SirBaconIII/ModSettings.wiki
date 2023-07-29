Mod Settings supports every unity IMGUI control except for scrollbars. More info on each control is available in the [Unity docs](https://docs.unity3d.com/Manual/gui-Controls.html).

# Label
A non-interactive bit of text.

2 Constructors:  

`Label(string text)`   
* **text** is the text that is displayed.

`Label(FieldInfo dynamicText)`  
* **dynamicText** is the text that is displayed. It is used when the text on the label may change. The variable dynamicText can be any type that supports the .ToString() method.

# Button
Runs a method when clicked.

2 Constructors:

`Button(string text, MethodInfo buttonMethod)`  
* **text** is for the text displayed on the button
* **button** method is the method that the button will run when clicked

`Button(string text, MethodInfo buttonMethod, object[] methodParameters)`  
* **text** is for the text displayed on the button
* **buttonMethod** is the method that the button will run when clicked  
* **methodParameters** is the parameters that will be passed to buttonMethod. The order of the array should match the order of the arguments of buttonMethod.

# RepeatButton
Identical to the Button, but runs the method on every frame.

2 Constructors:

`RepeatButton(string text, MethodInfo buttonMethod)`  
* **text** is for the text displayed on the button  
* **button** method is the method that the button will run when clicked

`RepeatButton(string text, MethodInfo buttonMethod, object[] methodParameters)`  
* **text** is for the text displayed on the button
* **buttonMethod** is the method that the button will run when clicked  
* **methodParameters** is the parameters that will be passed to buttonMethod. The order of the array should match the order of the arguments of buttonMethod.

# TextField
A simple, single line text field. Used for string values.

1 Constructor:

`TextField(FieldInfo field)`  
* **field** is the text inside of the TextField. field will be changed through the TextField. The variable that field represents must be of type string.

# TextArea
Identical to TextField, but supports multiple lines.

1 Constructor:

`TextArea(FieldInfo field)`  
* **field** is the text inside of the TextArea. field will be changed through the TextArea. The variable that field represents must be of type string.

# Toggle
A checkbox with an on/off state. Used for bool values.

1 Constructor:

`Toggle(FieldInfo field, string name)`  
* **field** is the value that will be changed depending on the toggle. The variable that field represents must be of type bool.
* **name** is the text that will be displayed next to the toggle checkbox

# Toolbar
A row of buttons, only one can be active at a time. Used with enums or to switch between a limited amount of int options.

1 Constructor:

`Toolbar(FieldInfo field, string[] toolbarStrings)`  
* **field** is the value that will be changed depending on the button pressed. The variable that field represents must be of type int or an enum.  
* **toolbarStrings** is a string array of the text that will be displayed on the buttons. The number of elements in the array determines the number of buttons.

# SelectionGrid
Identical to a Toolbar, but the buttons are arranged in a grid instead of one row.

1 Constructor:

`SelectionGrid(FieldInfo field, string[] selectionStrings, int columnNumber)`
* **field** is the value that will be changed depending on the button pressed. The variable that field represents must be of type int or an enum.  
* **toolbarStrings** is a string array of the text that will be displayed on the buttons. The number of elements in the array determines the number of buttons.  
* **columnNumber** is the number of columns in the grid

# HorizontalSlider
* A horizontally sliding knob. Used with floats or ints.

4 Constructors:

`HorizontalSlider(FieldInfo field, float minValue, float maxValue)`  
`HorizontalSlider(FieldInfo field, FieldInfo minValueField, float maxValue)`  
`HorizontalSlider(FieldInfo field, float minValue, FieldInfo maxValueField)`  
`HorizontalSlider(FieldInfo field, FieldInfo minValueField, FieldInfo maxValueField)`  
* **field** is value that will be changed depending on the position of the knob. The variable that field represents must be of type int or float.
* **minValue**, **minValueField**, **maxValue**, **maxValueField** represent the minimum and maximum possible values. the minimum and maximum can be represented either by a float or a FieldInfo. Any combination of float and FieldInfo is valid. Use float when their values dont change and FieldInfo when the values will change. The variable that the FieldInfo version represents must be of type float.

# VerticalSlider
Identical to HorizontalSlider, but the slider is vertical instead of horizontal.

4 Constructors:

`VerticalSlider(FieldInfo field, float minValue, float maxValue)`  
`VerticalSlider(FieldInfo field, FieldInfo minValueField, float maxValue)`  
`VerticalSlider(FieldInfo field, float minValue, FieldInfo maxValueField)`  
`VerticalSlider(FieldInfo field, FieldInfo minValueField, FieldInfo maxValueField)`  
* **field** is value that will be changed depending on the position of the knob. The variable that field represents must be of type int or float.
* **minValue**, **minValueField**, **maxValue**, **maxValueField** represent the minimum and maximum possible values. the minimum and maximum can be represented either by a float or a FieldInfo. Any combination of float and FieldInfo is valid. Use float when their values dont change and FieldInfo when the values will change. The variable that the FieldInfo version represents must be of type float.

# Spacing
Empty, vertical space. Used for formatting. Note that this is the only control that is not on the unity controls page, and the struct doesn't match the IMGUI function name, which is `GUILayout.Space()`

1 Constructor:

`Spacing(int pixels)`  
* **pixels** is the amount of vertical space it creates in pixels.