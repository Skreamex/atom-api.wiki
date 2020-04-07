# namespace utils
## Methods
### Vector ScreenPosition( Vector origin ) - world to screen
* origin - entity position or world position ( Vector(1,1,1) )
* return value is 2d screen coords

`local w2s = utils.ScreenPosition( entity:GetOrigin() )`

### Vector CalcAngle( Vector source, Vector destination) - calculate angles between two vectors
* source - start point
* destination - end point
* return value is angle ( type = Vector )

### Vector ScreenToWorld()
* TODO