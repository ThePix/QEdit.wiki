To potentially allow authors to create libraries for other users, the tab definitions are (partly) in JSON files. Potentially any number can be added.

The file must be in the same SRC directory, and have a .json extension.

### JSON

JSON is a data format, just as XML is, but is structured very much like JavaScript, but with some minor differences (or restrictions, as these are all valid in JavaScript too).

- Names in dictionaries must be in quotes
- You must use double quotes for all strings
- You cannot have a comma after the last entry in a list or dictionary
- You cannot include code

I suggest always validating your JSON [here](https://jsonlint.com/), as it will be far more helpful when looking for an error.

### In QEdit

QEdit will expect a list containing dictionaries. Each dictionary should define one tab or one control on an existing tab. For new tabs, it should contain these values:

- action: Set to "tab".
- tabName: Name of the tab.
- displayIf: Optional; if present the tab will only be displayed if this is true (use "o" to stand in for the object).
- tabControls: List of controls to add.

The tabControls list should contain one dictionary per control to appear on the tab. The dictionaries should contain:

attribute|type|optional|comment
---|---|---|---
name|string|n|The name of the attribute on the object that this will set.
type|string|n|The type of control (text field, checkbox, etc.).
default|any|n|A default value for the attribute.
display|string|n|How the attribute control is named for users.
tooltip|string|y|Text that appears if the user hovers over the control, giving information about what it is.
displayIf|string|y|The control will only display if this string evaluates to true for this object; use "o" as a stand-in for the object.
options|string array|y|The options available for a select control.

For a new control on an existing tab:

- action: Set to "extend".
- tabName: Name of the tab.
- ... all the values for a control above.


### Control types

The type can be:

- select: A dropdown list, using the options attribute to populate it.
- objects: A dropdown list, using the objects in the game to populate it. 
- flag: A checkbox.
- todolist: Used only for conversion notes; the only interaction is to delete the whole list.
- textarea: A large area for long text.
- title: A title (no interaction, just displayed).
- scriptstring: User can choose to set this to either a long string (like textarea) or a script.
- stringlist: A list of strings.
- text/string: A short string - like a name.
- longtext/longstring: A longer string (but still one line).
- readonly: A string the author cannot change.
- int: A number


### Example

Here is an example that adds the _Wearables_ tab, and also adds a checkbox to the _Home_ tab.
```
[
  {
    "action":"tab",
    "tabName":"Wearable",
    "displayIf":"o.jsIsWearable", 
    "tabControls":[
      { "name":"wear_layer", "type":"int",   "default":1, "display":"Layer",  
        "tooltip":"Clothing must be assigned to a layer, for example, 1 for underwear, 2 for outer wear, 3 for jewellery, 4 for over coat."
      },
      
      { "name":"slots", "type":"text",   "default":"", "display":"Body slots",  
        "tooltip":"Each body slot this item covers should be listed, separated by semi-colons."
      }
    ]
  },
  { 
    "action":"extend",
    "tabName":"Home",
    "name":"jsIsWearable",
    "type":"flag",
    "default":false,
    "display":"Wearable?",  
    "tooltip":"What it says.",
    "displayIf":"!o.jsIsRoom && !o.jsIsStub && o.jsMobilityType === 'Takeable'"
  }
]
