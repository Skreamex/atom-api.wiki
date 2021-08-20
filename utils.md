# Methods
## Vector ScreenPosition( Vector origin ) - world to screen
* origin - entity position or world position ( Vector(1,1,1) )
* returns Vector3 
### out.X = x pos
### out.Y = y pos
### **out.Z: if > 0 then object is in screen rect, if < 0 then object out of screen rect**

`local w2s = utils.ScreenPosition( entity:GetOrigin() )`

`if w2s.Z > 0 then DrawStuff(...) end`
***

## Vector CalcAngle( Vector source, Vector destination) - calculate angles between two vectors
* source - start point
* destination - end point
* return value is angle ( type = Vector )

## Vector ScreenToWorld() - returns world position of current 2d cursor position 