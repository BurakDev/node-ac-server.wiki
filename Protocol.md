## SV_WELCOME

```
const w = [
    1, // SV_WELCOME
    2, // no of clients (including oneself)

    42, // SV_MAPCHANGE
    97,99,95,100,111,117,122,101,0, // mapname as string (ac_douze)
    10, // smode (gamemode?)
    0, // mapbuffer.available() (?)
    0, // mapbuffer.revision

    39, // SV_TIMEUP
    0x81, 183, 115, 4,  0, // gamemillis: time elapsed since game start in ms (32bit int)
    0x81, 128, 252, 10, 0, // gamelimit   game time limit in ms               (32bit int)

    60, // SV_ITEMLIST
    255, // 255 === -1, marks end of item list (there are no items on the map in OSOK) (8bit int)
    75, // SV_SETTEAM
    1, // client cn
    4, // team number (TEAM_SPECT)

    36, // SV_FORCEDEATH
    1, // client cn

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

    // for each connected client:
    2, // SV_INITCLIENT
    0, // cn
    99,101,100,0, // client name (ced)
    3, // c.skin[TEAM_CLA]
    0, // c.skin[TEAM_RVSF]
    0, // c.team
    0x81, 93, 227, 196, 0, // ip address (93.227.196.84)

    77, // SV_SERVERMODE
    1, // servermode = (autoteam ? AT_ENABLED : AT_DISABLED) | ((mastermode & MM_MASK) << 2) | (matchteamsize << 4)

    // MOTD
    6, // SV_TEXT
    87,101,108,99,111,109,101,33,32,66,101,32,110,105,99,101,32,97,110,100,32,104,97,118,101,32,102,117,110,32,58,41,0 // 'Welcome! Be nice and have fun :)\u0000'
];
```