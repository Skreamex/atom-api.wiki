## CSource2EngineToClient
### methods
* ClientCmd( string ) _executes console command_

`client = global.engineclient()`

`client:ClientCmd("say hello")`

## Vector
### methods
* Length() _vector length_
* DistanceTo( Vector3 to ) _distance to give vector_
* LengthSqr() _squared length_
* IsValid() _same as **IsZero()**_
* IsZero() _0 0 0 ?_
* Mul( float F ) _Multiply by F_
* Div( float F ) _Divide by F_
### Members
* X
* Y
* Z

## IGameEvent
### methods
* GetName()
* GetString( keyName )
* GetInt( keyName )
* GetBool( keyName )
* GetFloat( keyName )

## CEntity
### methods
* Vector GetOrigin()
* Vector GetRotation()
* bool IsTower()
* bool IsIllusion()
* int Index()
* int GetHealth()
* int GetMaxHealth()
* float GetMana()
* float GetMaxMana()
* bool IsFacingMe(float tolerance)
* int GetTeam()
* bool HasModifier( string buffName )
* void SetColor( Color clr )
* [CAbility](sex.com) GetAbility( int Slot )

`local ability = enemy:GetAbility( 0 ) `

## CDotaAbility !!! Only for local player !!!
### methods
* GetDamage()
* GetLevel()
* IsTower()
* IsReady()
* GetIndex()
* IsCasting()
