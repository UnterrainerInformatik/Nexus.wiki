### Functions

* User Authentication
* Stats & Achievements
* Leaderboards
* Matchmaking
* Peer-to-Peer Networking
* Cloud Storage



### Client

A client needs a server at least to establish connections to peers (if you're building a peer2peer game).

The server may be our own nexus-server or Steamworks itself.

Once connected to a server the client may use all the available commands and processes to choose a peer as the server and connect all the other peers to it, or to start a game if the server is a custom (extended by the game-developer) server operated by the game developer. In the last case the developer would follow a strict game-server - client pattern which is preferred in terms of anti-cheating, but would have to provide the server-logic and the server himself.

**Fat** points will work even if no client has logged in yet.

- Initial connection
  - **Connect to a server using a game-key**
  - **Check if the client is (still) connected to a server**
- User management
  - **Log in with a specific user**
  - Log out the current user


- Send packets containing data
  - TCP (you would actually never use that outside of the lobby)
  - UDP (unreliable)
    - Used for video, audio or volatile stats
  - UDP with flow control (reliable)
    - Used for everything else
- Receive packets from the server or other peers
  - Allow the programmer to tap into that process using delegates or something else



### Server

**Fat** points are administrative processes.

- Client authentication
  - **Create, delete user and modify properties of existing user**
  - Ping-service for games even without logged in user
  - Check login from a client with user credentials
- Lobbies (chat-rooms)
  - Enter, exit, create room
  - Send message, send whisper
  - Kick user
  - Search room
- Friends / Friend-Lists
  - Add, remove user as friend
- NAT punch-through (for Peer2Peer communication)
- Most of the client-capabilities when it comes to sending and receiving packages via TCP and UDP
  - Allow the programmer to tap into that process using delegates or something else