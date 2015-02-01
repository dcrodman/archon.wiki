Archon is developed and built using Golang's standard toolchain, which should allow it to be compiled an run anywhere Golang and MySQL can run. See the [architecture page](https://github.com/dcrodman/archon/wiki/Architecture) for details on some of the terminology and reasoning.

### Patch Server
As of 1/31/15, the project only contains the login server, which is under active development. It will eventually contain all four, but until the patch server is developed you'll need to set one up in order for the client to make it to the login server. 

Fortunately, the patch and login servers do not directly communicate and none of the existing implementations (Tethealla, Newserv, or Sylverant) use the credentials sent by the client to log in. That said, you have a choice of server to use - for development, I use my implementation ([Tethealla 2.0](https://github.com/dcrodman/tethealla2.0)) and only build the patch server. Configuration is very similar to archon and the only three dependencies are the first three listed in its README. However you are free to use any other implementation you like.

## Login Server