

# Callbacks
### Think
This callback being called every game tick

`function think() log.Msg("tick") end`

`ref = callbacks.AddThink( think )`
### Events
`ref = callbacks.AddEvent( handler )`

### Keys

`function handler( key ) end`

`keys.AddKeyUp( handler )`

### keys