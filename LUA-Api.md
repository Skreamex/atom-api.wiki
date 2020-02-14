# Namespaces
## **global**
* engineclient() returns **CSource2EngineToClient**

**CSource2EngineToClient** methods:
* ClientCmd( string ) _executes console command_

`client = global.engineclient()`

`client:ClientCmd("say hello")`

## **log**
* Msg( string ) print message to game console

`log.Msg("hello")`

## **dota**

`GetAllTowers(bool enemy)` returns all enemy or ally towers

`GetAllLaneCreeps(bool enemy, otional float range)` returns all enemy or ally _creeps_ within given **range**

`GetAllHeroes(bool enemy, otional float range)` returns all enemy or ally _heroes_ within given **range**

`Action_Hold()` perform hold action

`Action_GoToOrigin( Vector origin )` go to given **origin**

`Action_AttackUnit( int UnitIndex )` attack a unit (hero/creep)

`Action_CastSpellNoTarget( int SpellIndex )` cast spell, i.e. _ShadowRaze_ (hero/creep)

`GetLocalHeroAvgDamage()` returns local hero avarage physical damage

`GetLocalHeroEntity()` returns local hero entity

`GetDOTATime()` returns current time including negative time

`IsPaused()` is game paused?

`GetAbilityByIndex(int index)` returns local hero ability by index ( 0 to 5 )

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