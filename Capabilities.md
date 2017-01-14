# Capabilities



### Client

- Initial Connection
  - Connect to a server using a game-key
  - ​


- Send packets containing data
- TCP (you would actually never use that)
- UDP
- UDP with flow control (reliable)
- Receive packets and allow the programmer to tap into that process (delegates or something else)

### Server

- Listen for new connections
- Authentication (add, delete, modify)
- Lobby (enter, exit, create room, message, whisper, kick, search)
- Friends (add, remove)
- NAT punch-through (for Peer2Peer communication)
- Most of the client-capabilities