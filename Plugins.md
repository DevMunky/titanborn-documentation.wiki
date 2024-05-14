# [TitanQuests](https://github.com/titanborn-admin/TitanQuests)

Plugin I made to create, store, edit, and track a player's quest.

## Commands

* `tbquests` | root command 
  1. `reload` | reloads the plugin
  2. `create`
     1. `arc` | create an arc
     3. `quest` | create a quest
  3. `edit`
     1. `arc`
        1. `<arc-identifier>` | the identifier of the arc you wish to edit
     2. `quest`
        1. `<quest-name>` | the name of the quest you wish to edit (Autocompleted)
  4. `player`
    1. `quest`
       1. `add`
          1. `<player-name>` | the player name to manipulate (Autocompleted)
          2. `<quest-name>` | the name of the quest you wish to edit (Autocompleted)
       2. `remove `
          1. `<player-name>` | the player name to manipulate (Autocompleted)
          2. `<quest-name>` | the name of the quest you wish to remove from the player (Autocompleted)
       3. `canChangePointer`
          1. `<player-name>` | the player name to manipulate (Autocompleted)
          2. `<boolean>` | true or false, do you want the player to be able to turn pointer on or off? (Autocompleted)
       4. `pointer`
          1. `<player-name>` | the player name to manipulate (Autocompleted)
          2. `main / side` | change pointer state of main or side pointer
          3. `<boolean>` | true or false, enable or disable the pointer for that type of pointer
       5. `list` | list a player's active quests
          1. `<player-name>` | the player name to manipulate (Autocompleted)
    2. `objective`
       1. `location`
          1. `<player-name>` | the player name to manipulate (Autocompleted)
          2. `main / side` | which active objective to modify
          3. `<location>` | entered just like vanilla minecraft. can be `~ ~ ~` for the player's location, or actual coordinates
       2. `description`
          1. `<player-name>` | the player name to manipulate (Autocompleted)
          2. `main / side` | which active objective to modify
          3. `<mini-message>` | formatted like `"<red><bold>This is red and bold"` (you need the quotes when using command)
  5. `list`
  6. `saveData`
  7. `loadData`
  8. `rawQuestList`
# [TitanLib](https://github.com/titanborn-admin/TitanLib)

Common library for all Titanborn plugins

## Commands
1. `tooltip` | root command for tooltips