After following these instructions, you'll want to head over to the [Configuration page](https://github.com/dcrodman/archon/wiki/Configuration) for details on what to set up.

#### Prerequisites
***
In order to install and run Archon, you need to have Go and MongoDB installed:
* https://golang.org/doc/install
* https://docs.mongodb.com/manual/installation/

#### Setting up the database
***

Archon is built to use a MongDB database for all of its storage needs. After installing MongoDB (see the Prerequisites section above), all you need to do is create a database for archon along with a user that has permissions to access all collections. For example:

	> use archondb
	> db.createUser({
		"user":"archonadmin",
		"pwd":"psoadminpassword",
		"roles":["readWrite"]
	});

Note that whatever values you use for "user" and "pwd" must match the corresponding configuration values for the DB user and password in the configuration file.

#### Server Binaries
***

Go requires you to set you [GOPATH environment variable](http://golang.org/doc/code.html) in order to invoke *go build* or *go run*, so these instructions include one way of setting it but you're free to handle it however you like. To compile the project:

    # Assuming you have a GOPATH set up
    go get github.com/dcrodman/archon.git
    cd $GOPATH/github.com/dcrodman/archon
    go install

At the time of writing, archon compiles to a single binary. This may change at some point and if I forget to update this then please remind me.

#### Deployment
***
When Archon starts up, it will look for its configuration file in the same directory. If it doesn't find it there, it falls back to looking for it in the following directory:
    
    /usr/local/etc/archon

It doesn't particularly matter where your executable lives (your $GOPATH/bin is probably the easiest) so long as you put all of your configuration in that directory. Configuration files that should be sensible defaults can be found in the _setup/_ directory of the project's source.

An example setup on a Linux machine:

    /home/dcrodman/godev/bin/
            archon
    /usr/local/etc/archon/
        patches/
            PsoBB.exe
            ...whatever other files...
        parameters/
            ...contents of config/parameters in src...
        server_config.json
        ...other server binaries/json...

#### RSA Keys
***
TODO

#### Patch Client
***
TODO

#### Deploying Standalone Ships
***
TODO