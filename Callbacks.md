### Think
This callback being called every game tick

`function think() log.Msg("tick") end`

`ref = callbacks.AddThink( think )`
### Events
`ref = callbacks.AddEvent( handler )`

This callback raised when game event comes in

Handler accepts **IGameEvent** object

`function event_handler( event ) log.Msg( event:GetName() )  end`

### Keys

`function handler( key ) end`

`keys.AddKeyUp( handler )`

### keys