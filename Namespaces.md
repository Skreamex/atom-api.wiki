

## **log**
* Msg( string ) print message to game console

`log.Msg("hello")`

## **dota**

`dota.ExecuteCommand(string command)` execute client command

`GetAllTowers(bool enemy)` returns all enemy or ally towers

`GetAllIllusions()` returns all illusions (enemy & ally)

`GetAllLaneCreeps(bool enemy, otional float range)` returns all enemy or ally _creeps_ within given **range**

`GetAllHeroes(bool enemy, otional float range)` returns all enemy or ally _heroes_ within given **range**

`Action_Hold()` perform hold action

`Action_GoToOrigin( Vector origin )` go to given **origin**

`Action_AttackUnit( int UnitIndex )` attack a unit (hero/creep)

`CastSpellNoTarget( int SpellIndex, CEntity * caster )` cast spell, i.e. _ShadowRaze_ (hero/creep)

`GetLocalHeroAvgDamage()` returns local hero avarage physical damage

`GetLocalHeroEntity()` returns local hero entity

`GetDOTATime()` returns current time including negative time

`IsPaused()` is game paused?
