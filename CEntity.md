### methods

* CEntity GetOwner() - returns entity owner


* float GetMagicalArmorValue()
### returns float value from 0 to 1, including all buffs and debuffs

## Entity states
* bool IsMoving()
* bool IsAttackImmune()
* bool IsMagicImmune()
* bool IsInvulnerable()
* bool IsMuted()
* bool IsRooted()
* bool IsSelectable()
* bool IsSilenced()
* bool IsStunned()
* bool IsHexed()
* bool IsDisarmed()
* bool HasScepter()

* ## int GetModifiersCount()
### returns number of buffs on current entity
* ## [CDOTA_Modifier](https://github.com/Skreamex/atom-api/wiki/CDOTA_Modifier) GetModifier(int index)
### return buff at _index_

* ## [CDOTA_Modifier](https://github.com/Skreamex/atom-api/wiki/CDOTA_Modifier) GetModifierByName(string name)
### returns buff by name if exists, otherwise _nil_

* ## string GetName()
### returns entity name i.e **npc_dota_hero_nevermore**
* ## bool IsVisible()
### returns if entity in fog of war or not
***
* ## Vector GetOrigin()
* ## Vector GetRotation()
* ## bool IsTower()
* ## bool IsIllusion()
* ## int Index()
* ## int GetHealth()
* ## int GetMaxHealth()
* ## float GetMana()
* ## float GetMaxMana()
* ## bool IsFacingMe(float tolerance)
* ## int GetTeam()
* ## bool HasModifier( string buffName )
* ## void SetColor( Color clr )
* ## [CAbility](https://github.com/Skreamex/atom-api/wiki/CAbility) GetAbility( int Slot )

`local ability = enemy:GetAbility( 0 ) `

* ## bool IsHero()
* ## bool IsTower()

