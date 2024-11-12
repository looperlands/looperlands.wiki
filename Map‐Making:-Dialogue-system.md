Welcome to the comprehensive guide for the **Looperlands Dialogue System**. This documentation is designed for map-makers who wish to create rich, interactive dialogues within their maps. By the end of this guide, you'll have a thorough understanding of how to craft complex conversations with NPCs, implement conditional branching, manage quests, handle item exchanges, and much more.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Folder Structure](#folder-structure)
- [Dialogue Structure Overview](#dialogue-structure-overview)
  - [Top-Level Properties](#top-level-properties)
  - [Nodes](#nodes)
- [Defining Dialogue Nodes](#defining-dialogue-nodes)
  - [Text Property](#text-property)
  - [Goto Property](#goto-property)
  - [Options Property](#options-property)
  - [Actions Property](#actions-property)
  - [Record Choice Property](#record-choice-property)
  - [Conditions Property](#conditions-property)
- [Using Conditions](#using-conditions)
  - [Available Condition Types](#available-condition-types)
  - [Condition Syntax](#condition-syntax)
  - [Examples of Conditions](#examples-of-conditions)
- [Implementing Actions](#implementing-actions)
  - [Available Action Types](#available-action-types)
  - [Action Syntax](#action-syntax)
  - [Examples of Actions](#examples-of-actions)
- [Handling Options and Choices](#handling-options-and-choices)
  - [Defining Options](#defining-options)
  - [Conditional Options](#conditional-options)
  - [Recording Choices](#recording-choices)
- [Advanced Dialogue Features](#advanced-dialogue-features)
  - [Randomized Text Messages](#randomized-text-messages)
  - [Conditional Text and Goto](#conditional-text-and-goto)
  - [HTML Formatting in Text](#html-formatting-in-text)
  - [Custom CSS Properties](#custom-css-properties)
- [Registering Your Dialogue](#registering-your-dialogue)
  - [Creating the Dialogue File](#creating-the-dialogue-file)
  - [Updating the Registration File](#updating-the-registration-file)
  - [Ensuring NPC Uniqueness](#ensuring-npc-uniqueness)
  - [Restarting the Server](#restarting-the-server)
- [Full Example](#full-example)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Conclusion](#conclusion)

---

## Introduction

The **Looperlands Dialogue System** empowers map-makers to create immersive and dynamic interactions between players and NPCs. This system supports a wide array of features:

- **Multi-node dialogues**: Build conversations that flow through multiple stages.
- **Conditional branching**: Alter the dialogue based on player choices or game state.
- **Quest management**: Hand out quests, check quest status, and complete quests through dialogues.
- **Item exchanges**: Give or take items from players within the conversation.
- **Recording choices**: Keep track of player decisions for future interactions.

This guide provides an in-depth look at each component of the dialogue system, complete with examples and best practices to help you create engaging dialogues for your maps.

---

## Getting Started

### Prerequisites

Before diving into creating dialogues, ensure you have:

- **Basic knowledge of JavaScript**: The dialogue files are written in JavaScript.
- **Understanding of Looperlands entities**: Familiarity with `Types.Entities` and quest IDs.
- **Access to the game server files**: You need to modify files within the `server/js/dialogue/` directory.

### Folder Structure

The dialogues are stored within the `server/js/dialogue/` directory of your Looperlands server. Each map has its own dialogue registration file named after the map, for example, `main.js` for the main map.

```
server/
└── js/
    └── dialogue/
        ├── example.js
        ├── [map-name].js
        └── ...
```

- **`example.js`**: An example dialogue file with comments and structure.
- **`[map-name].js`**: The dialogue registration file for your map.

---

## Dialogue Structure Overview

A dialogue is defined as a JavaScript object with specific properties. It typically includes the NPC information, starting node, resume conditions, and the dialogue nodes themselves.

```javascript
// Import game types to ensure correct references
const Types = require("../../../shared/js/gametypes");

const dialogue = {
  "npc": Types.Entities.NPC_TYPE,
  "name": "NPC Name",
  "start": "start_node",
  "resume_conditions": [ /* ... */ ],
  "nodes": { /* ... */ }
};

// Export the dialogue to make it available for registration
exports.dialogue = dialogue;
```

### Top-Level Properties

- **`npc`**: (*Required*) The NPC entity type that initiates the dialogue. Use `Types.Entities.NPC_TYPE` to specify the NPC.
- **`name`**: (*Optional*) A string representing the NPC's name. Useful for display purposes.
- **`start`**: (*Required*) The identifier (string) of the node where the dialogue begins.
- **`custom_css`**: (*Optional*) Allows custom styling for the NPC's dialogue box. If defined, this applies to all dialogue nodes for this NPC unless overridden at the node level.
- **`resume_conditions`**: (*Optional*) An array of conditions to determine where the dialogue should resume if re-initiated.
- **`nodes`**: (*Required*) An object containing all the dialogue nodes.

---

## Defining Dialogue Nodes

Nodes are the core components of the dialogue system. Each node represents a point in the conversation and can control the flow, present options, perform actions, and more.

### Node Structure

```javascript
"nodes": {
  "node_identifier": {
    "custom_css": {
         "width": "69%"
    },
    "text": "Dialogue text",
    "goto": "next_node_identifier",
    "options": [ /* ... */ ],
    "actions": [ /* ... */ ],
    "record_choice": "choice_identifier",
    "conditions": [ /* ... */ ]
  },
  // Additional nodes...
}
```

- **`node_identifier`**: A unique string identifier for the node.
- **`custom_css`**: (*Optional*) An object defining custom styles for this specific node. Overrides any default `custom_css` defined at the NPC level. Only properties specified here will override NPC-level defaults; any unspecified properties will fall back to `custom_css` values defined at the NPC level, if available.
- **`text`**: The message(s) displayed to the player.
- **`goto`**: The identifier of the next node to navigate to after this one.
- **`options`**: An array of choices presented to the player.
- **`actions`**: An array of actions performed when the node is reached.
- **`record_choice`**: A string to record a player's choice.
- **`conditions`**: Conditions that affect the node's behavior.

Let's explore each property in detail.

### Text Property

- **Type**: String, Array of Strings, or Array of Arrays of Strings.
- **Purpose**: Displays the dialogue text to the player.
- **Usage**:
  - **Single message**: `"text": "Welcome to our village!"`
  - **Multiple messages**: `"text": ["Message one.", "Message two."]`
  - **Randomized messages**: `"text": [["Option A1", "Option A2"], "Follow-up message."]`

**Example**:

```javascript
"text": [
  ["Hello there!", "Greetings, traveler!"], // Randomly selects one
  "We have much to discuss."
]
```

### Goto Property

- **Type**: String
- **Purpose**: Specifies the next node to navigate to after the current one.
- **Usage**:
  - **Direct navigation**: `"goto": "next_node"`
  - **Ending dialogue**: Omit the `goto` property to end the dialogue after this node.

**Example**:

```javascript
"goto": "ask_help"
```

### Options Property

- **Type**: Array of Option Objects
- **Purpose**: Presents choices to the player within the dialogue.
- **Usage**: Each option can have text, a goto property, and conditions.

**Example**:

```javascript
"options": [
  {
    "text": "Yes, I will help.",
    "goto": "accept_help"
  },
  {
    "text": "No, sorry.",
    "goto": "decline_help"
  }
]
```

### Actions Property

- **Type**: Array of Action Objects
- **Purpose**: Performs game state modifications when the node is reached.
- **Usage**: Actions can give items, start or complete quests, or record choices.

**Example**:

```javascript
"actions": [
  {
    "type": "give_item",
    "item": Types.Entities.HEALTH_POTION,
    "amount": 2
  },
  {
    "type": "handout_quest",
    "quest": "RESCUE_QUEST"
  }
]
```

### Record Choice Property

- **Type**: String
- **Purpose**: Records a specific choice made by the player for future conditions.
- **Usage**: Assign a unique identifier to the choice.

**Example**:

```javascript
"record_choice": "accepted_help"
```

### Conditions Property

- **Type**: Array of Condition Objects
- **Purpose**: Modifies the node's behavior based on certain conditions.
- **Usage**: Conditions can change the text, goto, or whether the node or option is available.

**Example**:

```javascript
"conditions": [
  {
    "if": "quest_completed",
    "quest": "INITIAL_QUEST",
    "goto": "offer_new_quest"
  }
]
```

---

## Using Conditions

Conditions are pivotal for creating dynamic and responsive dialogues. They allow you to tailor the conversation based on the player's actions or the game state.

### Available Condition Types

Each condition can be one of the following types:

- **`quest_open`**: Checks if a specific quest is currently open (active).
  - **Required Property**: `"quest": "QUEST_ID"`
- **`quest_completed`**: Checks if a specific quest has been completed.
  - **Required Property**: `"quest": "QUEST_ID"`
- **`choice_made`**: Checks if a specific choice has been made by the player.
  - **Required Property**: `"choice": "CHOICE_ID"`
- **`has_item`**: Checks if the player possesses a specific item.
  - **Required Property**: `"item": Types.Entities.ITEM_TYPE`
  - **Optional Property**: `"amount": Number` (default is 1)
- **`killed_mob`**: Checks if the player has defeated a specific mob.
  - **Required Property**: `"mob": Types.Entities.MOB_TYPE`
  - **Optional Property**: `"amount": Number` (default is 1)
- **`is_level`**: Checks if the player has reached a specific level.
  - **Required Property**: `"level": Number`

### Condition Syntax

A condition object can have:

- **`if`**: Checks if the specified condition is true.
- **`if_not`**: Checks if the specified condition is false.
- **Additional properties**: Based on the condition type (e.g., `quest`, `choice`, `item`, `mob`, `level`).

**Example**:

```javascript
{
  "if": "has_item",
  "item": Types.Entities.GOLD_COIN,
  "amount": 10
}
```

### Examples of Conditions

#### Resume Conditions

Resume conditions determine where the dialogue should resume if re-initiated.

```javascript
"resume_conditions": [
  {
    "conditions": [
      {
        "if": "quest_open",
        "quest": "FIND_RELIC_QUEST"
      }
    ],
    "goto": "reminder_about_relic"
  },
  {
    "conditions": [
      {
        "if": "quest_completed",
        "quest": "FIND_RELIC_QUEST"
      }
    ],
    "goto": "congratulations"
  }
]
```

#### Conditional Node Navigation

Within a node, you can use conditions to change the next node or text.

```javascript
"conditions": [
  {
    "if": "choice_made",
    "choice": "refused_help",
    "text": "I hope you reconsider."
  }
]
```

---

## Implementing Actions

Actions allow you to manipulate the game state directly from within the dialogue. They can be used to give items, start or complete quests, and record player choices.

### Available Action Types

- **`give_item`**: Gives an item to the player.
  - **Required Properties**: `"item": Types.Entities.ITEM_TYPE`
  - **Optional Property**: `"amount": Number` (default is 1)
- **`take_item`**: Removes an item from the player's inventory.
  - **Required Properties**: `"item": Types.Entities.ITEM_TYPE`
  - **Optional Property**: `"amount": Number` (default is 1)
- **`handout_quest`**: Starts a quest for the player.
  - **Required Property**: `"quest": "QUEST_ID"`
- **`complete_quest`**: Marks a quest as completed for the player.
  - **Required Property**: `"quest": "QUEST_ID"`
- **`record_choice`**: Records a choice made by the player.
  - **Required Property**: `"choice": "CHOICE_ID"`

### Action Syntax

An action object includes:

- **`type`**: The type of action to perform.
- **Additional properties**: Based on the action type (e.g., `item`, `amount`, `quest`, `choice`).
- **`conditions`**: (Optional) Conditions that determine whether the action should be executed.

**Example**:

```javascript
{
  "type": "take_item",
  "item": Types.Entities.GOLD_COIN,
  "amount": 5,
  "conditions": [
    {
      "if": "has_item",
      "item": Types.Entities.GOLD_COIN,
      "amount": 5
    }
  ]
}
```

### Examples of Actions

#### Giving an Item

```javascript
"actions": [
  {
    "type": "give_item",
    "item": Types.Entities.HEALTH_POTION,
    "amount": 1
  }
]
```

#### Starting a Quest

```javascript
"actions": [
  {
    "type": "handout_quest",
    "quest": "SAVE_VILLAGE_QUEST"
  }
]
```

#### Recording a Choice

```javascript
"actions": [
  {
    "type": "record_choice",
    "choice": "agreed_to_help"
  }
]
```

---

## Handling Options and Choices

Options are used to present multiple choices to the player during the dialogue. You can also record the player's choices for future reference.

### Defining Options

Each option can include:

- **`text`**: The text displayed for the option.
- **`goto`**: The node to navigate to when the option is selected.
- **`conditions`**: (Optional) Conditions determining if the option is available.

**Example**:

```javascript
"options": [
  {
    "text": "Tell me more about the quest.",
    "goto": "quest_details"
  },
  {
    "text": "I'm ready to start.",
    "goto": "start_quest",
    "conditions": [
      {
        "if": "has_item",
        "item": Types.Entities.MAP,
        "amount": 1
      }
    ]
  }
]
```

### Conditional Options

You can display options based on conditions, such as previous choices or quest status.

**Example**:

```javascript
{
  "text": "Ask about the secret cave.",
  "goto": "secret_cave_info",
  "conditions": [
    {
      "if": "quest_completed",
      "quest": "FIND_MAP_QUEST"
    }
  ]
}
```

### Recording Choices

Recording choices allows you to reference the player's decisions in future dialogues.

- **Using `record_choice` in a node**:

  ```javascript
  "record_choice": "learned_about_cave"
  ```

- **Using `record_choice` as an action**:

  ```javascript
  "actions": [
    {
      "type": "record_choice",
      "choice": "learned_about_cave"
    }
  ]
  ```

---

## Advanced Dialogue Features

### Randomized Text Messages

To add variety, you can randomize the messages displayed to the player.

**Example**:

```javascript
"text": [
  ["Hello!", "Hi there!", "Greetings!"], // Randomly selects one
  "Welcome to our humble village."
]
```

### Conditional Text and Goto

Within a node, you can change the `text` or `goto` properties based on conditions.

**Example**:

```javascript
"conditions": [
  {
    "if": "quest_completed",
    "quest": "DELIVER_MESSAGE_QUEST",
    "text": "Thank you for delivering the message!",
    "goto": "reward_player"
  }
]
```

### HTML Formatting in Text

You can include basic HTML formatting in the `text` property. Use this feature cautiously to ensure proper display.

**Example**:

```javascript
"text": "Welcome, <strong>hero</strong>!<br/>We have urgent news."
```

### Custom CSS Properties

In both **NPC-level** and **node-level** dialogue definitions, the following properties can be defined under `custom_css` to control the appearance of the dialogue box:

- **`width`**: Sets the dialogue box width (e.g., `"fit-content"`, `"60%"`).
- **`height`**: Sets the dialogue box height.
- **`left`** and **`top`**: Positions the dialogue box on the screen.
- **`background_image`**: Enables showing a custom avatar (e.g., `"url('../img/3/JOHN_DOE.png')"`).
- **`background_position`**: Adjusts the background position within the avatar element (e.g., `"center"` or `"-10px -20px"`).
- **`background_size`**: Adjusts the background size within the avatar element (e.g., `"cover"`).

### Example NPC-Level `custom_css`

```javascript
const dialogue = {
  "npc": Types.Entities.NPC_TYPE,
  "name": "NPC Name",
  "start": "start_node",
  "custom_css": {
    "width": "fit-content",
    "left": "50%",
    "background_image": "url('../img/3/JOHN_DOE.png')",
    "background_position": "-16px 0px"
  },
  "nodes": { /* ... */ }
};
```

### Example Node-Level `custom_css`

```javascript
"nodes": {
  "node_identifier": {
    "text": "Welcome to this custom-styled node!",
    "custom_css": {
      "width": "69%"
    },
    "goto": "next_node_identifier"
  }
}
```

> **Note**: When `custom_css` is defined at both the NPC level and node level, the node-level settings override any overlapping properties in the NPC-level settings.

---

## Registering Your Dialogue

After creating your dialogue file, you need to register it so the game includes it when loading the map.

### Creating the Dialogue File

1. **Location**: Place your dialogue file in the `server/js/dialogue/` directory or a subdirectory.
2. **Naming**: Use a meaningful filename, e.g., `myDialogue.js`.
3. **Structure**: Ensure your dialogue file exports the dialogue object.

**Example**:

```javascript
const Types = require("../../../shared/js/gametypes");

const dialogue = {
  // Dialogue definition...
};

exports.dialogue = dialogue;
```

### Updating the Registration File

Each map has a dialogue registration file, e.g., `server/js/dialogue/main.js`.

1. **Import Your Dialogue**:

   ```javascript
   const myDialogue = require("./myDialogue.js");
   ```

2. **Add Your Dialogue to the Array**:

   ```javascript
   const dialogues = [
     myDialogue.dialogue,
     // Other dialogues...
   ];
   ```

3. **Ensure Export Statement**:

   ```javascript
   exports.dialogues = dialogues;
   ```

**Complete Example**:

```javascript
// server/js/dialogue/main.js

// Import dialogues
const exampleDialogue = require("./example.js");
const myDialogue = require("./myDialogue.js");

// Define all dialogues
const dialogues = [
  exampleDialogue.dialogue,
  myDialogue.dialogue,
  // Add more dialogues here
];

// Export the dialogues array
exports.dialogues = dialogues;
```

### Ensuring NPC Uniqueness

- **Unique NPCs**: Each dialogue must be associated with a unique NPC entity (`Types.Entities.NPC_TYPE`).
- **Conflict Resolution**: If multiple dialogues are defined for the same NPC, only the first one in the `dialogues` array will be used.
- **Best Practice**: Assign a distinct `npc` property to each dialogue.

### Restarting the Server

After updating the dialogue files:

1. **Save all changes** to the dialogue and registration files.
2. **Restart the game server** to load the new dialogues.
3. **Test the dialogues** in-game to ensure they function as intended.

---

## Full Example

Here's a comprehensive example of a dialogue file and its registration.

### Dialogue File: `myDialogue.js`

```javascript
const Types = require("../../../shared/js/gametypes");

const dialogue = {
  "npc": Types.Entities.DIALOGUE_NPC,
  "name": "Elder Marcus",
  "start": "greeting",
  "custom_css": {
    "avatar": "url(../img/3/JOHN_DOE.png)",
    "background_position": "-18px -28px",
    "width": "fit-content",
    "left": "50%"
  },
  "resume_conditions": [
    {
      "conditions": [
        {
          "if": "quest_open",
          "quest": "HERB_COLLECTION_QUEST"
        }
      ],
      "goto": "check_herbs"
    }
  ],
  "nodes": {
    "greeting": {
      "text": "Greetings, traveler. Can you assist our village?",
      "options": [
        {
          "text": "How can I help?",
          "goto": "explain_need"
        },
        {
          "text": "I'm just passing through.",
          "goto": "farewell"
        }
      ]
    },
    "explain_need": {
      "text": "We need herbs from the forest to make medicine.",
      "actions": [
        {
          "type": "handout_quest",
          "quest": "HERB_COLLECTION_QUEST"
        }
      ],
      "goto": "thank_you"
    },
    "thank_you": {
      "custom_css": {
        "width": "69%"
      },
      "text": "Thank you! Please return when you have collected the herbs.",
      "record_choice": "agreed_to_collect_herbs"
    },
    "check_herbs": {
      "conditions": [
        {
          "if": "has_item",
          "item": Types.Entities.HERB,
          "amount": 5,
          "goto": "herbs_collected"
        }
      ],
      "text": "Have you collected the herbs?"
    },
    "herbs_collected": {
      "text": "Excellent! These will help many people.",
      "actions": [
        {
          "type": "take_item",
          "item": Types.Entities.HERB,
          "amount": 5
        },
        {
          "type": "complete_quest",
          "quest": "HERB_COLLECTION_QUEST"
        },
        {
          "type": "give_item",
          "item": Types.Entities.GOLD_COIN,
          "amount": 50
        }
      ],
      "goto": "farewell"
    },
    "farewell": {
      "text": "Safe travels, friend."
    }
  }
};

exports.dialogue = dialogue;
```

### Registration File: `main.js`

```javascript
const myDialogue = require("./myDialogue.js");

const dialogues = [
  myDialogue.dialogue,
  // Other dialogues...
];

exports.dialogues = dialogues;
```

---

## Best Practices

- **Use Clear Identifiers**: Name your nodes, choices, and quests with descriptive identifiers.
- **Consistent Formatting**: Maintain consistent code formatting for readability.
- **Comment Your Code**: Include comments to explain complex logic or conditions.
- **Test Frequently**: Regularly test your dialogues in-game to catch errors early.
- **Plan Your Dialogue Flow**: Sketch out the dialogue structure and flow before coding.
- **Handle All Paths**: Ensure that all possible player choices lead to a valid node or end the dialogue gracefully.
- **Avoid Infinite Loops**: Be cautious with `goto` properties to prevent unintended infinite dialogue loops.

---

## Troubleshooting

### Common Issues

- **Dialogue Not Loading**: Ensure your dialogue file is correctly exported and registered.
- **NPC Not Responding**: Verify that the `npc` property matches the NPC entity in your map.
- **Conditions Not Working**: Check the syntax and ensure required properties are included.
- **Actions Not Executing**: Confirm that the action types and properties are correct.
- **Options Not Appearing**: If using conditions, make sure they are set up properly.

### Steps to Resolve

1. **Check the Server Logs**: Look for any error messages related to your dialogue.
2. **Validate JSON Structure**: Ensure all commas, brackets, and braces are correctly placed.
3. **Simplify**: Temporarily remove conditions or actions to isolate the issue.
4. **Consult Examples**: Refer back to working examples to compare syntax.
5. **Ask for Help**: Reach out on discord if you're unable to resolve the issue.

---

## Conclusion

The Looperlands Dialogue System is a powerful tool for enhancing player interaction and storytelling within your maps. By leveraging nodes, conditions, options, and actions, you can create engaging and dynamic dialogues that respond to player choices and game events.

Remember to plan your dialogues carefully, test them thoroughly, and make use of the features provided to create memorable experiences for your players.

If you have any questions or need further assistance, feel free to reach out to the Looperlands community or consult additional resources.

Happy map-making!

---

*Note: This documentation is intended for use with the Looperlands game and is specific to its dialogue system implementation.*