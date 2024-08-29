# Major Contributions
[Release 2 Impact](https://mcdonaldduncan.github.io/release2.html)

## Lobby System
One of the largest tasks I had to tackle for this release was the creation of a lobby system. This is only a first iteration and has not been expanded to full functionality but it serves our purpose for quick testing.

The current lobby system handles anonymous authentication through Unity auth before attempting to join any available lobbies. If no lobbies are found, a new lobby will be created and the player will spawn into the game to await other players.

### Create Lobby
![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/CreateLobby.PNG)

### Quick Join Lobby
![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/QuickJoinLobby.PNG)

### Create or Join Lobby
Using the CreateLobby() and QuickJoinLobby() methods we can make our create or join method which will attempt to join any available lobby before creating one.

![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/CreateOrJoinLobby.PNG)

### Authentication
![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/Auth.PNG)


## Network AI Conversion
Another sizeable task for this release was converting AI created by other team members for use over network play. The major hurdles with this task were target assignment and handling synchronized spawning and despawning when either player defeats the enemy.

For target assignment I removed persistent knowledge of the target transform in favor of hosting a target array on a PlayerManager singleton script. The player manager script has a method to find all players in the scene that gets called any time a player spawns or despawns, this keeps the target array accurate at all times. Enemies can now target either player held in the player manager.

To synchronize despawn of network objects I used a server RPC to have the server execute despawn code for all objects that match the network id passed to the method.

### Select Target from Player Manager
![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/FindTarget.PNG)

### Server RPC to Despawn Enemy on all clients
![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/EnemyDespawn.PNG)


## Additional Learning
Working with netcode for the first time has been an incredible learning experience, these are just some of the interesting steps that had to be taken along the way.


### Spawning and Despawning Players
When players spawn into the scene, they bring with them their own gameobject but they also bring into the scene a gameobject to represent other players. These gameobjects get synchronized to the actions of the other player but it lives on each client individually. Because our game is first person, each player needs their own camera, unfortunately, this means a player object with a camera is spawned multiple times when you enter. To counter this, we need to instruct the player script on which components should stay active.

![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/OnSpawn.PNG)


### Lobby Heartbeat
Another interesting step that had to be implemented is a lobby heartbeat. Lobbies measure activity when a client connects or disconnects. Since the lobby has a 30 second timeout timer, we need to give the lobby a 15 second "heartbeat" as long as the host is connected.

![image](https://raw.githubusercontent.com/mcdonaldduncan/ImpactImages/main/Heartbeat.PNG)
