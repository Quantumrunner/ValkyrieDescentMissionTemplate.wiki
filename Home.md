# Valkyrie Descent Mission Template
This is a mission template for creating [Descent: Journeys in the Dark (Second Edition)](https://descent2e.fandom.com) missions in the [valkyrie](https://github.com/NPBruce/valkyrie/wiki) mission creation tool.

If you only want to create a campaign with multiple missions instead please check the [Valkyrie Descent Campaign Template](https://github.com/Quantumrunner/ValkyrieDescentCampaignTemplate) instead.


- [Valkyrie Descent Mission Template](#valkyrie-descent-mission-template)
  - [Basic Valkyrie Information](#basic-valkyrie-information)
  - [Events](#events)
    - [[EventStart]](#eventstart)
    - [[EventStartRound]](#eventstartround)
    - [[EventStartRoundEvents]](#eventstartroundevents)
    - [[EventEndRound]](#eventendround)
    - [[EventEndRoundEvents]](#eventendroundevents)
      - [Perils](#perils)
    - [[EventVictory]](#eventvictory)
    - [[EventDefeat]](#eventdefeat)
    - [[EventNoMorale]](#eventnomorale)
    - [[EventEndEncounter]](#eventendencounter)
    - [[EventTokenSearch2Players1]](#eventtokensearch2players1)
    - [[EventTokenSearch2Players2]](#eventtokensearch2players2)
    - [[EventTokenSearch3Players]](#eventtokensearch3players)
    - [[EventTokenSearch4Players]](#eventtokensearch4players)
    - [[EventSetup]](#eventsetup)
    - [[EventIntroduction]](#eventintroduction)

## Basic Valkyrie Information

For basic information how to create content for Valkyrie please check the [Valkyrie Wiki](https://github.com/NPBruce/valkyrie/wiki) or [this](https://www.youtube.com/watch?v=9X4OnSGBMlU&list=PLgmcMsrBEt8lA67zaVoUvi4wym-7vZYH_) video series.

## Events

The following section describes all events of the `events.ini`-File

### [EventStart]

This event is executed when the mission starts. All important variables which are only set once per missions should be set here.

### [EventStartRound]

This event is executed at the start of each round. Set variables which should be set or resetted at the start of each round here. Do not add new events here because the should be executed in the [[EventStartRoundEvents]](#[EventStartRoundEvents])-event instead.

### [EventStartRoundEvents]
Add events that should be executed at the start of each round here.

### [EventEndRound]
This event is executed at the end of each round. Set variables which should be set or resetted at the end of each round here. Do not add new events here because the should be executed in the [[EventEndRoundEvents]](#[EventEndRoundEvents])-event instead.

### [EventEndRoundEvents]
Add events that should be executed at the end of each round here. This event already contains an event for executing [Perils](#Perils).

#### Perils

For more details how to use the perils check out the [ValkyriePerils](https://github.com/Quantumrunner/ValkyriePerils) project.

### [EventVictory]
This event should be called when the heroes win the mission.

### [EventDefeat]
This event should be called when the heroes lose the mission.

### [EventNoMorale]
This event is executed when the heroes have less than 0 morale. Afterwards the [[EventDefeat]](#[EventDefeat]) is called.

### [EventEndEncounter]
This event ends the current mission and goes to the mission review screen. This event is a followup event of the [[EventVictory]](#[EventVictory]) and [[EventDefeat]](#[EventDefeat]) events.

### [EventTokenSearch2Players1]
This event places a search token for 2 or more players.

### [EventTokenSearch2Players2]
This event places a search token for 2 or more players.

### [EventTokenSearch3Players]
This event places a search token for 3 or more players.

### [EventTokenSearch4Players]
This event places a search token for 4 or more players.

### [EventSetup]
This event shows a text to tell the players wich tiles are needed to setup the mission. This is a followup event of the [[EventStart]](#[EventStart]) event.

### [EventIntroduction]
This event shows a a flavor text which should contain story information for the mission. This is a followup event of the [[EventSetup]](#[EventSetup]) event