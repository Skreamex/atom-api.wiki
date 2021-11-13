### Entity adding removing events
* function OnEntityAdd( entity )
* function OnEntityRemove( entity )

### Frame
This callback being called every game frame

Simply add this function to script

`function OnGameFrame() log.Msg("frame") end`

### Events


This callback being raised when game event comes in

Handler accepts [IGameEvent](https://github.com/Skreamex/atom-api/wiki/Classes#igameevent) object

Simply add this function to script

`function OnGameEvent( event ) log.Msg("event : " .. event:GetName() ) end`

### Keys

TODO: add some documentation
