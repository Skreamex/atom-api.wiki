# namespace GUI ("gui")
## Methods
## **CreateCheckbox( path, caption )**
* path - where to create control 
* caption - text to display

` gui.CreateCheckbox({"hero", "Techies"}, "Use Force Staff")`

## CreateSlider( path, caption, min, max, value )
* path - where to create control 
* caption - text to display
* min - minimal value
* max - maximal value
* value - default set value (once)   


`local slider = gui.CreateSlider({"hero", "Techies"}, "Mana Threshold", 0, 100, 0)`

## CreateList( path, caption, item_array )
* path - where to create control 
* caption - text to display
* item_array - array of strings 

`local option2 = gui.CreateList({ "hero", "Techies" }, "test array", {"1", "2", "3", "4"})`

# Classes
## **CCheckBox**
### Methods
* bool Get() - returns value
* void Set( bool value ) - set value

## **CList**
### Methods
* int Get() - returns value
* void Set( int value ) - set value

# Callbacks
## AddOnCheckboxChanged(CCheckBox caller, bool old_value, bool new_value)
* caller - checkbox that raised event
* old_value - previous value
* new_value - new value (current)
### Usage
`cb2 = gui.AddOnCheckboxChanged(on_cb_changed)`

`local option = gui.CreateCheckbox({ "hero", "Techies" }, "techies + test debug")`

`function on_cb_changed(checkbox, old, new)`
`	if checkbox == option then`
`		log.Msg(tostring(old) .. " " .. tostring(new))`
`	end`
`end`