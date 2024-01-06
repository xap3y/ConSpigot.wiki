The plugin create its own configuration that you can find under **`/plugins/Statuer/config.json`** <br>

This is the default configuration: <br>
```
{
    "serverName": "Lobby",
    "serverIP": "localhost",
    "serverPort": 25565,
    "socketAddress": "0.0.0.0",
    "socketPort": 8080,
    "passRequired": true,  <- If disabled, anyone can control your server without password!
    "password": "Password123",  <- Change this
    "logLevel": 1,  <- 2 for debug
    "messages": {
        "serverStopped": "Server stopped",
        "startingThread": "Starting websocker server...",
        "StartingWebsocket": "Starting websocker server thread...",
        "StartedThread": "&a&lStarted websocker server thread.",
        "StartedWebsocket": "&a&lStarted websocker server. %a",
        "ConfigReload": "&aConfiguration reloaded",
        "NoPermissions": "&cNo permissions!"
    },
    "modules": {  <- Specify what info should be send in get_info type request.
        "tps": true,
        "memory": true,
        "onlinePlayers": true,
        "offlinePlayers": true,
        "serverName": true,
        "serverVersion": true,
        "bukkitVersion": true,
        "serverIP": true,
        "serverPort": true,
        "maxPlayers": true,
        "currentPlayers": true,
        "cpuLoad": true,
        "uptime": true
    },
    "playerJoinEvent": {  <- Specify what should be send when player join the server, to recieve this events and above too, you need to start listener using start_listener type request.
        "enabled": true,
        "playerInfoSettings": {
            "displayName": true,
            "isOP": true,
            "hostname": true,
            "hostAddress": true,
            "health": true,
            "foodLevel": true,
            "world": true,
            "x": true,
            "y": true,
            "z": true,
            "yaw": true,
            "pitch": true
        }
    },
    "playerQuitEvent": {
        "enabled": true,
        "showDisplayName": true
    },
    "playerKickEvent": {
        "enabled": true,
        "showReason": true
    },
    "playerGamemodeChangeEvent": {
        "enabled": true,
        "showGamemode": true
    },
    "chatMessageEvent": {
        "enabled": true,
        "showMessage": true
    },
    "playerCommandEvent": {
        "enabled": true,
        "showCommand": true
    },
    "consoleCommandEvent": {
        "enabled": true,
        "showCommand": true
    },
    "foodLevelChangeEvent": {
        "enabled": true,
        "showDisplayName": false,
        "showHunger": true
    },
    "playerDeathEvent": {
        "enabled": true,
        "playerInfoSettings": {
            "displayName": false,
            "world": true,
            "x": false,
            "y": false,
            "z": false,
            "yaw": false,
            "pitch": false
        },
        "killerInfoSettings": {
            "displayName": false,
            "health": true,
            "foodLevel": false,
            "world": true,
            "x": false,
            "y": false,
            "z": false,
            "yaw": false,
            "pitch": true
        }
    }
}
```