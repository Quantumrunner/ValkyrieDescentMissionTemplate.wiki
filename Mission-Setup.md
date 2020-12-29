# Road to Legend Mission Setup

A road to legend mission always has the following events:

1. **Start**: This events starts the mission and contains important variables.
2. **Setup tiles**: This events tells the players which tiles and tokens they need for the current mission. The first time you use such an event also let the heroes place their figures (e.g. _Place the heroes at the entrance_).
3. **Introduction**: This event contains story introduction texts for the current mission.
4. **Place Tiles 1**: This events tells the players which tiles should be placed first.
5. **Spawn monsters 1**: This event spawns at pre defined positions.
1. **Place Search tokens**: This events tells the players where to place search tokens. The number of tokens differs depending on the number of players.
1. **Place special tokens (optional)**: This events tells the players where special tokens (e.g. villager tokens or objective tokens) should be placed. This event is needed if special tokens are used for the missions.

Afterwards there are two events which occur at beginning and the end of each encounter:

1. **Round Start**
2. **Round End**

Those two events are needed for triggering other events like additional monster spawns, [Perils](https://github.com/Quantumrunner/ValkyrieDescentMissionTemplate/wiki/Events#perils) or other quest logic.

Furthermore some special events should occur when the heroes win or lose (**Victory/Defeat**) the encounter. Furthermore a special event should be called when the heroes morale reaches a value lower than 0 (**Morale**).