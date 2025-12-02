<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/3e60bbae81aa05cf92a4ac0f8aae972d/image.png" alt="image.png">

inLeague manages **Programs** (sometimes called **Competitions**) that occur in one more **Seasons**.

A **tournament** is an add-on to a program for a season in which teams outside the league hosting the inLeague instance may sign up to participate, submit coaches, players, and referees, and pay tournament fees or referee deposits.

<!-- toc -->

- [Tournament Hosting Requirements](#tournament-hosting-requirements)
- [Tournament Workflow](#tournament-workflow)
- [Tournament Fees and Referee Deposits](#tournament-fees-and-referee-deposits)
    + [Referee Deposits](#referee-deposits)
    + [Stripe / Merchant Fees](#stripe--merchant-fees)
    + [inLeague Fees](#inleague-fees)
- [Tournament Setup: Initial Configuration](#tournament-setup-initial-configuration)
  * [Before You Begin](#before-you-begin)
  * [Enable the Tournament](#enable-the-tournament)
  * [League Contact Email](#league-contact-email)
  * [Player Roster Submissions](#player-roster-submissions)
  * [Registration Dates and Referee Requirement](#registration-dates-and-referee-requirement)
  * [Local Team Payment Configuration](#local-team-payment-configuration)
  * [Configure Registration Instructions and Completion Text](#configure-registration-instructions-and-completion-text)
  * [Opening Divisions For Registration](#opening-divisions-for-registration)
- [Tournament Setup: Configuring the Registration Form](#tournament-setup-configuring-the-registration-form)
  * [Registration Question Point Values](#registration-question-point-values)
- [Inviting Teams to Register](#inviting-teams-to-register)
  * [Retrieving User Data from Affinity](#retrieving-user-data-from-affinity)
  * [Submitting Payment - Fees and Referee Deposits](#submitting-payment---fees-and-referee-deposits)
  * [Tournament Team Designations - **\[Division\]-\[Region\]-\[Number\]**](#tournament-team-designations---division-region-number)
  * [Submitting Coaches, Referees, and Rosters for a Tournament Team](#submitting-coaches-referees-and-rosters-for-a-tournament-team)
  * [Referee Confirmation](#referee-confirmation)
  * [Submitting Volunteers on behalf of Multiple Teams](#submitting-volunteers-on-behalf-of-multiple-teams)
  * [Submitting Unaffiliated Referees](#submitting-unaffiliated-referees)
- [Managing Tournament Submissions](#managing-tournament-submissions)
  * [Tournament Reporting -- Overview](#tournament-reporting----overview)
- [Scheduling Tournaments](#scheduling-tournaments)

<!-- tocstop -->

## Tournament Hosting Requirements

Tournament hosting is available to all AYSO regions, whether or not they use inLeague for any other functions. **AYSO Regions who are not current customers must contact inLeague Support** (support@inleague.org) **to configure an instance of inLeague at least 3 weeks prior to the start of tournament registration.**

To conduct a tournament using inLeague:

* All players, coaches, and referees who participate in the tournament must be registered with AYSO through an authorized registration provider (either inLeague or SportsConnect) and have a valid AYSO ID. The tournament module cannot register brand new players for the first time.
* All volunteers participating as coaches or referees must have an up-to-date risk status.
* The hosting league must have an inLeague instance with a valid, active Stripe account configured through inLeague.
* A program may have only one tournament per season. A league may have more than one tournament per season, but they must be for separate programs.

## Tournament Workflow

1. The hosting league configures the divisions, fees, and registration dates for the tournament.
2. The hosting league configures the registration form for the tournament.
3. Once registration opens, a tournament team administrator, tournament team coach, or regional commissioner from another league submits registration forms and coach contact information for one or more teams as well as payment for each team.
4. (Optional) Each team submits a slate of referees, if required. This requirement can be prior to team submission (referees must be submitted with the registration form) or after submission.
5. Each team submits their roster of players by entering each player's AYSO ID, uniform number, and last name. Player data is pulled from Affinity to populate rosters.
6. The hosting league approves or drops each registered team.
7. The hosting league schedules games using the approved teams.
8. The hosting league assigns referees to games, or (if preferred) open up the referee scheduler for self-scheduling.
9. (Optional) After the tournament, referee deposits are processed for teams that did not supply referees.

## Tournament Fees and Referee Deposits

Tournament fees are levied **per-team** and may be configured by the hosting league on a per-division basis.

Tournament fees may be paid on-line via credit card, or, optionally, via check sent offline to the hosting league. inLeague does not currently support electronic checks but is evaluating this option depending on the popularity of the tournament hosting module.

Coupons may be issued to discount registration for one or more teams.

#### Referee Deposits

Referee deposits are an optional tournament feature that preserve the credit card used for paying the tournament fee with a 'payment intent' in the amount of the specified referee deposit for that team's division. If the registering team satisfies the referee requirement, the payment is never collected. If the team does not supply the required number of referees or for any other reason at the league's discretion, the referee deposit may be collected (in part or in full) at any time. In the interest of reducing fees, inLeague recommends that the card is not actually charged until the referee deposit deadline as there are no fees associated with a payment intent that is canceled while both Stripe and inLeague fees are collected on a fee that is paid and then refunded.

If your league prefers to collect the entire amount up front and then refund it (this being -- after all -- the traditional meaning of a 'deposit'!) then inLeague recommends adding the amount for the ref deposit to the tournament fee and setting the referee deposit to zero: this way, 100% of the fees are collected by the league and then may be returned to the registered teams on an individual basis. The drawback to this method is that both inLeague and Stripe fees will be collected on the full amount collected from each team, even the league later issues a partial refund.

#### Stripe / Merchant Fees

All credit card transactions made through inLeague for any purpose are subject to prevailing merchant account fees levied by Stripe. The league hosting the tournament is the merchant and these fees are deducted automatically by Stripe when credit card transactions are processed. They are non-refundable. For more information, see the [community guide entry on Stripe fees](inLeague-Platform-Fees,-Stripe-Fees,-and-Refunds).

#### inLeague Fees

**inLeague platform fees for tournament registrations are being evaluated and are subject to change**.

inLeague platform fees are deducted from tournament team registrations paid via credit card automatically as follows:

* **Local** teams belonging to the hosting league pay the standard inLeague fee of **$3 + 3%** of the associated tournament and/or referee deposit fee.
* **Visiting** teams from other leagues pay **$6 + 6%** of the associated tournament and/or referee deposit fee.

**inLeague supports paying tournament fees via paper check mailed to the hosting region; the hosting region is responsible for the platform fees, which are $15 + 6%.** These fees cover the cost of manual reconciliation and invoicing and are meant to encourage payment via credit card.

inLeague will send an invoice for teams paying via check upon the completion of the tournament. Platform fees are due on the tournament fee for the team's division whether or not the team actually pays the fee.

## Tournament Setup: Initial Configuration

### Before You Begin

The program for the tournament must be configured under **Program Administration** and **Seasonal Settings** and **Division Settings** before the tournament module will function:

* Under **Program Administration**: Unless your league's local players register explicitly to participate in your tournament, it's likely that **Has Registration** should be **disabled** and that your tournament program will form local teams from players registered from other programs (e.g. Core or a Tournament teams program). Select the source of registered players for your tournament program at the bottom of **Program Administration**. If your tournament will leverage scores and standings, make sure the values entered for scores and standings wins, losses, and related point information are correct.
* Under **Seasonal Settings**, enter a value for **Season Start** so that the schedule and standings modules will look at the correct dates. The remainder of the **Seasonal Settings** are only relevant to your tournament if you register local players explicitly for your tournament instead of pulling them from another program. If you need regular, local player registration for your tournament, configure it here. (Players from other leagues will not register this way).
* **Division Settings** are the most important: make sure that only divisions relevant to your tournament are marked as active. Division caps are generally not used for tournaments as they do not apply to teams from other regions.

### Enable the Tournament

Select **Tournament Configuration** under the **Tournaments** menu and select the program and season in which the tournament will occur. The season you select is significant for the players and coaches from the **local** league; only the membership year matters for players and coaches coming from other leagues (i.e. it doesn't matter if you're hosting a Spring 2024 tournament and another league wants to sign up a Fall 2023 player or coach; however, your league can only supply players and coaches from the season you select!)

You will be greeted with the default 'no tournament yet' page:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/99afae4901380f8471f05738a37f77de/image.png" alt="image.png">

Select **Enable Tournament** to display the initial configuration options, **Registration Dates** and **Active Divisions.**

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/a4ef1d4f27a83d9373835b2e53a9de3c/image.png" alt="image.png">

### League Contact Email

Tournaments must have a contact email that will serve as the reply-to for registration receipts and which will receive a copy of all tournament registrations.

### Player Roster Submissions

Teams from other regions can submit player rosters by entering the AYSO ID and last name of any player in the AYSO National Association database; inLeague will retrieve their records and use them to populate rosters. If you do not need this functionality, it can be disabled so that registering teams will not be prompted to submit rosters electronically.

### Registration Dates and Referee Requirement

Designate the date and time (in your league's local time zone) when teams from other regions can sign up for the tournament.

Optionally, you may require that teams submit a slate of referees along with their team registration. If this option is enabled, referees must be submitted with the team at the time of registration. If this option is not enabled, referees may be submitted after the initial registration. The default for this option is **disabled** (referees can be submitted after registration)

### Local Team Payment Configuration

The default behavior for tournament registration is that teams from the local (hosting) league do not have to pay the registration fee. They are still required to complete the registration form.

To requirement payments or referee deposits from local teams, enable one or both of the **Local teams subject to** fee/deposit checkboxes. These settings will apply to any teams registered after the setting is changed; it is not retroactive.

### Configure Registration Instructions and Completion Text

Expand the selection marked **Registration Instructions / Completion Text** to edit optional text that can appear either at the beginning or end of the tournament registration process.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/ce47d77d54fd823835abf15b7be4bed5/image.png" alt="image.png">

Every tournament has a landing page after a user enters their AYSO ID and name (or logs in, for returning users). The first step of tournament registration is to select the division for the team being registered. Instructions for the landing page will be displayed prior to division selection.

After payment is submitted, any text or HTML in the second box for **Text Displayed upon Completing Registration** will be shown.

There is additional, configurable text in this section which can be added to the tournament registration confirmation emails.

### Opening Divisions For Registration

The first step of tournament registration is selecting the division for the team being registered, so the hosting league must specify which division(s) are open for registration, the number of teams permitted to register, the registration fee and optional referee deposit amount, and the number of referees that each team must submit.

When a tournament is first configured, no divisions are active and each one must be added. The list of possible divisions is drawn from the list of active divisions under **Program Administraiton --\> Division Setup.** Select **Add a New Division** to specify the fees, maximum number of teams (including local teams), and the number of required referees (if different from the tournament default)

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/cdb3dace72e50ed4265a5b1ee8f1dc83/image.png" alt="image.png">

## Tournament Setup: Configuring the Registration Form

Every team signing up for a tournament must provide:

* The AYSO ID and last name of the person registering the team (these are used to pull their user data from Affinity and to create an inLeague login)
* Team Region (excluding local teams)
* Team City & State
* Team name

To collect additional team registration data, select **Edit Registration Form** and **Add New Registration Form Question/Content**. This utility functions similarly to the player registration questions utility that allows:

* Drop-down (Select) menus with configurable options
* Radio buttons
* Checkboxes
* Text input (single or multi-line)
* Arbitrary HTML (display only)

### Registration Question Point Values

inLeague provides a simple mechanism to assign point values to any multi-select form field (select/drop-downs, radio buttons, or checkboxes). These sum of these point values are assigned to the registering team to capture a simple measurement of the character or quality of the team being registered.

## Inviting Teams to Register

inLeague refers to a user who registers a tournament team as a 'tournament team administrator' (whether or not they may also be the head coach or the RC from their region). Local users may also become tournament team administrators. Tournament team administrators are responsible for:

* Submitting the registration form for one or more teams
* Paying the tournament fee (and optional referee deposit) via credit card or paper check
* If tournament player rosters are enabled, submitting the team roster (which requires the AYSO ID and last name of each player)
* Submitting the AYSO ID and last name of each referee
* Submitting the AYSO ID and last name of all coaches

The URL for your league's tournament registration portal is the 'Tournament Registration' link on your inLeague instance, which is `https://yourInleagueInstance.org/app/tournaments/teams/create` and it does not require that the user have an inLeague account. If they do have one, they can log in first, but visiting users trying to register tournament teams should not go through the regular 'new user' process.

### Retrieving User Data from Affinity

All active AYSO volunteers have records on the Association platform (Affinity). Instead of asking these volunteers to re-enter data they've already provided to AYSO when they register for a tournament, inLeague will look them up using their AYSO ID and their last name. It will create accounts for tournament team administrators (the person doing the registering) by sending a link to the email address on file with Affinity. When the volunteer clicks the link, it will auto-create an inLeague account using data from Affinity.

All users associated with a tournament team registration (team admin, coaches, or referees) must exist in Affinity.

### Submitting Payment - Fees and Referee Deposits

After completing the registration form and adding at least one head coach, inLeague will prompt the tournament team administrator to pay the tournament fee. If there is a referee deposit for the division, the payment method provided for the tournament fee will also be used for the referee deposit if the league later decides to collect the deposit for that team.

If the team administrator is paying by check, they must select the link for paying by check on the invoice page. This will send them an email receipt of their registration and flag the team as registered pending payment, which the hosting region can approve from the tournament team admin function.

### Tournament Team Designations - **\[Division\]-\[Region\]-\[Number\]**

When a tournament team is registered, inLeague will assign it a number based on the division and region of the team. The second U10B team from Region 20 to register for a tournament would be given the designation **B10-20-2**. These teams are 'recycled' each season, such that if a B10-20-2 already exists from a previous tournament in the same program, that team will be used. If one does not exist, inLeague will generate a new team automatically.

### Submitting Coaches, Referees, and Rosters for a Tournament Team

Tournament team administrators must submit at least one head coach during the registration process, and (optionally) the required number of referees.

### Referee Confirmation

Referees submitted as part of a tournament team registration receive an email from inLeague indicating that they were submitted to the tournament. **The referee must confirm their submission by clicking on the confirmation link in that email**. This step is required because referees receive inLeague user accounts that are populated with their personal data from the AYSO Association system; this is not the case for coaches, for whom no confirmation step is necessary.

### Submitting Volunteers on behalf of Multiple Teams

Referees may be submitted along with a team registration or independently, but the same referee can only be submitted once per tournament; two teams may not both submit the same referee.

### Submitting Unaffiliated Referees

Referees may sign themselves up for a tournament independently of a team registration by using the **Tournament Referees** link. Tournament administrators may also do this on behalf of a referee. Unaffiliated referees are still required to confirm their inLeague user accounts through the email sent to their address on file with AYSO.

After completing the registration form and submitting payment, a tournament team administrator can return to submit additional coaches, referees, or players and otherwise manage their submission or submit additional teams. Users who have submitted tournament teams will see a **My Tournament Teams** link when they log in (or you can link directly to it from `www.myILeagueInstance.com/tournaments/teams/listing`.

## Managing Tournament Submissions

Tournament team submissions may be viewed, edited, approved, and dropped from the **Tournament Team Admin** function, which is available to:

* Registrars and System Administrators (all tournaments)
* Competition Managers with the Super Admin role (only tournaments in the programs managed)

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/4241e44f4a3d55f80ed583493831191e/image.png" alt="image.png">The **management portal** for each tournament will show all teams registered for the tournament with buttons to:

* Approve or drop team submissions
* Collect the referee deposit
* View or update answers on the team's registration form
* Run a report of all submitted teams (**Tournament Overview** below)

### Tournament Reporting -- Overview

The **Tournament Overview** function is an administrative, summary view of all teams that can be exported or printed. By default, it will show every team submitted on one line; it can also include each coach or referee on their own lines, as well as detailed answers from each team to the registration form. The tournament overview report is available to registrar and system administrator users as well as Competition Managers with the "super" admin role.

## Scheduling Tournaments

Tournaments are scheduled like any other program, except that the active teams are automatically generated from tournament registrations instead of being managed with the 'add and edit teams' function.

Coaches submitted with the team registration do not receive logins but will appear on team rosters.

Referees submitted with a team registration will receive logins, but they only need to use them if the tournament allows self-scheduling. If the referee schedule is manually assigned, any referee submitted for the tournament will have a corresponding user that can be assigned to any position on the referee scheduler.