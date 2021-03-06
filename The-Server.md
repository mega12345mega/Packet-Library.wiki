To create a server, just instantiate a server object:

`new Server(ConnectHandler connectHandler, PacketHandler packetHandler, int port)`

`Server` extends `Connection`, so use the same methods as `Connection` to send messages.

To set a timeout on packet replies, modify the static timeout variable:

`Server.timeout = 5000` for a 5 second timeout