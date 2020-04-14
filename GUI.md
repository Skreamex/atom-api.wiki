# namespace GUI ("gui")
## Methods
## **CreateCheckbox(path, caption)**
* path - where to create control 
* caption - text to display

` gui.CreateCheckbox({"hero", "Techies"}, "Use Force Staff")`

## CreateSlider( path, caption, min, max, value)
* path - where to create control 
* caption - text to display
* min - minimal value
* max - maximal value
* value - default set value (once)

`local slider = gui.CreateSlider({"hero", "Techies"}, "Mana Threshold", 0, 100, 0)`

# Classes
## **CCheckBox**
### Methods
* bool Get() - returns value
* void Set( bool value ) - set value