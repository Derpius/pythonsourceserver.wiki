<!--- NOTE: it appears reference links don't work, however I'm not deleting these until I'm sure despite them not being used
<!--- Internal Wiki Links --->
[srcSrv]: # "Wiki page for SourceServer"

[mstSrv]: # "Wiki page for MasterServer"
[regCodes]: # "Wiki page for MasterServer region codes"
[filters]: # "Wiki page for MasterServer filters"

<!--- External Wiki Links --->
[wpSrcSrv]: https://en.wikipedia.org/wiki/Source_(game_engine)#Source_Dedicated_Server "Wikipedia page for Source dedicated servers"
[wpUDP]: https://en.wikipedia.org/wiki/User_Datagram_Protocol "Wikipedia page for UDP"

# Welcome to the Python Source Server Query Library wiki

## Contents
### Objects Documentation
* [SourceServer](https://github.com/100PXSquared/pythonsourceserver/wiki/SourceServer)
* [MasterServer](https://github.com/100PXSquared/pythonsourceserver/wiki/MasterServer)

## Overview
The [`SourceServer`](https://github.com/100PXSquared/pythonsourceserver/wiki/SourceServer) object represents an instance of a [source dedicated server](https://en.wikipedia.org/wiki/Source_(game_engine)#Source_Dedicated_Server), and allows you to perform [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) requests without having to manually construct and receive packets.

The [`MasterServer`](https://github.com/100PXSquared/pythonsourceserver/wiki/MasterServer) object represents a connection to the Steam master servers, which allows you to get a list of connection strings (`ipv4:port`) by sending a query containing a [region code](https://github.com/100PXSquared/pythonsourceserver/wiki/MasterServer#region-codes) and [filters](https://github.com/100PXSquared/pythonsourceserver/wiki/MasterServer#filters).