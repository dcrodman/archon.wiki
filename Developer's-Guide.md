## Development Process
Generally speaking, development on Archon is more or less linear since the process looks something like this:
  1. Run a PSOBB client against Archon
  2. Client halts, crashes, or generally does something unexpected
  3. Run a PSOBB client against Tethealla and/or Sylverant (or check local logs)
  4. Figure out what packet Archon is missing
  5. Implement whatever is required to properly send that packet (usually requires reading Tethealla/Sylverant/Newserv to figure out what data is in there)
  6. Commit the code to Archon after testing all of it
  7. Repeat

## Setting Up
Your setup doesn't have to look like mine but for reference my personal setup consists of:
  * MacOS
  * Goland/VSCode
  * A local Postgres instance for archon
  * Supporting files (config, patches, parameters, etc. in `/usr/local/etc/archon`) 
  * A Windows VM running in Parallels with
    + Visual Studio Community (tethealla was built with VC++ and it's impossible to open VC++ projects with anything else)
    + A custom tethealla codebase with packet logging, comments, light refactoring, etc.
    + Sylverant codebase, mostly for reference (but I did have this working in a previous VM)
    + Newserv codebase, also for reference
    + A PSOBB client patched to point to my Macbook's subnet IP (to connect to Archon)
    + A PSOBB client patched to point to localhost (to connect to Tethealla)
  * More often than not, an instance of the `packet_analyzer` tool running (see the ([Tools](#tools)) section)

A note about the `/usr/local/etc/archon` - as I develop it's obviously easiest to be able to run the `cmd/server` directly from an IDE for the sake of attaching a debugger and not needing intermediate steps. To support this I keep everything that would be needed for a production Archon instance in that directory outside the codebase so that I don't have to tamper with the checked in files and they can remain there as defaults. Whenever I add new config values I always add to `setup/config.yaml` before altering my own.

## Tools
### cmd/packet_analyzer
I wish I'd thought to build this tool back in 2014, it's by far the most useful one I've ever written for this project. Essentially this utility exist acts as a mechanism for capturing packet logs in a structured format so that additional tools can be written to spot differences in what Archon is doing vs the other servers.

Quick summary of the modes in `man`ish form:
```
packet_analyzer [mode] [mode args]
    capture (default):
        Starts an HTTP server as well as a TCP server that can accept packet data and convert it
        into a common format. Archon already knows how to send to this (just set debug_mode: true 
        and an address for packet_analyzer_address in config.yaml) but the TCP server is a little
        more rudimentary for the sake of communicating with it from C. See code below.

        This server collects all packet logs over the course of one or more server runs and generates
        *.session files containing formatted JSON data with the packet data and some metadata. This is
        done automatically on exit, so when you're done just Ctrl-C the server.

    summarize [session file...]:
        Takes one or more .session files as arguments and generates a shortened version of each packet.
        Generates a session_file]_summary.txt file for each session file input.

    compact [session file...]:
        Takes one or more .session files as arguments and generates a more human readable form of each
        packet sent alongside any printable characters. Generates a [session_file]_comact.txt file for
        each session file input.
```
The best about about this tool is being able to combine the summary/compact functions with tools like `diff` to show exactly what Archon sent vs what the other servers sent.

This is the code I added to my version of tethealla. You'll want to add this to the encryptcopy, decryptcopy, and welcome messages.

```c
typedef struct st_packet_analyzer_pkt {
	char server_name[10];
	char session_name[10];
	char source[10];
	char destination[10];
} packet_analyzer_pkt;

void send_packet_analyzer_packet(
	const unsigned char* pkt,
	int size,
	const char* session_id,
	const char* src,
	const char* dest
) {
	packet_analyzer_pkt p;
	memcpy(p.server_name, "tethealla", 9);
	memcpy(p.session_name, session_id, strlen(session_id));
	memcpy(p.source, src, strlen(src));
	memcpy(p.destination, dest, strlen(dest));

	int port = 7001; // port on which the packet_analyzer TCP handler is listening
	char* host = ""; // your IP address here
	int sockfd; 
	struct sockaddr_in serv_addr;

	if ((sockfd = socket(AF_INET, SOCK_STREAM, 0)) < 0) {
		return;
	}

	serv_addr.sin_family = AF_INET;
	serv_addr.sin_port = htons(port);
	serv_addr.sin_addr.s_addr = inet_addr(host);

	if ((connect(sockfd, &serv_addr, sizeof(serv_addr)) < 0)) {
		return;
	}

	int totalSize = sizeof(struct st_packet_analyzer_pkt) + size;

	unsigned char* buffer = (unsigned char*)calloc(totalSize, sizeof(unsigned char));
	memcpy(buffer, (const unsigned char*)&p, sizeof(p));
	memcpy(buffer + sizeof(p), pkt, size);

	int bytes, sent = 0; 
	while (sent < totalSize) {
		bytes = send(sockfd, buffer + sent, totalSize - sent, 0);
		if (bytes < 0) {
			break;
		}
		sent += bytes;
	}

	closesocket(sockfd);
	free(buffer);
}
```

### cmd/patcher
Handy utility for patching PSOBB executables. I used this for generating the clients in my setup above. Usage instructions are in both the package docs as well as README.md.

### godoc
Most of the exported functions, packages, and classes in archon's codebase have docstrings. The documentation should be somewhat helpful if you run `godoc` against the codebase.

## Regenerating gRPC Definitions

To make changes to the Shipgate's API you'll nee to update the proto file definitions and generated code. Assuming you have protoc and the go extension installed ([instructions](https://grpc.io/docs/tutorials/basic/go/)):

    protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative internal/server/shipgate/api/api.proto

Commit everything that gets generated by that command.