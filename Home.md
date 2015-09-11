Patchwire exposes three main classes: [[Server]], [[Client]], and [[ClientManager]].

```JavaScript
var Server = require('patchwire').Server;
var Client = require('patchwire').Client;
var ClientManager = require('patchwire').ClientManager;
```

A **Server** accepts incoming connections, turns them into `Client`s and puts them into a `ClientManager`

A **Client** sends and receives [[commands|Commands]] to and from the client application

A **ClientManager** contains, organizes and synchronizes `Client` objects

## Class Documentation

* [[Server]]
* [[ClientManager]]
* [[Client]]

## Concepts & Systems

* [[Tick Mode]]
* [[Commands]]

## Client Information

*Coming soon*