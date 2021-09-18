# SourceServer Object

## Overview
The `SourceServer` object represents an instance of a source dedicated server, and provides methods for querying the server it represents using [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol).  
To create a new instance of a server, simply pass a connection string (`ipv4:port`) to the constructor.  

### Exception Handling
Any errors that the server anticipates (like a bad response packet, or connection timeout) are raised as a [`SourceError`](https://github.com/Derpius/pythonsourceserver/wiki/Exceptions#sourceerrorserver-sourceserver-message-str), which closes the connection to the server.  
Note that the actual socket connection to the server is never closed, but the instance is simply marked as closed until a successful retry (see methods table).  

## Fields
| Name       | Description                                          |
|------------|------------------------------------------------------|
| `info`     | Property that performs an info request *(see below)* |
| `rules`    | Property that performs a rules request *(see below)* |
| `constr`   | Connection string (as passed to the constructor)     |
| `isClosed` | Whether or not the server connection is closed       |

## Methods
| Method                  | Description                                                            |
|-------------------------|------------------------------------------------------------------------|
| `close()`               | Marks the server as closed                                             |
| `retry()`               | Attempts to reconnect to the server                                    |
| `ping(places: int = 0)` | Returns the ping to the server rounded to `places` decimal places      |
| `getPlayers()`          | Returns a tuple of players. See below for the structure of each player |

Each player is a tuple in the form `(index: int, name: str, score: int, duration: float)`, unless the server is running The Ship, in which case each player tuple is in the form `(index: int, name: str, score: int, duration: float, deaths: int, money: int)`

## `.info` Property
The `.info` property may look like a variable, but is, in fact, a property that sends an [info query](https://developer.valvesoftware.com/wiki/Server_queries#A2S_INFO) to the server and returns the response when read.  
Any attempts to set this will raise an `AttributeError`.

### `.info` Property Values
*Note, this table is a modified version of the table found [here](https://developer.valvesoftware.com/wiki/Server_queries#Response_Format)*  
*Also, you don't need to worry about the technical info on certain values (EDF and possible truncated id for example) as this is handled automatically, just use it for reference regarding the contents of `.info`. If in doubt, print its contents after connecting to a server*

<table class="standard-table">
<tbody><tr>
<th> Field Name </th>
<th> Type </th>
<th> Description
</th></tr>
<tr>
<td> protocol </td>
<td> byte </td>
<td> Protocol version used by the server.
</td></tr>
<tr>
<td> name </td>
<td> str </td>
<td> Name of the server.
</td></tr>
<tr>
<td> map </td>
<td> str </td>
<td> Map the server has currently loaded.
</td></tr>
<tr>
<td> folder</td>
<td> str </td>
<td> Name of the folder containing the game files.
</td></tr>
<tr>
<td> game </td>
<td> str </td>
<td> Full name of the game.
</td></tr>
<tr>
<td> id </td>
<td> int </td>
<td> <a href="https://steamdb.info/apps/">Steam Application ID</a> of game.
</td></tr>
<tr>
<td> players </td>
<td> byte </td>
<td> Number of players on the server.
</td></tr>
<tr>
<td> max_players </td>
<td> byte </td>
<td> Maximum number of players the server reports it can hold.
</td></tr>
<tr>
<td> bots </td>
<td> byte </td>
<td> Number of bots on the server.
</td></tr>
<tr>
<td> server_type </td>
<td> byte </td>
<td> Indicates the type of server: <ul><li>'d' for a dedicated server</li><li>'l' for a non-dedicated server</li><li>'p' for a <a href="https://developer.valvesoftware.com/wiki/SourceTV">SourceTV</a> relay (proxy)</li></ul>
</td></tr>
<tr>
<td> environment </td>
<td> byte </td>
<td> Indicates the operating system of the server: <ul><li>'l' for Linux</li><li>'w' for Windows</li><li>'m' or 'o' for Mac (the code changed after L4D1)</li></ul>
</td></tr>
<tr>
<td> visibility </td>
<td> byte </td>
<td> Indicates whether the server requires a password: <ul><li>0 for public</li><li>1 for private</li></ul>
</td></tr>
<tr>
<td> <a href="https://en.wikipedia.org/wiki/Valve_Anti-Cheat">VAC</a> </td>
<td> byte </td>
<td> Specifies whether the server uses VAC: <ul><li>0 for unsecured</li><li>1 for secured</li></ul>
</td></tr>
<tr>
<td colspan="3"> These fields only exist in a response if the server is running <a href="https://store.steampowered.com/app/2400/The_Ship_Murder_Party/">The Ship</a>:
<table style="margin:10px;">
<tbody><tr>
<th> Data </th>
<th> Type </th>
<th> Comment
</th></tr>
<tr>
<td> mode </td>
<td> byte </td>
<td> Indicates the game mode: <ul><li>0 for Hunt</li><li>1 for Elimination</li><li>2 for Duel</li><li>3 for Deathmatch</li><li>4 for VIP Team</li><li>5 for Team Elimination</li></ul>
</td></tr>
<tr>
<td> witnesses </td>
<td> byte </td>
<td> The number of witnesses necessary to have a player arrested.
</td></tr>
<tr>
<td> duration </td>
<td> byte </td>
<td> Time (in seconds) before a player is arrested while being witnessed.
</td></tr></tbody></table>
</td></tr>
<tr>
<td> version </td>
<td> str </td>
<td> Version of the game installed on the server.
</td></tr>
<tr>
<td> EDF </td>
<td> byte </td>
<td> If present, this specifies which additional data fields will be included.
</td></tr>
<tr>
<td colspan="3"> <b>Only if</b> <code>EDF &amp; 0x80</code> proves true:
<table style="margin:10px">
<tbody><tr>
<th> Data </th>
<th> Type </th>
<th> Comment
</th></tr>
<tr>
<td> port</td>
<td> int </td>
<td> The server's game port number.
</td></tr></tbody></table>
</td></tr>
<tr>
<td colspan="3"> <b>Only if</b> <code>EDF &amp; 0x10</code> proves true:
<table style="margin:10px">
<tbody><tr>
<th> Data </th>
<th> Type </th>
<th> Comment
</th></tr>
<tr>
<td> steam_id</td>
<td> int </td>
<td> Server's SteamID.
</td></tr></tbody></table>
</td></tr>
<tr>
<td colspan="3"> <b>Only if</b> <code>EDF &amp; 0x40</code> proves true:
<table style="margin:10px">
<tbody><tr>
<th> Data </th>
<th> Type </th>
<th> Comment
</th></tr>
<tr>
<td> sourceTV_port </td>
<td> int </td>
<td> Spectator port number for <a href="https://developer.valvesoftware.com/wiki/SourceTV">SourceTV</a>.
</td></tr>
<tr>
<td> sourceTV_name </td>
<td> str </td>
<td> Name of the spectator server for <a href="https://developer.valvesoftware.com/wiki/SourceTV">SourceTV</a>.
</td></tr></tbody></table>
</td></tr>
<tr>
<td colspan="3"> <b>Only if</b> <code>EDF &amp; 0x20</code> proves true:
<table style="margin:10px">
<tbody><tr>
<th> Data </th>
<th> Type </th>
<th> Comment
</th></tr>
<tr>
<td> keywords </td>
<td> str </td>
<td> Tags that describe the game according to the server (for future use.)
</td></tr></tbody></table>
</td></tr>
<tr>
<td colspan="3"> <b>Only if</b> <code>EDF &amp; 0x01</code> proves true:
<table style="margin:10px">
<tbody><tr>
<th> Data </th>
<th> Type </th>
<th> Comment
</th></tr>
<tr>
<td> game_id</td>
<td> int </td>
<td> The server's 64-bit GameID. If this is present, a more accurate <a href="https://steamdb.info/apps/">AppID</a> is present in the low 24 bits.<br>The earlier <a href="https://steamdb.info/apps/">AppID</a> could have been truncated as it was forced into 16-bit storage.
</td></tr></tbody></table>
</td></tr></tbody></table>

## `.rules` Property
Like the `.info` property, this performs a rules request when its getter is called, returning a dictionary of the key-value pair server rules (convars).