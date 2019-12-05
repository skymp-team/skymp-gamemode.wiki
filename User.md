All methods of `User` return promises or promise-like objects. It's recommended to use them with `await` keyword:
```js
await someUser.getActor();
```

### Property: 'id'
String property representing the unique id of the `User`.
```js
console.log(user.id); // no await
```

### .getActor()
Returns attached `Actor` or `null`.
```js
let actor = await user.getActor();
if (actor) {
  await actor.disable();
  await user.setActor(null);
}
```

### .setActor(actor)
Changes the `Actor` controlled by this user.
* `actor` - An instance of `Actor` or `null` (Null value forces Skyrim to exit to the main menu).
```js
if (someCondition) {
  await user.setActor(someActor);
}
else {
  await user.setActor(null);
}
```

### .sendCustomPacket(data)
Sends a custom packet to this user.
* `data` - A serializable object with the information you want to be sent to the client.
```js
// Frontend JS code has access to passed data
await user.sendCustomPacket({ msg: 'Hello' });
```