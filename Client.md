The `Client` class represents a single connection from a user client. It can be put into a `ClientManager` instance, and is the primary way to send data to and receive data from remote players.

### Instance

##### `new Client(net.Socket socket) -> client`

Create a new client instance. This is almost never necessary to call manually, as the [[Server]] will pass instantiated `Client` instances into its callback when a new user connects.

##### `.send([String command,] Object data)`

Send a command object to the client over the network. If `command` is defined, it will be automatically included in the command object that is sent over the network. Otherwise, you can just pass `.send` a fully constructed command object to send:

```javascript
client.send('message', {content: 'hello world'});
client.send({command: 'message', content: 'hello world'});
```