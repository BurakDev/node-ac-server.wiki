## SV_WELCOME

Sends a welcome message to the client, containing most of the game state.

### Syntax

`SV_WELCOME (nClients: int) (SV_MAPCHANGE) (SV_TIMEUP) (SV_ITEMLIST) (SV_SETTEAM) (SV_FORCEDEATH) (SV_RESUME) (... SVINITCLIENT) (SV_SERVERMODE)`

### Parameters

* `nClients`: number of connected clients (including client to be welcomed)

### Notes

Contains one `SV_INITCLIENT` message per connected client (excluding client to be welcomed)



## SV_MAPCHANGE

Notifies the client of a map change.

### Syntax

`SV_MAPCHANGE (mapname: string) (gamemode: int) (mapbuffer.available(): int) (mapbuffer.revision: int)`

### Parameters

* `mapname`: The map name as string (ex.: `'ac_douze'`)
* `gamemode`: The GameMode (ex.: `10` (`GameMode.OSOK`))
* `mapbuffer.available`: ?? (ex.: was 0 for ac_douze)
* `mapbufer.revision`: probably map revision (ex.: was 0 for ac_douze; maybe 0 for official maps?)



## SV_TIMEUP

Notifies the client of elapsed game time and game time limit.

### Syntax

`SV_TIMEUP (gamemillis: int) (gamelimit: int)`

### Parameters

* `gamemillis`: time elapsed since game start in ms (usually 32bit int)
* `gamelimit`: game time limit in ms (usually 32bit int)


## SV_ITEMLIST

Sends a list of items (pickups) that are on the map, as well as CTF flags.

### Syntax

`SV_ITEMLIST (items: ??) 0xff`

### Parameters

* `items`: unknown


## SV_SETTEAM

Forces a client identified by `cn` to given team.

### Syntax

`SV_SETTEAM (cn: int) (team: int)`

### Parameters

* `cn`: The client to force to another team
* `team`: The team to force the client to


## SV_FORCEDEATH

Kills player `cn`.

### Syntax

`SV_FORCEDEATH (cn)`

### Paramteres

* `cn`: The player to kill


## SV_RESUME

Notifies client of other clients' game states.

```
    37, // SV_RESUME
    // for each other client:
    0, // cn
    0, // state
    0, // lifesequence
    5, // primary
    5, // gunselect
    0, // flagscore
    0, // frags
    0, // deaths
    1, // health
    0, // armour
    0, // points
    0, // teamkills
    1,0,0,0,0,15,0,0,0,0, // for each gun: client's ammo
    1,0,0,0,0,5,0,0,0,0, // for each gun: client's no of magazines
    255, // 255 === -1, marks end of SV_RESUME
```

## SV_INITCLIENT 

```
  2, // SV_INITCLIENT
    0, // cn
    99,101,100,0, // client name (ced)
    3, // c.skin[TEAM_CLA]
    0, // c.skin[TEAM_RVSF]
    0, // c.team
    0x81, 111, 222, 123, 0, // ip address (111.222.123.84)
```
## SV_SERVERMODE

Notifies clients of the server mode.
(What is the server mode?)

### Syntax

`SV_SERVERMODE (servermode: int)`

### Parameters

```cpp
int servermode = (autoteam ? AT_ENABLED : AT_DISABLED) | ((mastermode & MM_MASK) << 2) | (matchteamsize << 4)
```

## SV_TEXT

Sends a text message.

### Syntax

`SV_TEXT (message: string)`

### Notes

If not preceded by an `SV_CLIENT` message in the same packet,
the text will be interpreted as the MOTD by clients.
