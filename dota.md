

## **log**
* Msg( string ) print message to game console

`log.Msg("hello")`

# namespace dota

`void ExecuteCommand(string command)` execute client command

`LuaArray GetAllTowers(bool enemy)` returns all enemy or ally towers

`LuaArray GetAllIllusions()` returns all illusions (enemy & ally)

`LuaArray GetAllLaneCreeps(bool enemy, otional float range)` returns all enemy or ally _creeps_ within given **range**

`LuaArray GetAllHeroes(bool enemy, otional float range)` returns all enemy or ally _heroes_ within given **range**

`void Action_Hold()` perform hold action

`void Action_GoToOrigin( Vector origin )` go to given **origin**

`void Action_AttackUnit( int UnitIndex )` attack a unit (hero/creep)

`void CastSpellNoTarget( int SpellIndex, CEntity * caster )` cast spell, i.e. _ShadowRaze_ (hero/creep)

`GetLocalHeroAvgDamage()` returns local hero avarage physical damage

`GetLocalHeroEntity()` returns local hero entity

`float GetDOTATime()` returns current time including negative time

`float GetGameTime()` returns current game time for out purposes (check byffs, cd, etc)

`bool IsPaused()` is game paused?

`GetEntity( int index )` returns entity by give index