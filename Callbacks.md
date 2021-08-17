### Frame
This callback being called every game frame

Simply add this function to script

`function OnGameFrame() log.Msg("frame") end`

### Events


This callback being raised when game event comes in

Handler accepts **IGameEvent** object

Simply add this function to script

`function OnGameEvent( event ) log.Msg("event : " .. event:GetName() ) end`

### Keys

TODO: add some documentation
