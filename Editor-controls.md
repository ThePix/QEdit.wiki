The controls displayed under each tab are determined by the `controls` attribute, in app.jsx (around line 200). This is an array, with each element corresponding to a tab, and consisting of a dictionary. The dictionary has three entries,  tabName, tabControls and displayIf. The tabName value is the string used to name the name. The tabControls value is an array of controls to display, and is discussed later. The displayIf value is optional, and if present is a function that returns `true` if the tab should be displayed for this object.

### Tab controls

Each tab control is a dictionary in the tabControls array. It has a number of attributes.

attribute|type|optional|comment
---|---|---|---
name|string|n|The name of the attribute on the object that this will set.
type|string|n|The type of control (text field, checkbox, etc.).
default|any|n|A default value for the attribute.
display|string|n|How the attribute control is named for users.
tooltip|string|y|Text that appears if the user hovers over the control, giving information about what it is.
displayIf|function|y|The control will only display if this function evaluates to true for this object.
options|string array|y|The options available for a select control.

The type can be:

- select: A dropdown list, using the options attribute to populate it.
- objects: A dropdown list, using the objects in the game to populate it. 
- flag: A checkbox.
- todolist: Used only for conversion notes; the only interaction is to delete the whole list.
- textarea: A large area for long text.
- title: A title (no interaction, just displayed).
- scriptstring: User can choose to set this to either a long string (like textarea) or a script.
- stringlist: A list of strings.
- text: A short string - like a name.