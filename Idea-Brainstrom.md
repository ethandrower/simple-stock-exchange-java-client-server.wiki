Let's use this wiki page to discuss potential ideas for the final project.

The current working idea, is to build a trading exchange application.  A server will accept client connections.  the clients can send messages to the server.

Messages clients can send:
Connect
New order (order will be one of several order types)
Cancel Order 

Request market data (book update) - not sure if we want to have the clients 'pull' market data, or if we can write it in the real world model (exchange server pushes market data to accepting clients) That might require multiple sockets then (one for market data one for sending orders)

Server:
Server listens for clients to connect and allows them.
Server listens for orders from client
Server sends market data to clients
Server sends order status (fills) to clients

