Archon is developed and built using Golang's standard toolchain, which should allow it to be compiled an run anywhere Golang and MySQL can run. See the [Architecture page](https://github.com/dcrodman/archon/wiki/Architecture) for details on some of the terminology and reasoning.

After following these instructions, you'll want to head over to the [Configuration page](https://github.com/dcrodman/archon/wiki/Configuration) for details on what to set up.

### Database
Archon is built to use a MySQL database and the SQL to create all of the tables can be found in archon/database/archondb.sql. The configuration files (see Configuration wiki page) require database connection information and the user will need a bunch of permissions on the database you create, so it's easiest to just grant all permissions on the db to whatever use it. For the sake of your database security, please don't use the root user.

### Patch Server
As of 1/31/15, the project only contains the login server, which is under active development. It will eventually contain all four, but until the patch server is developed you'll need to set one up in order for the client to make it to the login server. 

Fortunately, the patch and login servers do not directly communicate and none of the existing implementations (Tethealla, Newserv, or Sylverant) use the credentials sent by the client to log in. That said, you have a choice of server to use - for development, I use my implementation ([Tethealla 2.0](https://github.com/dcrodman/tethealla2.0)) and only build the patch server. Configuration is very similar to archon and the only three dependencies are the first three listed in its README. However you are free to use any other implementation you like.

### Login Server
Go requires you to set you [GOPATH environment variable](http://golang.org/doc/code.html) in order to invoke *go build* or *go run*, so these instructions include one way setting it but leave you free to hand it however you like. To compile the login server:

    git clone --recursive git@github.com:dcrodman/archon.git # if you don't already have the code
    mkdir pkg bin
    export GOPATH=$(pwd)
    go install login_server

Your directory structure should now look something like this (your build directory in pkg may be different):

    bin/
        login_server
    pkg/
        darwin_amd64/
            github.com/
            libarchon/
            login_server/
    src/
        libarchon/
        login_server/

To run the server, run *./bin/login_server*.