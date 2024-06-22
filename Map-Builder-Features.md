# Tile layers
Tile layers are used to build the map.

## Entities layer
To add 'entities', you can place tiles from the 'MOBS' tilesheet on the 'entities' layer. 
Mobs can be weapons, items, npc's or enemies.

## Blocking layer
Tiles placed on the blocking layer are used to make normal tiles collidable, meaning the player can't walk on those tiles.

## Plateau layer
A player can only walk on tiles placed on the plateau if the player is on that plateau. A door can be used to teleport the player on a plateau.

***

# Object layers

To control the game-logic Looperlands reads the object-layers in TILED map Editor to convert the objects to in-game elements.
The following 'special' object-layers are supported.

<img width="314" alt="Screenshot 2023-09-02 at 23 34 24" src="https://github.com/looperlands/looperlands/assets/6985708/af81286e-cdcd-4f20-a425-9c85b7b76375">

When drawing areas on the object-layers, make sure you align the x, y, width and height to the grid. 
Use *View* / *Snapping* / *Snap to Grid* to force this.

Custom properties are used to control the characteristics of an object/area.

## Doors
Doors allow the player to teleport to new locations on the map or to any other map.
A door must be a size of 1x1 tile.
Doors can also be used to keep the player out of an area by locking/unlocking the door for a player.
The following (custom) properties are supported:

* **Class** (*string*) - *When set to 'portal' a portal effect (bubble + sound) is played when entering the door*

* **x** (*integer*), **y** (*integer*) - *Defines the coordinate the player is teleported to on the map.*

* **o** (*string*, *optional*, *default*: '**d**') - Orientation - *The orientation the player faces after it went trough the door. Can be set to '**u**' (up), '**d**' (down), '**l**' (left), '**r**' (right).*

* **cx** (*integer*, *optional*) & **cy** (*integer*, *optional*) - *When both properties are set, the camera moves to that x,y-coordinate (only on mobile, *screen width <= 1000px*). If no camera position is set, the camera will focus on the player.*

* **map** (*string*, *optional*) - *When 'map' is defined, the player is teleported to the provided map-id. Only 'x' & 'y' properties are supported in combination with 'map'.*

* **tid** (*string*, *optional*) - Trigger Id - *When a Trigger Id is set, the door is only unlocked when that specific trigger is activated. Prefix the Trigger Id with an [`!`] to unlock the door when the trigger is deactivated.*

* **nft** (*string*, *optional*) - *An NFT Id, When set, only players that have the specific NFT in their walled are allowed to enter.*

* **item** (*string*, *optional*) - *An Item Id. Only if the player has picked up the item, the player is allowed to enter.*

* **quest** (*string*, *optional*) - *A Quest Id. When this is set. A player can only enter the door after the quest is completed.*
* **http_redirect** (*string*, *optional*) - *If http_redirect is set, the game will redirect to the set URL.*

#### Door messages
As a map-maker you can customise the messages that are displayed when a door is locked. The following custom properties control the displayed message when the player tries to enter a locked door.
* **message** (*string*, *optional*) - *A general message that is shown when the door is locked and no specific message is set.*
* **trigger_message** (*string*, *optional*) - *If trigger_message is set, that message will be displayed when a door was locked by a trigger.*
* **nft_message** (*string*, *optional*) - *If nft_message is set, that message will be displayed when a door is locked by a missing NFT.*
* **item_message** (*string*, *optional*) - *If item_message is is set, that message will appear when a door is locked by a missing Item.*
* **quest_message** (*string*, *optional*) - *If quest_message is set, that message will appear when a door is locked because a quest is not finished yet.*

## Triggers (Trigger areas)
Triggers are area's that activate a trigger when one ore more players, enemies or npc's (characters) are standing in the area.
When the area is empty, the trigger is deactivated. 
Triggers can be used to open doors.
The following custom properties are supported:

* **trigger** (*string*) - *The trigger to activate/deactivate*

* **delay** (*integer*, *optional*) - *An optional delay in ms for deactivating the trigger. The trigger is deactivated this amount of ms after the trigger area is cleared.*

* **message** (*string*, *optional*) - *A message that is shown to the player when the trigger is activated.*


## Roaming
Roaming Areas are areas where a predefined number of enemies of a certain type are spawned. The enemies in this area will be walking around in this area.
The following (custom) properties are supported:

* **Class** (*string*) - *The type of enemy to spawn*
* **nb** (*integer*) - *The number of enemies to spawn in the area*

## Chest Areas
Chest areas are areas that will spawn a chest after all enemies within that area are killed.
The following properties are supported: 

* **x** (*integer*), **y** (*integer*) - *The x,y-coordinates of the chest that appears.*

* **items** (*string*, *seperated by [`,`]*) - *The items that can be inside the chest.*


## Chests
Objects in the chests layer must be a 1x1 tile (area). A chest will be spawned at that location
The following properties are supported:

* **items** (*string*, *seperated by [`,`]*) - *The items that can be inside the chest.*


## Music 
Music areas can be drawn in this object-layer to define which music should be playing when the players enters the area.
The following custom properties are supported:

* **id** (*string*) - *A music id that corresponds to an id defined in the `audio.js` file. An MP3 file with the same name should be placed in the `client/audio/music` folder.*

## Player vs Player zones (pvpzones)
This are areas where one player can attack other players in this area.

## Checkpoints
Checkpoints are areas that are stored to the player's profile after entering the area. When a player revives, the player will revive at a random position within that area.
The following properties are supported:
* **Class** (*string*) - *When set to **'start'** the checkpoint is listed as starting point. Starting points are areas that are used when a player has no checkpoint saved yet.*

## Quests
Quests are based on events like killing a mob or picking up an item. For instance, the following quest requires the player to kill 100 rats:
```
    {
        id: "KING_QUEST_1",
        name: "The King's Kill Request",
        startText: "The King has requested that you slay 100 rats.",
        endText: "Thanks for killing the rats",
        eventType: "KILL_MOB",
        npc: Types.Entities.KING,
        target: Types.Entities.RAT,
        amount: 100,
        level: 1,
        medal: Types.Medals.RAT
    }
```

* **id** - *The unique ID of the quest*
* **name** - *The name of the quest displayed to the player*
* **startText** (*string|string[]*) - *The text the NPC says when a player picks up the quest. This can also be an array of texts.*
* **endText** - *The text displayed to a player when a quest is completed. This is not implemented yet*
* **questLogText** (*optional*) - *The text displayed to a player in the quest-log screen. If not defined, startText is used.*
* **eventType** - *The type of event the quest should check for. Currently, it is either `KILL_MOB` or `LOOT_ITEM`.* Note, the item must be labeled `collectable: true` in properties.js.

* **npc** - *The NPC that gives the quest*
* **target** - *The entity that the quest is tracking*
* **amount** - *The amount of entity events.*
* **level** - *The quest level to base the **5%** exp reward on.*
* **medal** - *The medal to show on the quest-log.*
* **requiredQuest** - *The required quest ID to pick this quest up.*

### Defining a quest
Each map can have its own `.js` file to define quests in code, although you can have one file for multiple maps. Just make sure to include it in `quests.js`. There is a comment that indicates where to add a new one.

## Mini Map
LooperLands supports a basic mini map. 

1. Export a .png within Tiled of the .tmx file. Make sure to disable certain layers like the checkpoint or grid layer so it does not show up in the image before you do the export.
2. Name the .png miniMap_<mapId>.png. For example, a map with the id of `main` map's would be `miniMap_main.png`
3. Place the image file under `client\img\common\` and commit it.

Please modify the .png if certain parts of the map need to be hidden.


