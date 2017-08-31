Each server has a set of configuration options, which are read, parsed and stored in config.go. The configuration files use YAML encoding and a base configuration file can be found in _archon/setup/config.yaml_. The servers will look for the base config file first in your current working directory and then in the following directory (not configurable):

    /usr/local/etc/archon

Copying the contents of _archon/config/_ from your clone into that directory is a good starting point since it will give you the expected format and all of the other stuff will already be in the correct place.

##### Patch Files
The server won't start without at least one patch file present in the directory specified by PatchDir. Patch files are simply files from the game client that you wish to be compared every time clients connect, and should include anything that you don't want tampered with. The directory structure inside the patches folder must match that of the client's installation directory. E.g., to have the server check _data/BattleParamEntry_ep4.dat_ you'd copy that file into _patches/data/BattleParamEntry_ep4.dat_.

##### Parameter Files
The login server requires several parameter files that are sent to the client. All of the expected files are located in the config/parameters directory in the source tree, it's easiest to just copy that folder from there into your configuration directory along with the JSON config files. For example, you might put it in /usr/local/share/archon/parameters.