### Think
This callback being called every game tick
Argument #1: engine renderer

`function think(renderer) log.Msg("tick") end`

`ref = callbacks.AddThink( think )`
### Events
`ref = callbacks.AddEvent( handler )`

This callback raised when game event comes in

Handler accepts **IGameEvent** object

`function event_handler( event ) log.Msg( event:GetName() )  end`

### Keys

`function up_handler( key ) end`

`function down_handler( key ) end`

`keys.AddKeyUp( up_handler )`

`keys.AddKeyDown( down_handler )`
