The Phantasy Star Online Blue Burst client connects to four logically distinct servers via encrypted TCP connection. Data and commands are exchanged in the form of binary packets according to a proprietary protocol that Sega designed for the game. I don't yet have any public documentation of the packet interactions, but the packet structures themselves can be gleaned by looking at the code or by using the godoc tool; all packets have a brief docstring and are exported in the package.

### Patch Server
This one is responsible for updating the PSOBB client and keeping the client files in sync with what the server expects them to be. It consists of two sub-servers (running on separate ports), referred to as PATCH and DATA. The first doesn't really do much, but DATA is responsible for handling the file verification and update.

It basically works by reading files present in some designed patches directory and computing various properties (chiefly the filename, size, checksum). When a client connects, the patch server walks them through their installation directory and requests info about the files corresponding to those in the patches directory. The client responds with a checksum, file size, and index for each file that can then be compared against what the server says they should be. If there are any inconsistencies, the server will send the file data and the client will replace their local copy with what the server sends. Clients aren't able to connect without passing this verification, so it's a reasonable way of preventing files from being tampered with.

### Login Server
This server's primary responsibility is to handle authentication, character selection, and creation. This portion is also composed of two parts: LOGIN and CHARACTER. LOGIN is solely responsible for the account verification (username, password, account status, etc.) and clients are either sent along to the CHARACTER portion or bounced back for one of several reasons. Access to a running MySQL instance is required here since all of the character stuff requires database access. 

CHARACTER is the interesting part and, as one might expect, does all of the character handling. Glazing over some (well, most) of the details here, it will handle sending out the client's options/keyboard configuration and "preview" packets of each character. These consist of things like the level, playtime, aesthetics, and so on that are shown in the initial login screen. This is also where you use the creation menu to create new characters, the dressing room to edit their appearance, and the recreate option to start over. Newly created characters will have their base inventory and stats created before being sent along to the Shipgate.

### Shipgate Server
TODO

### Ship Server
TODO

### Code Architecture
Each server generally adheres to the same pattern. To start, there's an immutable, singleton configuration module for handling whatever settings each server supports. They define a configuration struct (intended to be accessed via GetConfig()), and a few methods on that struct responsible for parsing the JSON config file and getting/setting a few attributes. The main entry point in each is StartServer() in _server.go_, which makes all of the necessary initialization calls and then starts kicking off goroutines. 
TODO