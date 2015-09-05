The `ClientManager` class is a wrapper for a collection of [[Client]] objects. It manages data coming in from client users, and can broadcast data back out. It is the main method of managing data across clients. Typically, you will want to pass `Client` objects into a `ClientManager` in the [[Server]] connection callback:

```JavaScript
var server = new Server(function(client) {
  gameManager.addClient(client);
});
```

### Instance

##### `new ClientManager() -> ClientManager`

Creates a new client manager and prepares it for receiving clients.

##### `.getClients() -> Array`

Returns an array containing every `Client` instance in this `ClientManager`.

##### `.getClientCount() -> Number`

Returns the number of clients currently in this `ClientManager`.

##### `.set(String key, Mixed value)`

Saves data to this instance to be used later.

##### `.get(String key) -> Mixed`

Returns data saved with `.set()`

##### `.addClient(Client client)`

Adds the given `Client` to this `ClientManager`

##### `.removeClient(Number clientId) -> Client`

Removes the client with the matching `clientId` from this instance and returns the client it removed, or `undefined` if no client was found with the given `clientId`

##### `.broadcast([String command,] Object data)`

Sends the given command to all `Client` objects in this instance. As with [Client.send](https://github.com/twisterghost/patchwire/wiki/Client#sendstring-command-object-data), specifying the `command` string is optional if the `data` object is a fully formed command object.

##### `.handleIncomingCommand(Client client, Object data)`

Runs the command handler for the given command data object with the given `Client` as the sending client. This function is meant for internal use, but could be used manually if you *really* wanted to.

##### `.addCommandListener(String command, Function<Client client, Object data> handler)`

Register a function to run when this instance receives a command object from a `Client`. The function will be passed the client that sent the command, and the command object.

```JavaScript
clientManager.addCommandListener('chat', function(client, data) {
    console.log(client.clientId + ' says: ' + data.message);
});
```

