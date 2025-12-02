<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/de2e85945ba314902f20b1c9b3170134/inLeague_Dark_Green_Game_Scheduling.png" alt="inLeague_Dark_Green_Game_Scheduling">

This document outlines the tools and terminology used to schedule games with inLeague.

<!-- toc -->

- [Terms and Definitions](#terms-and-definitions)
- [Four Options For Scheduling: Scheduler Tool, Bulk Upload, Bracket Scheduling, or API](#four-options-for-scheduling-scheduler-tool-bulk-upload-bracket-scheduling-or-api)
- [Creating Game Slots](#creating-game-slots)
  * [Select the starting date, program, and division](#select-the-starting-date-program-and-division)
  * [Creating Game Slots](#creating-game-slots-1)
  * [Edit Existing Slots -- Quick Edit Pane](#edit-existing-slots----quick-edit-pane)
  * [Edit Existing Slots -- Drag and Drop](#edit-existing-slots----drag-and-drop)
  * [Deleting Slots](#deleting-slots)
  * [Bulk Deleting or Updating Slots](#bulk-deleting-or-updating-slots)
  * [Voiding Team Match-ups](#voiding-team-match-ups)
- [Game Rounds](#game-rounds)
  * [FAQ:](#faq)
    + [I just created 108 slots but I realized the start time for all of them is 5 minutes off! How can I delete them quickly?](#i-just-created-108-slots-but-i-realized-the-start-time-for-all-of-them-is-5-minutes-off-how-can-i-delete-them-quickly)
- [Generating Team Match-Ups -- The Matchmaker](#generating-team-match-ups----the-matchmaker)
  * [Accessing the Matchmaker](#accessing-the-matchmaker)
  * [How the Matchmaker Works - Round-Robin 101](#how-the-matchmaker-works---round-robin-101)
  * [FAQ:](#faq-1)
    + [**Q: I don't want each team to play at a different time each week! Is there an option to turn that part off?**](#q-i-dont-want-each-team-to-play-at-a-different-time-each-week-is-there-an-option-to-turn-that-part-off)
    + [**Q: Our teams each play once every Saturday. Isn't our round length one day?**](#q-our-teams-each-play-once-every-saturday-isnt-our-round-length-one-day)
- [Publishing Games](#publishing-games)
  * [Accessing the Publish Game Function](#accessing-the-publish-game-function)
  * [How and Why to Publish Games](#how-and-why-to-publish-games)
- [Tournament Bracket Scheduling](#tournament-bracket-scheduling)
    + [Video Tutorial Series: [Bracket Scheduling](https://youtu.be/3-80pQAikRg)](#video-tutorial-series-bracket-schedulinghttpsyoutube3-80pqaikrg)
  * [Bracket Rounds & Pool Sizes (Powers of Two)](#bracket-rounds--pool-sizes-powers-of-two)
  * [Assigning Teams to Pools](#assigning-teams-to-pools)
  * [Seed Numbers](#seed-numbers)
  * [Creating a Bracket](#creating-a-bracket)
  * [Creating Games vs. Allocating Existing Games](#creating-games-vs-allocating-existing-games)

<!-- tocstop -->

## Terms and Definitions

* **Game Slot**: A game occurring at a specific date, time, location (field), and division, whether or not there are team match-ups assigned.
* **Game Scheduler (Tool)**:  A visual, calendar-based display in which game slots may be created, edited, and moved (via drag-and-drop).
* **Game Scheduler** (Access Level): A high-level league official (usually someone with access to field permits) who generates game slots and allocates them to a division. System Administrator users may grant Game Scheduler access via the user editor.
* **Competition Manager Game Scheduler** (Access Level): A narrower access level confined to a particular program in which the user with game scheduling program administration permissions may schedule games for any division, but only within the specified program.
* **Public Schedule**: The public-facing view of the game scheduler that shows published games and does not require any special permissions to view.
* **Pool:** A sub-set of teams within a division for a particular season for the purposes of segregating scores and standings or bracket scheduling. One or more pools may be created each season in any division. Teams may only belong to one pool at a time.
* **Seed Number:** When creating a pool, each team assigned a seed number that governs automated bracket scheduling within that pool. Aside from bracket scheduling, seed numbers have no significance. A lower number is considered a 'higher' (better) seed.
* **Round**: The period of time in which every team plays once. If every team plays once per weekend, then the default round length of seven days is correct. If every team plays once on Saturday and once on Sunday, then the round length is one day. If teams play multiple times per day, then the round length is zero days. Rounds are always division- and competition-specific, and you may even sub-divide rounds by division pool (e.g. U10 Pool 1 plays in the morning, U10 Pool 2 plays in the afternoon). See below for an additional description of how rounds are created. 
* **Match-up**: The two teams playing within a game slot (e.g. B10A v. B10B)
* **Matchmaker**: An automated tool that will attempt to schedule every team in a division (for one competition) to play every other team once in the specified time frame. It uses a 'round-robin' algorithm originally developed for AYSO Region 76 by Michael Karlin in which it will attempt to give every team a different time slot each week.
* **Bracket Scheduler**: An optional tool that will either create new game slots or designate existing game slots as belonging to bracket play, in which the scheduler designates the number of rounds (typically consisting of quarter-finals, semi-finals, and finals, and optionally additional play-in rounds) and match-ups past the seed round are automatically determined based on the score input of the previous games.
* **Home & Away or Home & Visito**r: Largely cosmetic terms that describe the first or second team in a match-up. Whether a team is 'home' or 'away' has little practical effect on any inLeague system (aside from the bracket scheduler, which will assign higher-seeded teams as 'home')
* **Publication Date**: The date through which all games in the specified division (or entire competition) will be displayed on the public schedule and the referee scheduler.

The Game Scheduler is accessible to users with Game Scheduler privileges, and (optionally) Division Director privileges, if the 'Division Directors can access Game Scheduler' option is enabled in the Control Panel.

## Four Options For Scheduling: Scheduler Tool, Bulk Upload, Bracket Scheduling, or API

**Game Scheduler:** Traditionally, game schedulers use the Game Scheduler Tool on the Games menu. This tool, documented below, will create, edit, or delete individual games or groups of games. The Game Scheduler is the recommended tool for managing your schedule.

**Bulk Upload:** The bulk upload tools are located on the Games menu under '**Create Games - Upload**, which will create game slots and optionally assign match-ups, and **Upload Match-Ups**, which will assign match-ups to existing game slots. These tools provide downloadable Excel templates which can be populated and then uploaded to inLeague.

**Bracket Scheduler**: The inLeague Bracket Scheduler is designed for scenarios in which teams are assigned seeds and compete in elimination rounds in which inLeague will automatically assign the match-ups to future rounds based on the score entry of the seed rounds.

**API:** Users comfortable with REST APIs or who have their own software to manage their schedule can access all aspects of game scheduling from the inLeague API. Consult the API documentation under the Utilities menu in inLeague classic for details.

## Creating Game Slots

The first step to game scheduling is to allocate field space on the dates and times games will take place.

### Select the starting date, program, and division

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/b37b38c77ec6daa8a74725da885bcd98/image.png" alt="image.png" width="280" height="373">

The default view is:

* The next upcoming weekend, beginning on the first day of games as defined in Program Administration (typically Saturday)
* All programs, with the slot creation selector defaulting to the first program (typically the core program); if you do not have access to all programs, games scheduled for those programs will still appear on selected fields but without match-up details
* All divisions to which you have access.
* All playing fields (fields may filtered out by clicking on the 'fields' tab)

All of these options are set from the navigation pane at the top right of the Game Scheduler.

### Creating Game Slots

When you first open the Game Scheduler, the **create slots** task tab is open by default:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/367fe7cc157e180d473ccce7680832c8/image.png" alt="image.png" width="750" height="327">

This pane can be used to schedule  a single game, several games on one day, or several games per day for several weeks in a row. You may specify the following options:

* **Date:** The first day on which you want to create slots.
* **Time:** The starting time for the first slot you want to create.
* **Division:** The division to which you want to allocate the slots you create.
* **Number of (length)**: The number of slots you want to create on the date specified, and the length in minutes of the game slot. The default values are set by inLeague for each division.
* **Repeat this schedule for (This Week Only / # of Weekends)**: The number of successive weeks to schedule the 'number of' slots requested on the same field, starting at the same time. For each additional weekend requested, the scheduler will add seven days and start again, i.e. '7 slots of 60 minutes for three weekends' will create 7 1-hour slots on the date requested, then cycle ahead to the same day one week later (e.g. Saturday to Saturday) and create another 7 1-hour slots, and then do so again for the following Saturday for a total of three weekends.
* **Field:** The playing field to be used. Playing fields will only appear on this list if they have been marked as active in the selected competition from the Playing Fields tool under the Administration inLeague menu tab.
* **Pool:** If pools have been defined for the selected division and the game slot(s) being created are intended only for one pool, that pool may be selected here; otherwise 'ALL' will be displayed (indicating that any team in the division may be assigned)
* **Comment:** An optional comment that will appear on the public game schedule **for all slots created.** 
* **Gender-Agnostic**: While all game slots must belong to one division, a **gender-agnostic** slot allows you to schedule teams from another division of the same age group (e.g. a BU12 team into a GU12 slot).
* **Playoff**: A cosmetic indicator that will mark the game as a playoff game on the public schedule. It has no other effect on the system.
* **Points** Count: Games whose points count will be tabulated in the Scores and Standings module for each division (if Scores and Standings are enabled in the Control Panel).
* **Hide from matchmaker** will prevent the matchmaker from populating the slot(s) -- this is useful for scheduling overflow availability or empty slots to help resolve coach conflicts later on.

### Edit Existing Slots -- Quick Edit Pane

Click once on the 'handle' of an individual game (the topmost portion that shows the division and the team assignments, e.g. B6: TBD v. TBD or B6A v. B6B) to open the quick edit pane for that game.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/a90c7a894155fc5f5c884b9f05a91b5b/image.png" alt="image.png" width="558" height="510">

All of a game's properties may be edited from the quick edit pane. Division Directors with access to the game schedule may be restricted to changing only the match-ups, or they may be permitted to change the field, date, or time.  If a match-up has been assigned, the coaches for each team will be displayed.

### Edit Existing Slots -- Drag and Drop

A game's date, time, and location may be changed by clicking and holding the mouse button down on the 'handle' of the game and dragging it to a new time (up or down in the game's current column), a new field (right or left to a different field displayed in the scheduler pane) or a different date (right or left across the thick black line when a weekend or multi-week view is selected.

Note that you can only drag-and-drop a game to a field or a date that is currently displayed on the scheduler. If you are moving several games to a field that currently does not have any games scheduled on it, you will have to use the quick-edit pane to move the first game, which will then cause the new field to appear as a column in the scheduling pane, after which the remaining games can be dragged over to it.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/65ff0deb4f340c2137c1fbf348a90d9e/image.png" alt="image.png" width="532" height="283">

### Deleting Slots

Each game has a small white box with an 'X' in the top right-hand corner of the individual game display. Clicking on the X will change the white X to a red X. Clicking on the **Delete Selected** button in the top navigation pane will delete all slots marked with a red X.

### Bulk Deleting or Updating Slots

If you need to quickly delete several games on the schedule or move several games to a new field, select the **Bulk Select** tab and click **Select Games**. You can then quickly select as many games as you would like to update, and they will appear highlighted on the scheduler. Click **Delete Games** and they will be deleted, or select a new field and **Update** to move all selected games to the new field.

### Voiding Team Match-ups

You may clear all team match-ups within a specified date range by clicking on the **Clear Assignments** tab. You may then specify a date range and a competition, and all games in the currently selected competition and divisions will be set to TBD v. TBD.

## Game Rounds

For most leagues, the concept of a **round** of games is very simple: every team plays once per week or weekend for some number of weeks: a 'round' of games occurs once every seven days from the start of the season. If your league has games every Saturday and Sunday, then the 'round' is 7 days (from Saturday through the following Friday) even if, as a practical matter, all of the actual games occur only on Saturday or Sunday; we indicate the round length as 7 days so inLeague understands that the _next_ round won't begin until 7 calendar days after the previous round starts. The matchmaker uses the concept of rounds to determine how often teams should be scheduled to play. If you schedule your match-ups manually (without the matchmaker), then you may skip this section; round designation is not used outside of the matchmaker.

If your schedule is consistent every week, then the only thing you need to know about rounds is that they will be automatically generated for you if and when you utilize **The Matchmaker** (below).

On occasion, you will want to specify rounds prior to running the matchmaker -- for instance, if your third weekend is cut short and you need the last two games to be added to the fourth weekend, then it is no longer true that "every team plays once per week" - four teams will not play in week 3 and will play twice in week 4. There are two approaches to this scenario, depending on how many games are exceptions to the normal rule:

* If only a couple teams skip a week and play twice the following week, it may be easiest to schedule the entire division as normal and simply move the games involving those teams afterwards
* Alternatively, you may manually specify **all** the rounds for the season in the Game Scheduler by selecting the **Create Rounds** tab. This lets you designate the round to which each and every game slot belongs prior to running the matchmaker.

Begin by selecting the competition, division, and pool for the rounds you wish to specify. A division that contains pools may have rounds specified for each pool, or for the entire division.  On the calendar tool, select the date range for the round or rounds you want to create, and then click **Create New Round**. Click on each game that you want to assign to the round and the game number will be added to the Rounds window. Finally, click **Save Round** and the games you selected will automatically be assigned to that round when you run the matchmaker.

### FAQ:

#### I just created 108 slots but I realized the start time for all of them is 5 minutes off! How can I delete them quickly?

Immediately after you create any slots, an 'undo' link will appear at the top of the scheduler. It will delete any slots that you just created, but it the link will disappear if any other action is taken in the scheduler.

## Generating Team Match-Ups -- The Matchmaker

### Accessing the Matchmaker

The Matchmaker is accessible from the Generate Match-ups link on the top of the game scheduler, or from the Matchmaker link on the Games menu.

### How the Matchmaker Works - Round-Robin 101

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/42ec803a6ff6364b538c56a1bc0c7c03/image.png" alt="image.png" width="379" height="575">

The Matchmaker is an optional tool designed to automate the 'first pass' of assigning teams to slots. It looks at empty slots in a date range that you specify and attempts to schedule each team once each round until every team has played every other team one time, which it calls a complete "round-robin cycle." In cases (like the above example) where there are more weeks in the season than there are teams in the division (e.g. a division with 10 teams needs 9 weeks for a full round-robin cycle; if the season is 11 weeks, it can begin an additional round-robin cycle and will keep trying to make every team play every other team in that range so long as there are empty slots available.)

The Matchmaker works as follows:

* The most common scenario is that every team plays once per weekend and that the desirable outcome is that every team plays every other team at least one time. The default value for one 'round' of games is therefore seven days, typically Saturday-Friday.
* If there are 8 teams in a division, it will use no more than 4 slots in any 4-day period. The round length can be set to 1 day in the event that teams play more than once in a weekend (or any two-day period), or 0 days if teams play more than once per day.
* If any rounds have been specified in the game scheduler for the selected division and competition, then the matchmaker will only use those rounds: it will not try and generate new ones. You may elect to have the matchmaker generate all the rounds for you, or manually designate all of the rounds for the season or the portion of the season that you are scheduling.
* If no rounds have been specified, the matchmaker will automatically assign rounds based on the start date, the number of rounds requested, and the round length. It will register a warning if either of two conditions are true:

1. There are not enough game slots within a single round for every team to play once.
2. There are not enough rounds in the season for every team to play every other team.

* If either of the above conditions are true, the matchmaker will still generate a partial schedule.
* Teams will be assigned slots at different times each week so that no team plays in the same time slot more than once to the extent made possible by the available slots.
* If you have an odd number of teams, the Matchmaker will automatically schedule a Bye each week. You may specify whether you prefer Byes to be the first or last slot of the day. 
* If you have more weeks in the season than you need for every team in a division to play every other team, run the matchmaker twice: if you have N teams, run it first for the first N-1 weeks of the season, and then run it again for the remainder of the season, and it will start matching every team against every other team again and get as far as it can.
* The 'Balance Home & Away' option will attempt to evenly distribute the number of home and away games that each team receives within the specified time frame.
* **Once you click 'Assign Match-ups,' the match-ups are saved in the system** -- if you don't want to keep them, be sure to click the cancel button!

### FAQ:

#### **Q: I don't want each team to play at a different time each week! Is there an option to turn that part off?**

No, but team match-ups can always be edited after the matchmaker has run. The fastest way to achieve this would be to use the game swapper function in the quick edit pane.

#### **Q: Our teams each play once every Saturday. Isn't our round length one day?**

Even though all of your games occur on one day, the round length should be the complete time frame in which every team plays once - that is, each team will play one time and they will not play again until the end of the round. The only time the round length should be lowered from the default is if your teams play more than once per week.

## Publishing Games

### Accessing the Publish Game Function

The Publish Game function may be accessed from the 'Publish Games' link at the top of the games scheduler or the 'Publish Games' item that appears when you mouse-over 'game scheduler' in the Administrators inLeague menu tab.

### How and Why to Publish Games

Games will not appear on the public game schedule or the referee self-scheduler until they have been published.

It is easier to think of divisions or even whole competitions as being published rather than individual games. The idea is that every competition (and, optionally, every division within a competition) has a date through which all games are published. All you do is indicate that you want all games within a competition to be published up through (for example) the end of December, or else only games in BU10 and BU12, and all other divisions through the end of November.

The schedule will always check first for a publication date in the game's division. If it doesn't find one, it will look for a competition-wide publication date. If it doesn't find that, no games will be published.

## Tournament Bracket Scheduling

#### Video Tutorial Series: [Bracket Scheduling](https://youtu.be/3-80pQAikRg)

A **bracket** is a series of games in which the first round is seeded from a pool of teams within the division and subsequent round match-ups are assigned automatically based on the winner of the previous round(s).

The inLeague Bracket Scheduler is an optional tool that facilitates an elimination bracket:

* Within a division, create team pools and assign each team a seed number
* From the Bracket Scheduler, create a bracket by designating the division, the pool, the start date, and the field(s) where games will take place
* inLeague will determine the number of rounds required based on the number of teams in the pool and assign them default names. For an 8-team pool, a three-round bracket with quarterfinals, semifinals, and finals will be generated.
* The bracket scheduler will **either** locate and then designate game slots previously scheduled **or** generate new game slots on the dates and fields specified as belonging to the bracket.

Games belonging to bracket schedules function like any other game: they respect publication dates and appear on the game scheduler UI. They are distinct only in that their team match-ups are assigned either from an initial seed value or from the result of the previous game.

### Bracket Rounds & Pool Sizes (Powers of Two)

Brackets work best with pool containing a number of teams that is a power of two (4, 8, 16, 32, 64): for example, an 8-team pool will have a complete bracket of quarterfinals (all 8 teams play), semifinals (4 teams), and finals (2 teams). An 11-team pool will have a partial, "play-in" round of 3 games with the 6 -seeded teams so that the quarterfinals will contain the 5 highest-seeded teams and the 3 winners of the play-in round.

### Assigning Teams to Pools

Pools may be created and assigned by **Division Directors** (for their divisions), **Game Schedulers**, **Registrars, System Administrators,** and **Program Administrators** with the **Game Scheduler** sub-role. These users will have a **Team Pools** option on the **Teams** menu.

The default display for a division with no pools:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/52eeae1d4ebd7955307b3235e2b16efa/image.png" alt="image.png" width="514" height="600">

To create a pool, assign it a name (which will be visible to the public) and select **Create new pool**. Once created, teams may be assigned to the pool under **available teams**. A team may only belong to one pool for each season, so it must be removed from an existing pool before it can be moved to another pool.

### Seed Numbers

Seed numbers are used to populate the first round of a tournament bracket. Higher-seeded teams will be matched against lower-seeded teams: if a pool has 8 teams, the following match-ups will be assigned:

* Seed 1 v. Seed 8
* Seed 2 v. Seed 7
* Seed 3 v. Seed 6
* Seed 4 v. Seed 5

The lower number (better seed) will be assigned as the **home** team.

**A completed pool with 8 teams in U10-B:**

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/626ebdcb86bdaf2526d1d17ad7f487f8/image.png" alt="image.png" width="579" height="681">

### Creating a Bracket

The bracket scheduler is accessible to **Game Schedulers**, **System Administrators,** and **Program Administrators** with the game scheduler sub-role. It accessible from the **Brackets** menu item under the **Games** menu.

Creating a bracket requires the following inputs:

* **Season, Program, and Division:** Brackets belong to individual divisions for a single season.
* **Pool** (optional): If any pools exist in the division, one must be selected for the bracket. Only teams from the selected pool may be assigned to the game slots for the bracket.
* **Start Date and time of Games for this Bracket:** The first day of games and the start time on each day for this bracket: the scheduler will either look for existing games or offer to create games on this date.
* **Game Length:** inLeague will default to the standard game length for the division selected, but any value may be entered. All games within a bracket will be the same length, but individual games can be edited after the fact.
* **Playing Fields for this Bracket:** The fields allocated to this bracket. The scheduler will look for existing games or offer to create games on these fields.

The following selections will create (but not yet save) a U10B bracket with games beginning on Saturday, November 9th, 2024 at 8:00 AM, using fields CSF and F1.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/53626720750c35614f7193a38da1a5e7/image.png" alt="image.png" width="475" height="783">

### Creating Games vs. Allocating Existing Games

The bracket scheduler can either create brand new game slots and populate the initial seed round, or it can allocate existing game slots on the dates, times, and fields specified. In the below U10B example, no games were created in advance, so each slot in the bracket is designated **Game: Create**. In this mode, the bracket scheduler will start on the day and time specified (11/9/24 at 8:00 AM) and create the first game on the first field selected. It will then alternate between the available fields with a gap of 1 day between the quarterfinals, semifinals, and finals.

The automated game creation mechanism is a **first pass** and inLeague expects that schedulers will use the game scheduler calendar UI to adjust individual games as needed. For example, in a 3-round tournament, if the finals are played the weekend following the semifinals such that there is a gap of 1 day between the quarterfinals and semifinals but 6 days between the semifinals and finals, the bracket scheduler expects that the scheduler will move those two games. The 3-round U10B bracket above will be generated as follows:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/cebdf74fffd900e8a87129f900ba9427/image.png" alt="image.png" width="663" height="801">

Alternatively, all of the games can be created in advance via the regular scheduler or the Excel upload tool, in which case the bracket scheduler will locate candidates for each game in the bracket, as we can see with the below 4-round, U12B bracket whose games were created ahead of time. Here we can see the partial play-in round; the automatic matching in the play-in round and quarterfinals to existing slots; and the option to assign semifinals and finals to other slots. inLeague did not automatically match the semifinal and finals to game slots on 11/9 or 11/10 because it wants one day in between rounds, but this gap can be overridden.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/3afd7777c0bb27aca3907c9b3e64749b/image.png" alt="image.png" width="919" height="882">

Once all of the bracket options have been set, select **Save** and any games marked **Create** will be created and the schedule will be persisted to the database. Bracket games respect game publication dates just as regular games do, so whether or not the schedule is visible to the public depends on the publication dates for the program and division for the bracket.