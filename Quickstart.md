# Installation
Install the newest version of Mod Settings. Then, add it as you would any other reference.

# Usage
Import it by adding:  
`using ModSettings`

If you want to avoid having to write the class name constantly, write:  
```
using static ModSettings.ModSettingsMain;
using static ModSettings.ControlStructs;
```

To add a settings page you need to call the RegisterMod function in OnInitializeMelon. This function has 2 overloads:  
`RegisterMod(string modName, object modClass, object[] controls)`  
`RegisterMod(string modName, object modClass, object[] controls, bool resetButton)`
* **modName** is the name of your mod. It should be in the form of Pascal case, such as "ExampleMod"
* **modClass** is the instance of the class containing all the values that will be modified in using the settings menu. If the values are in the class that is calling the OnInitializeMelon method, you can use `this`. If it is a different class, you need to get a reference to that class' instance. If the class is static, use `null`.  
* **controls** is the list of controls that will be in your settings menu. The order of the controls in the array is the order that they will be displayed in on the settings menu. A full list of possible controls is found in the [Controls](https://github.com/SirBaconIII/ModSettings/wiki/Controls) page of the wiki.  
* **resetButton** is an optional argument that defines whether or not the "Reset all settings" button will be available. Set it to true to show the button and false to not show the button. If you do not pass in this argument, it will default to true.  

The RegisterMod function is stored in the ModSettingsMain class, and the controls are stored in the ControlStructs class.  
Note that you can run RegisterMod multiple times in the same mod and have multiple mod pages, but you cannot have 2 registered mods with the same name.

Here is an example of a valid mod:  
```
using MelonLoader;
using ExampleMod;
using System;
using static ModSettings.ModSettingsMain;
using static ModSettings.ControlStructs;

[assembly: MelonInfo(typeof(ExampleModMain), "Example Mod", "0.1.0", "YourName")]
namespace ExampleMod
{
    class ExampleModMain : MelonMod
    {
        public string exampleText = "Hello world";

        public override void OnInitializeMelon()
        {
            Type exampleMod = typeof(ExampleModMain);
            MelonLogger.Msg("what");

            RegisterMod("Example Mod", this, new object[] { new Label("This is a settings page"), new TextField(exampleMod.GetField("exampleText")) } );
        }
    }
}
```

If you want to perform any sort of processing on values that are controlled by a control (For example, rounding a float), you should put it in the OnGUI callback, inside of an `if (renderGui) {}` block, like this:

```
public override void OnGUI()
{
    if (renderGui)
    {
        exampleFloat = Mathf.Round(exampleFloat, 2);
    }
}
```

`renderGui` is a bool that is stored in the ModSettingsMain class, and is true when the GUI is open. Making your processing only run when the GUI is open helps with performance by not doing unnecessary calculations when the GUI isn't open.