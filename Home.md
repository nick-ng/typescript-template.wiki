# Welcome to the miniature-metropolises wiki!
---
## Idea
- Store game state in db and broadcast it to all players after each move/when relevant.
- Game client sends a players move to the server which then computes the new game state.

## Game State
- gamePhase: String of the game phase.
  - lobby: adding players, determining game settings etc.
  - game: the game itself.
  - scoring: calculating score after the game.
- playerList: shuffled array of player uuids
  - player: information about a player
    - uuid: generated for each player when accessing the site for the first time?
    - name
    - secret building
    - town: array with resources and buildings
- turnPhase: String of the turn phase
  - pre: Probably unnecessary.
  - chooseColour
  - placeColour: broadcast game state after all players have placed their colours
  - build: broadcast game state after all players have finished building any building(s) they want
  - end: Clean up

## JS Fiddles
Game component prototypes:
- https://jsfiddle.net/nickng/4naLe160/
- https://jsfiddle.net/nickng/3bLz4v90/

## Technologies
TBC