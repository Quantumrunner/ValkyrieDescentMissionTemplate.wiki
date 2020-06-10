# Events

The following page describes all events used in the template in the [events.ini](https://github.com/Quantumrunner/ValkyrieDescentMissionTemplate/blob/master/DescentMissionTemplate/events.ini)-File.

## [EventStart]

This event is executed when the mission starts. All important variables which are only set once per missions should be set here.

## [EventStartRound]

This event is executed at the start of each round. Set variables which should be set or resetted at the start of each round here. Do not add new events here because the should be executed in the [[EventStartRoundEvents]](#EventStartRoundEvents)-event instead.

## [EventStartRoundEvents]
Add events that should be executed at the start of each round here.

## [EventEndRound]
This event is executed at the end of each round. Set variables which should be set or resetted at the end of each round here. Do not add new events here because the should be executed in the [[EventEndRoundEvents]](#EventEndRoundEvents)-event instead.

## [EventEndRoundEvents]
Add events that should be executed at the end of each round here. This event already contains an event for executing [Perils](#Perils).

## Perils

For more details how to use the perils check out the [ValkyriePerils](https://github.com/Quantumrunner/ValkyriePerils) project.

## [EventVictory]
This event should be called when the heroes win the mission.

## [EventDefeat]
This event should be called when the heroes lose the mission.

## [EventNoMorale]
This event is executed when the heroes have less than 0 morale. Afterwards the [[EventDefeat]](#EventDefeat) is called.

## [EventEndEncounter]
This event ends the current mission and goes to the mission review screen. This event is a followup event of the [[EventVictory]](#EventVictory) and [[EventDefeat]](#EventDefeat) events.

## [EventTokenSearch2Players1]
This event places a search token for 2 or more players.

## [EventTokenSearch2Players2]
This event places a search token for 2 or more players.

## [EventTokenSearch3Players]
This event places a search token for 3 or more players.

## [EventTokenSearch4Players]
This event places a search token for 4 or more players.

## [EventSetup]
This event shows a text to tell the players wich tiles are needed to setup the mission. This is a followup event of the [[EventStart]](#EventStart) event.

## [EventIntroduction]
This event shows a a flavor text which should contain story information for the mission. This is a followup event of the [[EventSetup]](#EventSetup) event