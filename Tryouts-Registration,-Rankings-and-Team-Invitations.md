

<!-- toc -->

  * [Setting up an Invitation-Only Program](#setting-up-an-invitation-only-program)
      - [Permissions Required](#permissions-required)
      - [Initial Configuration: Program Administration](#initial-configuration-program-administration)
      - [Seasonal Settings](#seasonal-settings)
      - [Division Settings](#division-settings)
    + [Creating Tryout Dates](#creating-tryout-dates)
      - [1. Configure Signup Form Questions](#1-configure-signup-form-questions)
      - [2. Define Tryout Locations (Event Venues)](#2-define-tryout-locations-event-venues)
      - [3. Define Tryout Dates](#3-define-tryout-dates)
- [Signing Up for Tryouts: The Landing Page](#signing-up-for-tryouts-the-landing-page)
- [Before Tryouts: Create Teams and Assign Coaches](#before-tryouts-create-teams-and-assign-coaches)
- [Assigning Pinny Numbers](#assigning-pinny-numbers)
- [Tryout Ratings](#tryout-ratings)
- [Inviting Players to Teams](#inviting-players-to-teams)
      - [Inviting Players Not in the System](#inviting-players-not-in-the-system)
- [Tracking Invitation Status](#tracking-invitation-status)

<!-- tocstop -->

The inLeague Tryouts Registration, Ratings, and Invitation system is intended for competitive programs with one or more of these characteristics:

* Players must register for and attend tryouts to determine eligibility to register for the program
* Participants receive tryout rankings/ratings from coaches in the program to determine whether the player is invited
* Players may be invited to register for a specific team, such that they will be assigned to that team immediately upon registration
* A significant number of parents (new users) in the program may not otherwise participate in any other program hosted by the league, such that they are creating accounts specifically to register for tryouts and the regular, "register now" new user flow is not appropriate

We can set up one or more Tryouts events once we've configured the program.

## Setting up an Invitation-Only Program

#### Permissions Required

Registrar or System Administrator permissions are recommended for the initial configuration. Individual tryout dates can be managed by the event contact (the user whose email login matches the event contact email) or a user with event administrator permissions, and program managers with the **payment admin** role can track payments and issue refunds once registration has started. Program managers with the **player admin** role can manage eligibility (who can register) and any head coach assigned to a team in the program can issue tryout ratings.

#### Initial Configuration: Program Administration

Under **Program Administration**, ensure that **Has Registration** is enabled but **Default Eligibility** is disabled: this tells inLeague that the program allows player registration but that it is open only to those players who have been invited. If you rate or rank players during tryouts, enable **Has Tryout Ratings** as well and indicate whether coaches should be able to rate players only in their division(s) (the default) or all divisions.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/14ac74af32ae431fba69c7b753b6b937/image.png" alt="image.png" width="940" height="294">

Review the **Hide if Ineligible**, **Enable Birth Certificate Collection**, **Require Player Photo, Skip Volunteer Signup During Registration Flow**, and **ACH Payments** options on this page as these all impact the registration process.

#### Seasonal Settings

Consider the **Ignore Dates if Eligible** option, which allows an invited player to register at any time once they are eligible regardless of the regular registration dates. If this is option is disabled, an invited player may only register during the regular registration window defined by **Registration Opens** and **Registration Closes**.

As with any other program, review the **Default Refund Holdback** and **Waitlist Mode.**

#### Division Settings

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/762acb27bdbe5469e161c867a49d7150/image.png" alt="image.png" width="837" height="51">

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/e9b5f7e29375385bab154db812865e87/image.png" alt="image.png" width="918" height="101">

Individual tryout dates and times are shown to families based on the division(s) selected for the tryouts, and the players' potential division assignment is determined by the nearest age group whose cutoff is greater than their age.

* Ensure that every division for which you will be holding tryouts is **Active**
* Any co-ed divisions should be marked as **Force Co-Ed: Yes**

### Creating Tryout Dates

#### 1. Configure Signup Form Questions

Tryouts use the Event Manager for scheduling and enrollment; inLeague recognizes any event whose **category** is Tryouts as flagged for use with this system. The default behavior of the event manager is that it collects signups but nothing else: families are prompted to create accounts and add their players to their family profile if they have not already done so, so inLeague already has names, dates of birth, and contact information; but if you need to ask additional questions for tryouts (or any other event), define the questions first under the **Event Questions** menu option.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/c13cd70a63fd3dc096896941eafd49c8/image.png" alt="image.png" width="903" height="393">

#### 2. Define Tryout Locations (Event Venues)

Select the **Venue Manager** option from the nav menu and define each location where tryouts will be held.

#### 3. Define Tryout Dates

Create an event for every **instance** of tryouts: every unique time and date and player roster should have its own event. Considerations in creating tryout events:

* Each division may have more than one tryouts event and families can sign up for any of them from the events menu; the link in their family profile will always go to the first available (earliest) event
* A single tryouts 'event' can host multiple divisions, provided they are intended to all sign up for the same time and the same date.
* The user whose email matches the **event contact email** can add or remove players to the event
* Families must create user accounts and add players to their family profile before signing up for an event; there is a special landing page for tryouts registration that will take them through this process before tryouts registration (see below)

Create tryout dates by selecting **New Event** from the navigation menu and indicating the following options:

* **Event Season** is used to determine the appropriate age group / division for each player, so this should line up with a season whose Registration Year (Membership Year) matches the season in which they will be playing.
* **Event Program** is the program for which players are trying out and governs all of the related registration and ranking settings
* **Category** must be **Tryouts**
* **Event Signup and Fees** should be **Players Only**
* **Limit to Families of players registered in** and **Limit to players registered in** should both be blank unless you intend to restrict tryouts participation to players already registered in another program
* **Limit to children in division** should list the division(s) applicable to this particular tryout instance; ctrl-click to select multiple divisions.
* **Maximum attendance** should have a value if there is a limit to the number of players who can sign up
* **Text to include in confirmation emails** can contain custom text that will be emailed to each family when they sign a player up for this tryouts event
* **Select any custom questions to display** is where you will link this tryouts event with any custom questions you defined in step 1.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/58a96936ad48f16b03477c300b6c005a/image.png" alt="image.png" width="856" height="708">

# Signing Up for Tryouts: The Landing Page

When directing families to register for tryouts, use the below link rather than the standard inLeague login page. This portal will direct new users to tryouts (rather than player registration):

URL: (your inLeague instance)**/app/tryouts/selectTryout** (e.g. https://ayso418.inleague.org/app/tryouts/selectTryout)

Note that while this portal appears identical to the regular inLeague welcome / landing page, users who already have accounts will be taken directly to the tryouts index. Users who need new accounts will be guided through creating a parent account, adding their children, and then signing up for tryouts. This page is also accessible from the **Tryouts** link in the main navigation:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/6f8638a6134ae4cfbd3336ef03cbf1d2/image.png" alt="image.png" width="391" height="287">

# Before Tryouts: Create Teams and Assign Coaches

If your league uses tryout ratings, inLeague has to know who the program coaches are so that they can supply the ratings. 

1. Make sure each division that has tryouts has at least one active team (under **Add / Edit Teams**)
2. Every coach who will be submitting tryout ratings must either be a head or co-coach\* of one of those teams or else a program manager with the player administrator role. Assign coaches through the **Coach Assignments** utility.

\* Before a user can be assigned as a head- or co-coach, they must have completed volunteer registration and received a background check. **A user cannot be assigned as a coach if their background check is incomplete** (even if your league relaxes the requirement for a background check to **assign** the coach, they will not be able to supply ratings until it is complete)  inLeague recommends having all coaches complete the volunteer registration process at least a week before tryouts begin so that nobody is waiting on their registration to be processed before they can input ratings.

# Assigning Pinny Numbers

Tryout ratings are anonymous and submitted according to the player's pinny number. Before coaches can rate players during tryouts, an administrator with one of the following permissions must assign pinny numbers:

* Registrar
* System Administrator
* Event Administrator
* Player Administrator
* Program Manager (player administrator role)
* The event contact (by email address) for a specific tryout

Pinny numbers can be assigned from the **Tryouts** menu item (Admin view) or the event roster of an individual tryouts event.

Pinny number values can be any alphanumeric value (letters and numbers).

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/fe18dfabd40222cfdfe45636163a7782/image.png" alt="image.png" width="900" height="502">

# Tryout Ratings

Once pinny numbers are assigned, any head or co-coach assigned to a team in the program can submit tryout ratings for each player in their division. **Every coach's ratings are independent of all other coach's ratings** so every player can receive multiple ratings.

**Tryout ratings are numerical, whole numbers** and may range from 1-100 but leagues may use whatever scale is desirable, except for fractional values. 

Coaches in programs that have tryout ratings enabled can submit them from the **Tryout Ratings** menu item, where they will see an anonymized list of players and pinny numbers. Each player can have a rating and a comment submitted (along with a text-to-speech button for use on the field).

# Inviting Players to Teams

There are several mechanisms to indicate that a player has been invited to the program and is eligible to register and pay. **Inviting a player to a specific team** **is optional** but if a team is indicated, the assignment will be completed as soon as the registration is submitted. 

These mechanisms allow for inviting a player to a specific team, along with an email address to receive the invitation:

* **Directly from Tryouts:** Drag and drop

<img alt="image" src="https://github.com/user-attachments/assets/0f60dce3-52b5-4d7e-8154-419d47ac7b8d" />

League administrators can drag and drop players directly from the tryout ratings admin view to a team on the right-hand column.

* **Single players: Program Administration --\> Eligibility (Players):** Add individual players under '**search for players to make eligible**' 

  <img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/afa8a9470151ac9bc437fa972a982821/image.png" alt="image.png" width="807" height="291">
* **Bulk invitation: Program Administration --\> Eligibility (Players):** Upload a spreadsheet with multiple players. Download the blank template and ensure that the player name and DOB match the inLeague record. If inviting players to specific teams, enter the **team designation** (the short field from **Add / Edit Teams**) in the **team** column and make sure the **division** column is populated with the division name used by inLeague (either the cosmetic name or the internal name from the division manager)

#### Inviting Players Not in the System

Any player signed up for tryouts will exist in the database and can be added through one of the above mechanisms. Players who did not attend tryouts but still need to be invited can be added with their last name and DOB only under the **Add Players by Last Name & DOB** widget on the player eligibility page.

Note that players invited in this manner cannot be associated to a specific team and any team assignment must be made manually after the player is registered.

# Tracking Invitation Status

A summary of who among the eligible players has registered is available under **Program Administration --\> Invitation Status**.