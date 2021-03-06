To create a client, just instantiate a client object:

`new Client(PacketHandler packetHandler, String ip, int port)`

The ip field is optional and defaults to 127.0.0.1

`Client` extends `Connection`, so use the same methods as `ServerConnection` to send messages.

To set a timeout on packet replies, modify the static `timeout` variable:

`Client.timeout = 5000` for a 5 second timeout