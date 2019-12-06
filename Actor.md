Actor is player character or NPC. Extends Entity.

Available properties:
* `pos` - Position in [x,y,z] format.
* `angle` - Rotation in [x,y,z] format.
* `look` - Structure representing actors' appearance.
```js
await actor.setLook({
  race: 'Nord',
  sex: 'Male',
  weight: 0, // Muscles, from 0 to 10
  skinColor: [0, 0, 0], // RGB
  hairColor: [0, 0, 0], // RGB
  headparts: [], // FormIDs
  headTextureSet: 0, // FormID or 0
  options: [],
  presets: [],
  tints: [{
    textureId: 1, // From 0 to 255
    color: [0, 0, 0], // RGB
    alpha: 0.5, // From 0.0 to 1.0
    type: 1, // UInt32
  }]
});
```

* `movementFlags` - Actor's movement flags (sprinting, sneaking, etc). Integer.
```c++
enum {
	Walking = 1 << 0,
	Running = 1 << 1,
	// Standing is when !Walking && !Running
	// Sprinting is whan Walking && Running

	WeapDrawn = 1 << 2,
	Blocking = 1 << 3,
	Sneaking = 1 << 4,
	Dead = 1 << 5
};
```

* `headDirection` - Angle of the head. Float.
* `verticalAngle` - Vertical angle of player's camera/attack direction. Float.
* `cellOrWorld` - FormID of interior Cell of Worldspace. Unsigned (FormID).
* `isEnabled` - Boolean.
* `storage` - Object.

