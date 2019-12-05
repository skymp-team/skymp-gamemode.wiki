Gamemode development requires the ability to find and modify/read property values of Actors, ObjectReferences, etc. Unlike Skyrim Papyrus API, SkyMP API allows you to query for game objects.

```js
// Find actor with Name property equals 'Ulfric'
let ulfric = svr.findActor({ name: 'Ulfric' });

// Find actors with Z-position less than 0
// (Pos is Array in format [x, y, z])
let actors = svr.findActors({
  'pos.2': { $greater: 0 } // Valid operators are $greater, $greaterOrEqual, $less, $lessOrEqual, $equal, $notEqual
});

// Multiple conditions mean implicit AND
let actors = svr.findActors({
  'pos.0': { $greater: -1000, $lower: 1000 },
  'pos.1': { $greater: -1000, $lower: 1000 },
  'pos.2': { $greater: 0 }
});

// You can use $or/$and operators in your requests
let actors = svr.findActors({
  $or: [{name: 'Egor'}, {name: 'Igor'}]
});

```