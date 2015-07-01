Archon is developed and built using Golang's standard toolchain, which should allow it to be compiled an run anywhere Golang and MySQL can run. See the [Architecture page](https://github.com/dcrodman/archon/wiki/Architecture) for details on some of the terminology and reasoning.

After following these instructions, you'll want to head over to the [Configuration page](https://github.com/dcrodman/archon/wiki/Configuration) for details on what to set up.

#### Database
***

Archon is built to use a MySQL database and the SQL to create all of the tables can be found in archon/database/archondb.sql. Some of the configuration files (see Configuration wiki page) require database connection information and the user will need a bunch of permissions on the database you create, so it's easiest to just grant it all permissions on the db you're using. For the sake of your database security, please don't use the root user.

Example:

    mysql -u root -p
    mysql> create database archondb;
    mysql> create user 'archonadmin'@'%' identified by 'password';
    mysql> grant all on archondb.* to 'archonadmin';
    mysql> source /path/to/archon/database/archondb.sql

#### Server Binaries
***

Go requires you to set you [GOPATH environment variable](http://golang.org/doc/code.html) in order to invoke *go build* or *go run*, so these instructions include one way of setting it but you're free to handle it however you like. To compile the project:

    git clone --recursive git@github.com:dcrodman/archon.git # if you don't already have the code
    mkdir pkg bin
    export GOPATH=$(pwd) # this works on *nix, Windows version will vary
    go install patch_server login_server shipgate_server ship_server

Your directory structure should now look something like this (your build directory in pkg may be different):

    bin/
        patch_server
        login_server
        ship_server
        shipgate_server
    pkg/
        darwin_amd64/
            go-sql-driver/
            libarchon/
            patch_server/
            login_server/
    src/
        go-sql-driver/
        libarchon/
        patch_server/
        login_server/
        ship_server/
        shipgate_server/

#### Deployment
***

You have a couple of options for running the servers. Most people will probably want to be able to move the binaries into a different directory for various reasons (to keep everything contained with the configuration files, for instance). If you've run the _go install_ commands above, you should be able to move the executables anywhere on your system and run them. Side note: any of the servers that require database access will refuse to start up if they fail to connect to a MySQL instance with the parameters in their configuration files.

If you want the latest and greatest without much effort, then from inside your Archon checkout: 

    go install servername
    ./bin/servername

In order to run a particular server. When you want to make sure you've updated, do a _git pull_, stop the server, and repeat those steps. You can also use _go run src/servername/main.go_ to start a server.

A production setup might look something like this on a Linux machine:

    /home/username/archon
        patches/
            PsoBB.exe
            ...whatever other files...
        parameters/
            ...contents of config/parameters in src...
        login_config.json
        login_server.bin
        patch_config.json
        patch_server.bin
        ...other server binaries/json...
        
Or if you took the second approach and wanted to _go run src/servername/main.go_:

    /usr/local/share/archon
        patches/
            PsoBB.exe
            ...whatever other files...
        parameters/
            ...contents of config/parameters in src...
        keys/
            ...RSA key files you've generated (see below)...
        login_config.json
        patch_config.json

    /home/username/archon   (or wherever you did your git clone)
        ...same source tree as above... 

#### RSA Keys
***
TODO

#### Patch Client
***
TODO

#### Deploying Standalone Ships
***
TODO