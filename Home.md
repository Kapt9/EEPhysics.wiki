# What is EEPhysics
EEPhysics is a library that simulates EE player physics. It isn't EE API, so you need to handle everything else except physics yourself. Currently it doesn't support potions or zombies.

# Getting started
First, download or compile EEPhysics.dll. Add it as reference.

`using EEPhysics.dll;`

Create variable for PhysicsWorld.

`(private/public static) PhysicsWorld physicsWorld = new PhysicsWorld();`

Then, add to onMessage event handler:

```C#
void onMessage(object sender, PlayerIOClient.Message m)
{
    physicsWorld.HandleMessage(m);
```

PhysicsWorld will automatically start the physics simulation, once it gets init message.

To get player's X and Y, you need to player's PhysicsPlayer object: `physicsWorld.GetPlayer(<playerID/Name>)`

If you have Player class, you can store PhysicsPlayer in it.
Inside the Player class make property for PhysicsPlayer. (eg. `public PhysicsPlayer Physics { get; set; }`)
and then in case "add":

```C#
case "add":
    Player p = new Player(...);
    p.Physics = physicsWorld.GetPlayer(m.GetInt(0));
    // For this to work, make sure you have the 'physicsWorld.HandleMessage(m);' at the beginning of onMessage.
```

Because some add messages might arrive before init message and PhysicsWorld wont handle any messages until it has got init, you need to put this to case "init" unless you queue messages before init 

and handle them later:

```C#
case "init":
    // ...
    foreach (Player p in players)
    {
        if (p.Physics == null)
            p.Physics = physicsWorld.GetPlayer(p.ID);
    }
   // ...
```

And that's it, now it should be working.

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
bool playerSwitchState = player.Purple;
bool playerIsBuildersClubMember = player.IsClubMember;
```

And it has following events:
* OnHitCrown
* OnHitCoin (called every time coin is touched, even if player has the coin already)
* OnGetCoin (called only upon touching a coin for first time)
* OnHitBlueCoin (called every time coin is touched, even if player has the coin already)
* OnGetBlueCoin (called only upon touching a coin for first time)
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