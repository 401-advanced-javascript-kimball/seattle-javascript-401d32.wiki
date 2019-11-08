# Socket.io Namespaces and Rooms

## Rooms and Namespaces

### Namespces

From (https://socket.io/docs/rooms-and-namespaces/#Namespaces):

Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

### Rooms

From (https://socket.io/docs/rooms-and-namespaces/#Rooms):

Within each namespace, you can also define arbitrary channels that sockets can join and leave.

Joining and leaving
You can call join to subscribe the socket to a given channel:

```js
io.on('connection', function(socket){
  socket.join('some room');
});
```

And then simply use to or in (they are the same) when broadcasting or emitting:

```js
io.to('some room').emit('some event');
```

To leave a channel you call leave in the same fashion as join.


## Remote Connections

## Bookmark

* [Socket.io Emit Cheatsheet](https://socket.io/docs/emit-cheatsheet/)

From https://socket.io/docs/emit-cheatsheet/ :


```js
io.on('connect', onConnect);

function onConnect(socket){

  // sending to the client
  socket.emit('hello', 'can you hear me?', 1, 2, 'abc');

  // sending to all clients except sender
  socket.broadcast.emit('broadcast', 'hello friends!');

  // sending to all clients in 'game' room except sender
  socket.to('game').emit('nice game', "let's play a game");

  // sending to all clients in 'game1' and/or in 'game2' room, except sender
  socket.to('game1').to('game2').emit('nice game', "let's play a game (too)");

  // sending to all clients in 'game' room, including sender
  io.in('game').emit('big-announcement', 'the game will start soon');

  // sending to all clients in namespace 'myNamespace', including sender
  io.of('myNamespace').emit('bigger-announcement', 'the tournament will start soon');

  // sending to a specific room in a specific namespace, including sender
  io.of('myNamespace').to('room').emit('event', 'message');

  // sending to individual socketid (private message)
  io.to(`${socketId}`).emit('hey', 'I just met you');

  // WARNING: `socket.to(socket.id).emit()` will NOT work, as it will send to everyone in the room
  // named `socket.id` but the sender. Please use the classic `socket.emit()` instead.

  // sending with acknowledgement
  socket.emit('question', 'do you think so?', function (answer) {});

  // sending without compression
  socket.compress(false).emit('uncompressed', "that's rough");

  // sending a message that might be dropped if the client is not ready to receive messages
  socket.volatile.emit('maybe', 'do you really need it?');

  // specifying whether the data to send has binary data
  socket.binary(false).emit('what', 'I have no binaries!');

  // sending to all clients on this node (when using multiple nodes)
  io.local.emit('hi', 'my lovely babies');

  // sending to all connected clients
  io.emit('an event sent to all connected clients');

};
```

**Note:** The following events are reserved and should not be used as event names by your application:

* error
* connect
* disconnect
* disconnecting
* newListener
* removeListener
* ping
* pong