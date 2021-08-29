# namespace particle
## Methods
### CreateParticle( path, entity, controlIndex)
* path - string
* entity - attach to
* controlIndex - how should attach it (see ParticleAttachment_t)
* return value is particle index (int)

`local part = particle.CreateParticle("particles/items_fx/aura_shivas_ring.vpcf", dota.GetLocalHeroEntity(), 5)`

### SetParticleControl( int particleIndex, ParticleAttachment_t particleAttach, Vector point )
* particleIndex - particle index
* particleAttach - where to attach
* point - point to attach ( depends on attach type ) 


### Destroy ( index )
* index - particle index

`particle.Destroy(part)`

### enum ParticleAttachment_t

*	PATTACH_INVALID = 0xFFFFFFFF,
*	PATTACH_ABSORIGIN = 0x00000000,
*	PATTACH_ABSORIGIN_FOLLOW = 0x00000001,
*	PATTACH_CUSTOMORIGIN = 0x00000002,
*	PATTACH_CUSTOMORIGIN_FOLLOW = 0x00000003,
*	PATTACH_POINT = 0x00000004,
*	PATTACH_POINT_FOLLOW = 0x00000005,
*	PATTACH_EYES_FOLLOW = 0x00000006,
*	PATTACH_OVERHEAD_FOLLOW = 0x00000007,
*	PATTACH_WORLDORIGIN = 0x00000008,
*	PATTACH_ROOTBONE_FOLLOW = 0x00000009,
*	PATTACH_RENDERORIGIN_FOLLOW = 0x0000000A,
*	PATTACH_MAIN_VIEW = 0x0000000B,
*	PATTACH_WATERWAKE = 0x0000000C,
*	PATTACH_CENTER_FOLLOW = 0x0000000D,
*	PATTACH_CUSTOM_GAME_STATE_1 = 0x0000000E,
*	MAX_PATTACH_TYPES = 0x0000000F,