### Constructor: RemoteServer()
Creates an instance of RemoteServer.
```js
let svr = new RemoteServer;
```

### .connect(options)
Starts attempt to connect to the remote SkyMP server.
```js
svr.connect({
  ip: '127.0.0.1', // Server IP
  port: 7108, // Server port for gamemodes
  serverId: 'my_server', // Server ID
  devPassword: 'qwerty', // Server dev password
  frontEnd: {
    'index.html': new Buffer(...)
  }, // Object representing front-end files
})
```

### .kill()
Stops connection to the remote server if connected.
```js
svr.kill();
```

### .create`<Entity Name>`()
Creates an instance of a specified entity.
```js
let actor = await svr.createActor()
  .setPos(4130.0000, 3122.0212, 199.9999)
  .setAngle(0, 0, 180)
  .setCellOrWorld(0x3c)
  .setEnabled(true);
```

### .find`<Entity Name>`() / .find`<Entity Name>`s()
Finds one or multiple instances of the specified entity according to your find filter.
(See also [Find](https://github.com/skymp-team/skymp-gamemode/wiki/Find))
```js
let actor = await svr.findActor({ name: 'Philip' });
let actors = await svr.findActors({ 'pos.2': { $greater: 0 } });
```