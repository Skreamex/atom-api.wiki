# namespace GUI ("gui")
## Methods
## **CreateCheckbox( path, caption )**
* path - where to create control 
* caption - text to display

` gui.CreateCheckbox({"hero", "Techies"}, "Use Force Staff")`

## CreateSlider( string[] path, string caption, float min, float max, float value )
* path - where to create control 
* caption - text to display
* min - minimal value
* max - maximal value
* value - default set value (once)   


## CreateIntSlider( string[] path, string caption, int min, int max, int value )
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
* void Set( int value ) - set item index value ( from 0 to items.count - 1 )

# Callbacks
## OnCheckboxChanged(CCheckBox cb, bool old_value, bool new_value)
## OnSliderChanged(CSlider slider, float old_value, float new_value)
## OnIntSliderChanged(CIntSlider slider, int old_value, int new_value)
## OnListChanged(CDropdownList list, int new_value)

### Usage
# Simply add functions with same names