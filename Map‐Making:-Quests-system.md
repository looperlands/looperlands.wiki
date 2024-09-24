Welcome to the Looperlands Map-Making Guide on **Quests System**. This comprehensive documentation is designed to help map-makers understand and utilize the quest system within Looperlands to create engaging tasks and objectives for players.

## Table of Contents

- [Introduction](#introduction)
- [Understanding Quests](#understanding-quests)
  - [Quest Structure](#quest-structure)
  - [Event Types](#event-types)
- [Defining Quests](#defining-quests)
  - [Quest Properties](#quest-properties)
  - [Creating a Quest File](#creating-a-quest-file)
  - [Including Quests in the Game](#including-quests-in-the-game)
- [Quest Indicators](#quest-indicators)
- [Examples and Best Practices](#examples-and-best-practices)
  - [Kill Mob Quest](#kill-mob-quest)
  - [Collect Item Quest](#collect-item-quest)
  - [Talk to NPC Quest](#talk-to-npc-quest)
- [Advanced Quest Features](#advanced-quest-features)
  - [In-Progress Text and Variables](#in-progress-text-and-variables)
  - [Returning to a Different NPC](#returning-to-a-different-npc)
  - [Rewarding Items](#rewarding-items)
- [Conclusion](#conclusion)

---

## Introduction

Quests in Looperlands provide players with goals and objectives, enhancing gameplay and storytelling. As a map-maker, you can define various types of quests, such as killing mobs, collecting items, or interacting with NPCs. This guide will walk you through the process of creating quests, configuring their properties, and utilizing advanced features.

---

## Understanding Quests

### Quest Structure

A quest in Looperlands is defined as a JavaScript object with specific properties that determine its behavior, requirements, and rewards.

**Basic Structure**:

```javascript
{
  id: "QUEST_ID",
  name: "Quest Name",
  startText: "Quest introduction text.",
  endText: "Quest completion text.",
  eventType: "EVENT_TYPE",
  npc: Types.Entities.NPC_GIVER,
  target: Types.Entities.TARGET_ENTITY,
  amount: Number,
  level: Number,
  medal: Types.Medals.MEDAL_TYPE,
  // Additional properties...
}
```

### Event Types

The `eventType` property determines what action the player must perform to progress or complete the quest.

- **KILL_MOB**: Kill a specific type of mob.
- **LOOT_ITEM**: Collect a specific item.
- **NPC_TALKED**: Talk to a specific NPC.

---

## Defining Quests

### Quest Properties

Below are the properties you can define for a quest:

- **`id`**: (*Required*) A unique identifier for the quest.
- **`name`**: (*Required*) The name of the quest displayed to the player.
- **`startText`**: (*Required*) The text shown when the player picks up the quest. Can be a string or an array of strings.
- **`endText`**: (*Optional*) The text displayed when the quest is completed.
- **`questLogText`**: (*Optional*) The text shown in the quest log. Defaults to `startText` if not provided.
- **`inProgressText`**: (*Optional*) Text displayed when the player talks to the quest-giving NPC while the quest is in progress. Supports variables.
- **`eventType`**: (*Required*) The type of event to track (e.g., `"KILL_MOB"`, `"LOOT_ITEM"`, `"NPC_TALKED"`).
- **`npc`**: (*Required*) The NPC that gives the quest.
- **`target`**: (*Required*) The entity or NPC the quest is tracking.
- **`amount`**: (*Required*) The required amount of the target entity.
- **`level`**: (*Required*) The quest level used to calculate experience rewards.
- **`medal`**: (*Optional*) The medal displayed in the quest log.
- **`requiredQuest`**: (*Optional*) The ID of a quest that must be completed before this quest can be picked up.
- **`needToReturn`**: (*Optional*) Determines if the player needs to return to the NPC to complete the quest. Defaults to `false`.
- **`returnToNpc`**: (*Optional*) An alternative NPC that the player needs to return to for quest completion.
- **`showIndicator`**: (*Optional*) Whether to display a quest indicator above the NPC's head. Defaults to `true`.
- **`reward`**: (*Optional*) An object defining item rewards upon quest completion.
  - **`item`**: The item to reward.
  - **`amount`**: The quantity of the item to reward.
- **`npcText`**: (*Optional*, for `NPC_TALKED` event type) Text displayed by the target NPC when the player interacts with them.

### Creating a Quest File

1. **Create a JavaScript file** for your quests, e.g., `myQuests.js`.
2. **Define your quests** within the file using the structure provided.
3. **Export the quests** so they can be included in the game.

**Example**:

```javascript
const Types = require("../../../shared/js/gametypes");

const quests = [
  // Define quests here
];

exports.quests = quests;
```

### Including Quests in the Game

1. **Locate the `quests.js` file** in your map's directory.
2. **Include your quest file** by adding a `require` statement:

   ```javascript
   const myQuests = require("./myQuests.js");
   ```

3. **Add your quests** to the main quests array:

   ```javascript
   const quests = [
     ...,
     ...myQuests.quests,
     // Other quests
   ];

   exports.quests = quests;
   ```

---

## Quest Indicators

- **Automatic Indicators**:
  - NPCs with available quests display an indicator above their head.
  - Indicators are only shown if the player has not already completed the quest.
- **Opting Out**:
  - Set `showIndicator: false` in the quest properties to hide the indicator.

---

## Examples and Best Practices

### Kill Mob Quest

**Objective**: Player must kill a specific number of a certain mob.

**Example**:

```javascript
{
  id: "RAT_HUNTER_QUEST",
  name: "Rat Extermination",
  startText: "We have a rat problem. Can you slay 50 rats?",
  endText: "Thank you for dealing with the rats!",
  inProgressText: "You've slain {done}/{amount} rats. Keep it up!",
  eventType: "KILL_MOB",
  npc: Types.Entities.FARMER_JOE,
  target: Types.Entities.RAT,
  amount: 50,
  level: 2,
  medal: Types.Medals.RAT,
  needToReturn: true
}
```

### Collect Item Quest

**Objective**: Player must collect a specific number of items.

**Example**:

```javascript
{
  id: "HERB_COLLECTION_QUEST",
  name: "Gather Healing Herbs",
  startText: "We need 10 healing herbs for our medicine. Can you collect them?",
  endText: "These herbs will save lives. Thank you!",
  inProgressText: "You've collected {done}/{amount} herbs.",
  eventType: "LOOT_ITEM",
  npc: Types.Entities.HEALER_MARY,
  target: Types.Entities.HEALING_HERB,
  amount: 10,
  level: 3,
  reward: {
    item: Types.Entities.HEALTH_POTION,
    amount: 2
  },
  needToReturn: true
}
```

### Talk to NPC Quest

**Objective**: Player must talk to a specific NPC.

**Example**:

```javascript
{
  id: "MESSENGER_QUEST",
  name: "Deliver a Message",
  startText: "Please deliver this message to Captain Smith at the outpost.",
  endText: "Thank you for delivering the message.",
  eventType: "NPC_TALKED",
  npc: Types.Entities.TOWN_CRIER,
  target: Types.Entities.CAPTAIN_SMITH,
  npcText: "Ah, a message from the town crier. Thank you.",
  level: 1,
  needToReturn: false
}
```

---

## Advanced Quest Features

### In-Progress Text and Variables

- **Purpose**: Provide feedback to the player on their quest progress when they talk to the quest-giving NPC.
- **Variables**:
  - `{done}`: Number of targets completed.
  - `{remaining}`: Number of targets remaining.
  - `{amount}`: Total number of targets required.
  - Any other quest property.

**Example**:

```javascript
inProgressText: "You've collected {done}/{amount} items. Only {remaining} more to go!"
```

### Returning to a Different NPC

- **`returnToNpc` Property**:
  - Allows you to specify a different NPC for quest completion.
  - Useful for quests where the player needs to report back to someone else.

**Example**:

```javascript
returnToNpc: Types.Entities.QUEST_MASTER
```

### Rewarding Items

- **`reward` Property**:
  - Define items to reward upon quest completion in addition to experience points.

**Example**:

```javascript
reward: {
  item: Types.Entities.GOLD_COIN,
  amount: 100
}
```

---

## Conclusion

By leveraging the quest system in Looperlands, you can create engaging and rewarding experiences for players. Remember to:

- **Define clear objectives** using the appropriate `eventType`.
- **Utilize advanced features** like `inProgressText`, `needToReturn`, and item rewards to enhance quests.
- **Test your quests** thoroughly to ensure they function as intended.

With these tools and techniques, you can enrich your maps and contribute to the immersive world of Looperlands.

---

*Happy map-making!*

---

**Note**: This documentation is intended for use with the Looperlands game and is specific to its quest system implementation.