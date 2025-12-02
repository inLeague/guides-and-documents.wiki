# Table of Contents

1. [Introduction to Player Registration](#introduction-to-player-registration)
2. [Which Programs Need Registration](#which-programs-need-registration)
3. [Who May Register](#who-may-register)
4. [Registration Fees and Discounts](#registration-fees-and-discounts)
5. [Division Placement and Division Caps](#division-placement-and-division-caps)
6. [Registration Form - Core Questions](#registration-form---core-questions)
7. [Registration Form - Custom Questions](#registration-form---custom-questions)

## Introduction to Player Registration

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/c18c7ba4e68b09926c0c558da2ce7ebd/Player_Registration_Flow.drawio.png" alt="Player_Registration_Flow.drawio">

Once a player record is added to inLeague, they can be registered for one or more programs (also called competitions) every season.

A player registered for at least one program is considered "registered" for the season and all non-waitlisted record are sent to the AYSO Association Management platform.

Players may be registered in any program(s) for which they are eligible each season. There is no limit to the number of programs that may have registration running concurrently. Programs may register players for multiple seasons concurrently, if desired.

## Which Programs Need Registration

By default, players may only be assigned to teams in a program for which they are registered, but programs may be configured to draw their "player pool" from several places. Consider an example league that has a Core Program and a Tournament Program. The Tournament Program may be configured to draw players from:

* (Default) Players explicitly registered for the Tournament Program
* Players registered for any program
* Players registered for the Core Program
* Players who satisfy a custom eligibility rule

If our Tournament Program is a season-long (or longer) program with a player pool distinct from the Core Program, it might have its own program registration and fee structure. If it's just a one-off Thanksgiving Week Tournament and not a whole separate program, it might not have a standalone registration form and simply draw from players registered for the Core Program.

The "correct" solution is the one that collects the information you need with the fewest barriers to registration. [inLeague support](mailto:support@inleague.org) is happy to assist with registration setup!

### Describe Your Program

When families go to register players, they will see a 'menu' of each program for which they might have an eligible player. **It is imperative that you describe each program in the Program Administration section** as otherwise the menu will have the program name and no other information. For example, if you have a Core Program and an AYSO VIP Program for special needs players, it's a good idea to briefly cover the distinction in the program description under **Program Administration** so families know where to go.

## Who May Register

Eligibility for Program Registration is governed by a combination of registration dates, invitation lists, and/or eligibility rules.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/4474221aaeca0f58da1ad0d35e31cd5e/Screenshot_2022-03-27_113711.png" alt="Screenshot_2022-03-27_113711">

### Default Configuration: All Players Eligible when Registration is Open

The default configuration for all programs is that every age-eligible player may register once registration opens on the designated date and time. **Every Program has separate Registration Start and End dates**. (Prior to 2022, these dates were global for each season rather than per-program).

Registration may be restricted by disabling the **Default Eligibility** option in the Competition Administrator.

### Restricted Registration: Invitations, Name/DOB, or Eligibility Rules

Programs that do not have **default eligibility** have three mechanisms to designate eligible players. Any player satisfying ANY of these three mechanisms will be eligible to register.

1. **Name and DOB**: Each program maintains a list of last names and dates of birth. Any player whose last name and date of birth matches an entry on this list may register. This is the recommended mechanism for any program that has new players, since the player record does not have to exist in inLeague at the time
2. **Explicit Invitation**: You may search for a player and select a specific record. The only reason to prefer this method over Name & DOB is that you can easily look up a player that already exists in the system whose name you know but whose date of birth you do not.
3. **Eligibility Rule**: Any player in the result set of any child-based (not registration-based) report in the Report Center may register. If eligibility is determined by numerous factors and maintaining a list of every individual isn't practical, an eligibility rule is a great way to catch a lot of players all at once. Exceptions can then be made using one of the other two mechanisms. **Eligibility rules auto-update every three hours.**

#### Restricted Registration: Ignore Dates if Eligible

Every competition has an option to ignore registration dates for players who are eligible via one of the three above mechanisms. This option can allow player-based (rather than family-based) "priority registration", or to permit individual players to register outside of the usual registration window without having to re-open registration for everyone.

#### Restricted Registration: Bulk Invitations

The options available under Program Administration are geared towards inviting individual players. To invite several players at once, the report builder has an option available on the result set of any 'All Children' report on 'show bulk operations' that will forward the selected results to an eligibility utility and quickly approve all invitations.

## Registration Fees and Discounts

Registration fees are maintained by inLeague but may be updated with two business days' notice. Fees can be modified based on a number of factors:

* The program being registered for
* The date of registration ("Early Bird")
* The age of the player being registered
* Whether the player is new or returning
* Whether the player has registered siblings
* The value of a question on the registration form (core or custom)

To review or update your fee schedule, please send a request to support@inleague.org.

### Scholarship

The [legacy Scholarship System](inLeague-Community-Guide) is supported by the 20th Anniversary Edition registration platform. Scholarships may be assigned to individual players or to families. The mechanism for doing so will migrate to the new player and user editors, but until it does, the legacy functions will continue to work.

### Coupons

inLeague has added support for registration coupons to our fee processor. We anticipate that administrative tools to manage available coupons should be completed by the Fall of 2022.

## Division Placement and Division Caps

### Age Calculation

For every season, players are assigned an **AYSO Age** that is their "effective age" for a given membership year based on the cutoff used by the league.

**Cutoff Dates** are one of:

1. (Most leagues) **Full Year Calendar**: December 31st of the Registration Year (e.g. 12/31/22 for Fall 2022). This is the AYSO "standard" (as of 2016).
2. **School Year Calendar**: July 31st of the Registration Year. This makes players born on or after August 1st effectively "younger" by one year.
3. **Season Start Date**. For the youngest divisions (playground), it is possible to use the season's start date, e.g. "any player who turns 3 by the time the season starts." This requires additional configuration on the inLeague side; please contact inLeague support.

### Division Placement

Division placement is determined by the active, gender-appropriate division whose age cutoff is greater than the player's age as of the cutoff date for the registration year.

Division gender configurations currently supported by AYSO and inLeague:

1. (B)oy Divisions (B Division, **Force Co-Ed** is false)
2. (G)irl Divisions (G Division, **Force Co-Ed** is false)
3. (C)o-ed Divisions (B Division, **Force Co-Ed** is true)

**Example**: If a boy born on December 1, 2017 registers for the Fall 2022 program with a December 31 cutoff, inLeague will determine their **AYSO Age** as **5** (2022 - 2017) and look for the first division whose age cutoff is greater than 5 that admits boys (typically **U6B**).

**Example 2**: If a girl born on December 1, 2015 registers for the Fall 2022 program with a December 1 cutoff, inLeague will determine their **AYSO Age** as **7** (2022 - 2015) and look for the first division whose age cutoff is greater than 7 that admits girls.

* If a **U8G** division exists, inLeague will use that;
* If no **U8G** division exists, inLeague will first look for a **co-ed U8** division
* If no co-ed U8 division exists, inLeague will look for a **U9G** division (and so on: U9 co-ed, U10G...) until it finds one. If no division is found, the player will not be permitted to register.

### Division Caps

Every division in every program may have a cap placed on the number of players that may register for that program, and then an action to be taken when the cap is reached:

**1. Close Division** - no players may register once the limit is reached **2. Waitlist** - registrations will be accepted but their status will be set to waitlisted once the cap is reached **3. No Action** - Nothing happens when the cap is reached.

**Division caps are unique to each program in each season**. Fall 2022 Core registration may have different caps than Spring 2023 Core registration, which may have different caps than Spring 2023 Travel registration, and so on.

Division caps are configured in the **Competition Administrator** under **Division Settings**:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/1e6701209a121bbd3da780179fbed5c8/image.png" alt="image">

Note that the caps are enforced prior to the payment phase in the registration process, but only paid registrations are counted against the cap. It is possible, but unlikely that multiple players may "pass" the cap simultaneously and be permitted to register.

## Registration Form - Core Questions

The 'core' AYSO registration form consists of the following questions:

* Player's school & grade
* Player's height and weight
* Player's medical insurance carrier
* Does the player have any disabilities/injuries/limitations/allergies, and if so, what are they;
* Doctor's contact information (optional)
* Emergency contact name and number
* General comments (optional)

Additionally, some questions may be enabled from the control panel (e.g. select a day during the week when your player cannot practice).

## Registration Form - Custom Questions

Leagues may add custom content or questions to their registration forms from the **Utilities** menu under **Registration Configuration**.

Custom content may be:

* Text / HTML only
* A text input
* One or more checkboxes with text
* A multiple-choice option with radio buttons
* A multiple-choice option as a dropdown select box

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/213522c92074ebe2809cba6a880e4949/image.png" alt="image">

### Custom Question Restrictions

Custom content is typically **gated** (restricted) so that it only appears based on:

* The season of the registration
* The competition being registered for
* A built-in, predefined condition (e.g. 'players under 5')
* The value of a custom field on the player record

Multiple-choice options like radio buttons and drop down menus may have restrictions placed the question and on individual responses. Question options may have a different set of restrictions than the parent question, or no restrictions at all, but they will only appear if the parent question appears.

### Disabling and Deleting Custom Registration Questions

When registration custom items are disabled from the registration configuration utility, they are preserved in an archive so that any associated data is not deleted. Disabled questions can be viewed from the registration configuration tool.

Questions that have no response data (e.g. a question you just added) may be deleted outright. Once a custom question has even one response, it cannot be deleted.