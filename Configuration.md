Each server has a set of configuration options, which are handled in the code by each package's configuration.go. The configuration files use JSON encoding and some examples/base configs be found in archon/config/ in the main repository. The servers will look for config files first in your current working directory when the server is run and then in /usr/local/share/archon.

## Patch Server
Config file patch_config.json expected to be in working directory or /usr/local/share/archon

### Parameters
* **Hostname** (string): Hostname/IP on which to listen (defaults to 127.0.0.1)
* **PatchPort** (string): Port on which the PATCH portion will listen (defaults to 11000)
* **DataPort** (string): Port on which the CHARACTER portion will listen (defaults to 11001)
* **MaxConnections** (int): Maximum number of connections to allow (defaults to 30,000)
* **PatchDir** (string): Full path to the directory containing the patch files
* **WelcomeMessage** (string): Message to be displayed to the user while updating (defaults to "Unconfigured Welcome Message")
* **Logfile** (string): Full path to a log file (defaults to standard out, i.e. console output)
* **LogLevel** (int): [1,4], defaults to 1. The lower the number, the less output from the server
* **DebugMode** (bool): true|false. Enable debugging features, notably verbose packet logging, (defaults to false)

### Patch Files
The server won't start without at least one patch file present in the directory specified by PatchDir. Patch files are simply files from the game client that you wish to be compared every time clients connect, and should include anything that you don't want tampered with.

## Login Server
Config file login_config.json expected to be in working directory or /usr/local/share/archon

### Parameters
* **Hostname** (string): Hostname/IP on which to listen (defaults to 127.0.0.1)
* **LoginPort** (string): Port on which the LOGIN portion will listen (defaults to 12000)
* **CharacterPort** (string): Port on which the CHARACTER portion will listen (defaults to 12001)
* **MaxConnections** (int): Maximum number of connections to allow (defaults to 30,000)
* **ParametersDir** (string): Full path to the directory containing your parameter files (defaults to /usr/local/share/archon/parameters)
* **DBHost** (string): Hostname/IP of database (defaults to 127.0.0.1)
* **DBPort** (string): Port on on DBHost on which to connect
* **DBName** (string): Name of the SQL database that contains all of the tables in archondb.sql
* **DBUsername** (string): Username with which to connect (must have admin privileges on DBName)
* **DBPassword** (string): Password for the account matching DBUsername
* **Logfile** (string): Full path to a log file (defaults to standard out, i.e. console output)
* **LogLevel** (int): [1,4], defaults to 1. The lower the number, the less output from the server.
* **DebugMode** (bool): true|false. Enable debugging features, notably verbose packet logging (defaults to false)

### Parameter Files
In addition to the config file, the login server also requires several parameter files that are sent to the client. All of the expected files are located in the config/parameters directory in the source tree, it's easiest to just copy that folder from there into your configuration directory along with the JSON config files.