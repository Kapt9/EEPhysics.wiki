# What is EEPhysics
EEPhysics is a helper library for simulating EE player physics. Movement messages from Everybody Edits contain latest X and Y where player pressed or stopped pressing a key. With this library, you can get position in real time because it simulates all movements, and also add various events, eg. touching certain block. Currently it doesn't support potions or zombies.

# Getting started
First, download or compile EEPhysics.dll or get it from NuGet: `Install-Package EEPhysics`. Add it as reference.

`using EEPhysics.dll;`

Create variable for PhysicsWorld.

`(private/public static) PhysicsWorld physicsWorld = new PhysicsWorld();`

Then, add to onMessage event handler:

```C#
void onMessage(object sender, PlayerIOClient.Message m)
{
    physicsWorld.HandleMessage(m);
```

PhysicsWorld will automatically start the physics simulation once it gets init message.

To get player's X and Y you need player's PhysicsPlayer object: `PhysicsPlayer player = physicsWorld.Players[<playerID>];`

If you have class for player, you probably want to create property to easily get it:
```C#
public class Player
{
    ...
    public PhysicsPlayer Physics { get { return physicsWorld.Players[<playerID>]; } }
```

PhysicsWorld also deserializes and updates foreground blocks and you can get block id at X,Y with PhysicsWorld.GetTile(x, y) and PhysicsWorld.WorldKey (derot) is parsed from init.

## PhysicsPlayer
PhysicsPlayer has properties for X and Y, X/Y speeds, coins, blue coins etc.: 
```C#
// PhysicsPlayer player;
double playerX = player.X;
double playerY = player.Y;
double playerXSpeed = player.SpeedX;
double playerYSpeed = player.SpeedY;
int playerCoins = player.Coins;
int playerBlueCoins = player.BlueCoins;
bool playerGodMode = player.InGodMode;
bool playerPurpleSwitchState = player.Purple;
bool playerIsBuildersClubMember = player.IsClubMember;
int lastCheckpointX = player.LastCheckpointX;
int lastCheckpointY = player.LastCheckpointY;
```

You can add events for player overlapping certain block ID with physicsPlayer.AddBlockEvent(blockID, PlayerEvent).
Eg:
```C#
player.AddBlockEvent(4, delegate(PlayerEventArgs e)
{
   Console.WriteLine(e.Player.Name + " hit blockID 4 (gravity dot) at [" + e.BlockX + ", " + e.BlockY + "]");
});
```
To add events for player touching a block without being inside it, do:
```C#
player.AddBlockTouchEvent(10, delegate(PlayerEventArgs e)
{
   Console.WriteLine(e.Player.Name + " touched blue block at [" + e.BlockX + ", " + e.BlockY + "]");
});
```
There are also these specific events, though most of them can be done with AddBlockEvent too:
* OnHitCrown
* OnHitCoin (called every time coin is touched, even if player has the coin already)
* OnGetCoin (called only upon touching a coin for first time)
* OnHitBlueCoin (called every time coin is touched, even if player has the coin already)
* OnGetBlueCoin (called only upon touching a coin for first time)
* OnHitPortal (includes invisible portals)
* OnHitRedKey
* OnHitBlueKey
* OnHitGreenKey
* OnHitPiano
* OnHitDrum
* OnHitSwitch
* OnHitDiamond
* OnHitCake
* OnHitCompleteLevelBrick
* OnHitCheckpoint
* OnDie