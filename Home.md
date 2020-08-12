<!--- Internal Wiki Links --->
[srcSrv]: # "Wiki page for SourceServer"

[mstSrv]: # "Wiki page for MasterServer"
[regCodes]: # "Wiki page for MasterServer region codes"
[filters]: # "Wiki page for MasterServer filters"

<!--- External Wiki Links --->
[wpSrcSrv]: https://en.wikipedia.org/wiki/Source_(game_engine)#Source_Dedicated_Server "Wikipedia page for Source dedicated servers"
[wpUDP]: https://en.wikipedia.org/wiki/User_Datagram_Protocol "Wikipedia page for UDP"

# Welcome to the pythonsourceserver wiki

### Objects Documentation
* [SourceServer](srcSrv)
* [MasterServer](mstSrv)

## Overview
The [`SourceServer`](srcSrv) object represents an instance of a [source dedicated server](wpSrcSrv), and allows you to perform [UDP](wpUDP) requests without having to manually construct and receive packets.

The [`MasterServer`](mstSrv) object represents a connection to the Steam master servers, which allows you to get a list of connection strings (`ipv4:port`) by sending a query containing a [region code](#) and [filters](#).

*Note, this wiki is a work in progress, therefor the majority of the links above won't take you anywhere*