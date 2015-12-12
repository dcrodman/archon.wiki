Each server has a set of configuration options, which are read, parsed and stored in config.go. The configuration files use JSON encoding and some examples/base configs be found in _archon/config/_ in the main repository. The servers will look for config files first in your current working directory when the server is run and then in _/usr/local/share/archon_. Copying the contents of _config/_ from your clone into that directory is a good starting point since it will give you the expected format and all of the other stuff will already be in the correct place.

The main config file should be named server_config.json and is expected to be in one of the two aforementioned directories.

##### Parameters
* **Hostname** (string): Hostname/IP on which to listen (defaults to 127.0.0.1)
* **PatchPort** (string): Port on which the PATCH portion will listen (defaults to 11000)
* **DataPort** (string): Port on which the CHARACTER portion will listen (defaults to 11001)
* **LoginPort** (string): Port on which the LOGIN portion will listen (defaults to 12000)
* **CharacterPort** (string): Port on which the CHARACTER portion will listen (defaults to 12001)
* **ShipgatePort** (string): Port on which the SHIPGATE portion will listen (defaults to 13000)
* **WebPort (string)**: Port on which a web server will be listening for requests (defaults to 14000)
    - /list returns a JSON list of connected ships
* **ShipPort** (string): Port on which the SHIP portion will listen (defaults to 15000)
* **NumBlocks** (int): Number of block servers to open for the ship
* **MaxConnections** (int): Maximum number of connections to allow (defaults to 30,000)
* **WelcomeMessage** (string): Message to be displayed to the user while updating (defaults to "Unconfigured Welcome Message")
* **ScrollMessage** (string): Scrolling welcome message to display to the user on the ship selection screen (defaults to "Add a welcome message..,", so you should probably set this)
* **PatchDir** (string): Full (or relative to the current directory) path to the directory containing the patch files
* **ParametersDir** (string): Full (or relative to the current directory) path to the directory containing your parameter files (defaults to /usr/local/share/archon/parameters)
* **DBHost** (string): Hostname/IP of database (defaults to 127.0.0.1)
* **DBPort** (string): Port on on DBHost on which to connect
* **DBName** (string): Name of the SQL database that contains all of the tables in archondb.sql
* **DBUsername** (string): Username with which to connect (must have admin privileges on DBName)
* **DBPassword** (string): Password for the account matching DBUsername
* **Logfile** (string): Full path to a log file (defaults to standard out, i.e. console output)
* **LogLevel** (string): [panic|fatal|error|warn|info|debug] (defaults to warn). Sets the verbosity of the logger
* **DebugMode** (bool): true|false. Enable debugging features, notably verbose packet logging (defaults to false)
* **ShipName** (string): Name of the ship displayed to connected clients

##### Patch Files
The server won't start without at least one patch file present in the directory specified by PatchDir. Patch files are simply files from the game client that you wish to be compared every time clients connect, and should include anything that you don't want tampered with. The directory structure inside the patches folder must match that of the client's installation directory. E.g., to have the server check _data/BattleParamEntry_ep4.dat_ you'd copy that file into _patches/data/BattleParamEntry_ep4.dat_.

##### Parameter Files
The login server requires several parameter files that are sent to the client. All of the expected files are located in the config/parameters directory in the source tree, it's easiest to just copy that folder from there into your configuration directory along with the JSON config files. For example, you might put it in /usr/local/share/archon/parameters.