> [Community Guide Index](inLeague-20th-Anniversary-Edition-Community-Guide)

Release notes and future development plans for the inLeague Youth Sports Management Suite.

# Table of Contents

1. [Development Roadmap](#development-roadmap)
2. [System Updates & Release Notes](#release-notes)

## Development Roadmap

inLeague is required to maintain integration with third parties (AYSO, Affinity, Stripe, Sterling, and others) and this roadmap refers exclusively to development we undertake when those obligations are satisfied. Additionally, other features not listed below may be implemented.

1. **2027:** Playmetrics integration, inLeague MCP, API Application Support & TOS
2. **Fall 2026:** Web site builder widgets with the inLeague API; complete migration from inLeague classic; 1st-gen inLeague AI tools
3. **~~Summer 2026:~~** Back-end technology stack update for all inLeague services, migration of several utilities to the 20th anniversary app, and referee statistics
4. **~~Spring 2026:~~** Volunteer registration customization, web site builder, Email Manager rewrite
5. **~~Fall 2025:~~**\~\~ Automated team assignment algorithm improvements, Event manager upgrades,\~\~ updates to the tournament hosting module, enhanced tryouts / account creation flow, and the Report Builder.
6. **~~Spring 2025~~**~~:~~ ~~Invoice template migration to the 20th anniversary app and ACH Direct Debit Support. Practice Scheduling. Coach Assignments tool migration.~~
7. **~~Early 2025~~:** Registration, Event signup, and Tournament Fee Support for Stripe ACH / electronic check payments.

This section summarizes all of the enhancements and bugfixes to the inLeague platform made since May of 2022. Development on the legacy platform shifted to the 20th Anniversary Edition in the Fall of 2020. The development history of the legacy platform that took place from 2002 - 2020 has been archived.

### Release Notes

### Version 2027.12.1

- **(New Feature: Karlin Assistant)** A support assistant is available from a button in the app header to league administrators: it answers questions from inLeague's documentation and the league's own records, cites what it used, and can send the conversation to inLeague support as a ticket. Each league turns the assistant on in its Control Panel.
- **(Enhancement: Credit Registration Fees to Invited Team)** A new program option credits a registration fee paid by a player who holds a team invitation to that team's balance in the team payments ledger.
- **(Enhancement: Division Statistics)** The division statistics portlet compares the season against the same season last year, both as of the matching date and at season end, and counts registered, waitlisted, and dropped players against the program selected.
- **(Enhancement: Referee Statistics)** Referee statistics adds an individual view, so referees and schedulers can review one person's record, and every statistics view now has a season selector, including "All".
- **(Enhancement: Report Builder)** Season pickers include seasons that are open for registration, so a spring season can be reported on while fall is still being played.
- **(Enhancement: Match Report)** Division coordinators can run the Match Report for games in their own divisions.
- **(Enhancement: Referee Reports)** Standard referee reports reach back two seasons, so a season can be compared with the same season in either of the two prior years.
- **(Enhancement: Invoices)** Discount lines name their source - "Scholarship - 25%", "Scholarship - $50.00", or "Coupon: CODE" - instead of a generic discount label, and keep that description after the scholarship or coupon is deleted.
- **(Enhancement: Tournaments)** Tournament hosting settings can allow assistant coaches and team administrators, and not only head coaches, to register local teams.
- **(Enhancement: User Merge)** Merging two users now has a review step that names the email that will sign in afterward, offers to merge in the other direction when the discarded email is used in other leagues, and asks which details to keep wherever the two records differ; parent 1 of a family with no children can now be merged away.
- **(Enhancement: Photo and Publicity Consent)** The consent answer appears in the player editor and can be corrected there, is carried over when registrations are cloned, and is sent to AYSO with each Area's own answer codes; the Control Panel setting is locked off for leagues outside California.
- **(Enhancement: Player Ratings)** Leagues can now let assistant coaches rate players for their own teams.
- **(Enhancement: Unified Login)** A claim form, or an AYSO lookup during tournament team registration, that finds an existing login now offers sign-in on the spot instead of a form that would fail later.
- **(Enhancement: Passwords)** New passwords must be at least 10 characters; existing shorter passwords still work.
- **(Enhancement: Registrar Dashboard)** The "WL (pending payment)" figure links to the Waitlist Manager.
- **(Bugfix: eAYSO Roster)** Team administrators and assistants appear in the correct sections of the printed roster; team administrators were being listed as Team Coach.
- **(Bugfix: Chief Referee)** Chief referees can open the Report Builder again, and their Match Reports and score entry are limited to their own divisions.
- **(Bugfix: Tournament Invoices)** A team whose registration was canceled and registered again gets a fresh registration invoice instead of an error, and keeps its existing referee deposit invoice instead of a duplicate.
- **(Bugfix: Tournament Registration)** Player lookups match names that differ only in apostrophe style.
- **(Bugfix: Registration Questions)** The registration questions list shows the programs a question is linked to instead of "All Programs" for all-season questions.
- **(Bugfix: Registration Editor)** Saving a registration no longer fails when an optional question is left blank.

### Version 2027.11.1

- **(New Feature: Unified Login)** inLeague user accounts now share one set of sign-in credentials per person. Users with accounts in multiple leagues will be prompted to combine them under a single login with one password (or Google login) and one MFA method. 
- **(New Feature: Email Validation)** Changing the primary email (also the sign-in email) sends a confirmation link to the new address; the change takes effect when the link is opened, and a pending change can be cancelled from the user editor.
- **(New Feature: API Applications and Terms of Service)** API keys now belong to registered applications, which have a name, description, and purpose. Users must accept the API Terms of Service. 
- **(New Feature: Photo and Publicity Consent)** A Control Panel setting (required for California regions) adds a required registration question asking whether AYSO may use the player's photos, videos, name, and quotes. Players who decline are marked with a crossed-out camera on the official team roster.
- **(New Feature: Ref's Roster)** Referees with a confirmed assignment can open a Ref's Roster for the game showing both teams' players and jersey numbers.
- **(Updated/Migration: Clone Registrations)** The registration cloning tool has moved from inLeague Classic: copy registrations from one season into another season of the same membership year. Cloned registrations are active but unpaid, so families do not register or pay again; teams and volunteer assignments can be cloned with them. 
- **(New Feature: Event Roster Columns and Tryout Ratings)** The event roster has a per-user column chooser — core columns stay visible and preferences persist per user — and tryout ratings are now visible to event administrators, player administrators, registrars, and system administrators.
- **(Enhancement: Game Scheduler)** The schedule calendar shows a count of games whose time overlaps another game on the same or a related field.
- **(Enhancement: Volunteer Points)** The Assign Points page loads faster and its division filter lists only divisions with eligible teams.
- **(Enhancement: Report Builder)** New volunteer data and filters: underqualified coach (license below the team's division age), AED certification, volunteer certificate dates and expirations, and photo/publicity consent; registrations can be filtered by payment plan. Mentor status can now be bulk-updated from a volunteer report.
- **(Enhancement: Email Manager)** Added "Coaches (Head and Assistant Coaches)" and "Coaches and Team Administrators" recipient groups for team emails.
- **(Enhancement: Tournaments)** Tournament registrants can declare an intent to pay by check, shown as "Complete, awaiting payment (intending to pay by check)". Hosts can now delete a recorded check payment, returning the team to awaiting payment, and pay by check is offered only when the registration has an invoice.
- **(Enhancement: Volunteer Certifications)** Provisional certificates can be created with an optional expiration date, the user editor shows an Expiration column, and certification data (including expiration) is available in the Report Builder.
- **(Enhancement: API)** The family-users, user search, volunteer, and volunteer certification endpoints accept `modifiedSince` (yyyy-mm-dd HH:nn:ss) to return only records changed at or after that time.


### Version 2027.10.2

- **(New Feature: Simplified Mobile View)** A new streamlined view for phones and the inLeague mobile app, built around coach and parent functionality: upcoming games and practices (with RSVP), messages, field status, and more, plus focused screens for coaches (rosters and reports, score entry, player ratings) and referees (scheduler signups, match reports, and points), with picture day times and volunteer point allocation included. "Regular" inLeague functionality remains available (toggle back and forth).
- **(New Feature: Tournament Administration)** Under Team Management, a link has been added underneath the Actions button to take coaches/team administrators directly to the checkout page for easier payment.
- **(Enhancement: Tournament Team Status)** Additional statuses for paying by check -- 'Payment received but not yet approved'
- **(New Feature: Area and Section Playing Fields)** Playing fields can now be shared on the Area- and Section-level with other leagues see the owning league's bookings as busy, and the field is editable only by its owner. 
- **(Migration: Registration Projections)** An updated Registration Projections report compares year-over-year registration, drop, and waitlist counts by program with team forecasts.
- **(Enhancements: Referee Scheduler)** Conflict indicators for a referee's child now specify the side — home, visiting, or both — instead of a generic Conflict badge.
- **(Enhancements: Weekend Referee Report)** The report can now cover multiple competitions at once and be filtered to specific field regions, with the region selection remembered.
- **(Enhancements: Report Builder)** Volunteer reports can now select and filter by mentor status, and team reports can include each team's assigned referees and family referees (per season).
- **(Enhancements: Volunteer Points)** Allocating points to teams now uses team cards — each showing your role, the points you've earned for it, and the team's totals — with each game and activity credit listed.
- **(Enhancements: Payment Plans)** Payable invoices now list your open payment plans, each with an "Update payment method" action that updates the card on the plan's remaining schedule.
- **(Enhancements: Team Roster)** The team roster page is reorganized into clear sections — Roster setup, Printable official rosters, On-screen team reports, Game day, and ID cards.

### Version 2027.10.1

- **(Retired: inLeague Classic)** inLeague Classic is retired effective 10/5/26 — all remaining functions have been migrated to the 20th anniversary app. 
- **(Updated/Migration: User Editor tabs)** User editor and user custom fields tools migrated to the 20th anniversary app.
- **(Updated/Migration: Clone Schedule)** The schedule cloning tool has been migrated to the Game Scheduler. Copy all games in a program (optionally limited to one division) from a source date range onto a future range beginning at the target start date — optionally keeping the same team match-ups and including comments — with a preview before committing.
- **(Updated/Migration: Scores & Standings)** Program scoring settings have moved to the new Scores & Standings tab: the maximum goal difference per game, the score type, and the tiebreaker order — each tiebreaker can be enabled or disabled and reordered, including score-modifier categories as tiebreakers.
- **(Updated/Migration: Score Modifiers)** The legacy score transactions page has been replaced by Score Modifiers — manage the categories and types (label and point values) used for score adjustments per program.
- **(Updated/Migration: Email Preferences)** The email opt-out tool has been migrated to a public Email Preferences page, reachable from links in league email. Opting out stops nearly all league email and takes effect immediately; unsubscribe links for addresses that aren't user accounts (e.g. secondary contacts) are handled as well.
- **(Updated/Migration: Authorization Center)** The Authorization Center has been migrated from inLeague Classic (webmasters). Review all system roles and program-level access assignments with user counts, open any of them to see who holds it and who assigned it, and revoke roles and program assignments individually or in bulk.
- **(Updated/Migration: Donations & Sponsorships)** Donations and sponsorships have been migrated to a public page: choose a category or sponsorship level, set an amount, optionally give anonymously, and pay by card or ACH. Categories and the donation/sponsorship flags are managed from the Control Panel, and the navigation entry reflects what the league has enabled (donations, sponsorships, or both).
- **(Updated/Migration: Division Standings)** Division standings have moved to the 20th anniversary app at a public page — per-program/division/season  date range to see rank, team, games, and points, plus volunteer points, goals, goal difference, adjustments, and tiebreaker details where the program uses them (with coach names when logged in). The page is linked from the game schedule, and legacy rankings URLs now redirect to it.
- **(Updated/Migration: API Documentation)** Interactive API documentation has moved into the 20th anniversary app with improved code examples.
- **(Updated/Migration: Automatic point allocation)** The automated volunteer/referee point allocation tool is now available in the 20th anniversary app with options to allocate points evenly or to the teams needing them most.
- **(Enhancements: Referee Scheduler)** Referee scheduler 'All Programs' option is now the default, instead of showing only one program at a time. Program filter similar to the division filter allows multi-select.
- **(Enhancements: Referee Management)** Referee Management columns are now sortable, and referees show their number of games — total and for the selected season.
- **(Enhancements: Practice Scheduler)** Practice scheduling options now include Saturday and Sunday; the Assign tab is offered in more situations, at-capacity messages are clearer, and assignment options sort by team.
- **(Enhancements: Report Builder)** Volunteer reports gained a Date of Birth field and a Referee output group with games-per-season and games-total counts.
- **(Enhancements: Report Builder)** A saved report's "Show API Endpoint" action provides the POST URL and JSON body for retrieving the report through the API with an API key.
- **(Enhancements: Email Manager)** Inline images are now supported when composing email — images embedded in the message render inline in the preview and in recipients' inboxes.
- **(Enhancements: Email Manager)** The Team Staff recipient lists now include every volunteer assigned to a team — coach titles, youth coaches, and other volunteer assignments such as team referees.
- **(Enhancements: Weekend Referee Report)** The report can now be sent as any email address on the sender's account (primary by default), with the chosen sender shown in the preview.
- **(Enhancements: Program Registration)** Program Administration now includes a Program Registration Summary — whether registration is open, with registration dates, waitlist behavior, and division placement details.
- **(Enhancements: Tournaments) Creating a tournament can deactivate the program's existing teams in one step for a clean slate (teams recycle and set active as they register).**
- **(Bugfix: Referee Scheduler)** Mentor slots now enforce mentor status — referees who are not mentors can no longer sign up for a Mentor slot and are prompted to contact their referee administrator.
- **(Bugfix: Weekend Referee Report)** Games locked from referee signups no longer appear in its assignment listings.

### Version 2026.9.3

- **(Updated/Migration: Picture Day)** The team event and picture day scheduling tools have been migrated from inLeague Classic. Administrators schedule team and free-text appointments on a day-by-day timeline — coaches and that day's games are shown with each team while assigning — and publish the schedule; a Picture Day Times page lists published appointments ordered by team or time.
- **(Updated/Migration: Coach Feedback)** The coach feedback tool has been migrated from inLeague Classic. Parents rate their child's coach on five questions (one rating per parent, coach, team, and season); division directors, volunteer administrators, and webmasters can review season rating reports, and volunteer administrators and webmasters may open individual comments.
- **(Updated/Migration: Volunteer Points)** Awarding volunteer points has been migrated from inLeague Classic. Volunteer administrators and registrars can award points to one user or many at once — point categories carry default values, plus date and comments — including sending selected users directly from an event roster; each user's award history appears on a new Volunteer Points tab in the user editor.
- **(Updated/Migration: Referee Management)** The "Quick Ref" referee management tool has been migrated from inLeague Classic. Referee administrators review referees who volunteered for a season — with division and region filters, certifications, and risk status — and can update mentor and referee scheduler flags or deactivate season volunteer preferences; only edited rows are committed, and chief referees are limited to their divisions.
- **(Updated/Migration: Player Editor)** The player editor's system log has been migrated to a new System Log tab, listing the player's log entries for registrars, webmasters, and inLeague staff.
- **(Updated/Migration: Scholarships)** Scholarship management has been migrated into the 20th anniversary app: a Scholarship Data tab in the player editor manages per-player scholarships, and a Scholarships tab in the user editor manages family-level scholarships — a percentage or fixed discount applying to registration, team payments, and events, with optional expiration.
- **(Enhancements: Picture Day)** The scheduling timeline supports configurable hours and interval (1–60 minutes, persisted league-wide), a configurable number of appointments per time slot (Control Panel), rich-text notes displayed with the schedule, and a "next available slot" helper.
- **(Enhancements: Coach Feedback)** A new per-program "Coach Feedback Alerts" option reminds parents on the dashboard when coach feedback is pending.
- **(Enhancements: Report Builder) "Locked from referee scheduler" is now a selectable, filterable, and updateable game field, and bulk game uploads may set the lock as well.**
- **(Enhancements: Report Builder)** Referee schedulers and volunteer administrators can now refresh the results of shared custom rules they can access.
- **(Enhancements: Report Builder)** Transactions may now be selected and filtered by Program.
- **(Enhancements: Matchmaker)** Bye games are now handled explicitly — odd team counts show "1 bye per round" with bye matchups highlighted, each round displays its date range, and schedule day counts include the final day.
- **(Enhancements: Playing Fields)** Playing fields may define an optional Field URL; field names in schedules, dashboards, team calendars, and referee views link to it, falling back to Google Maps directions when the field has a complete address.
- **(Enhancements: Family Profile)** When attaching a user to a family profile, administrators may now keep the user's existing family memberships instead of moving them; users already in the family are flagged.

### Version 2026.9.1 

- **(New Feature: Team Events)** Coaches may now create events for their own team from the 20th anniversary app. Team events appear on the team calendar and in Upcoming Events, and by default only players on the team may RSVP, with options to invite parents and team staff as well.
- **(New Feature: Event Arrival Time and Categories)** Events now support an arrival time in addition to the start time, and may be assigned a category that is displayed with an accompanying icon in the event listing and event batch upload.
- **(New Feature: Navigation Menus)** The main menu has been rebuilt around category pages — Players, Users, Teams, Games, Referees, Events, Programs, Divisions, Utilities, Messaging, Reports, Admin, and Tournaments — with tile-based category widgets, a "Your Roles" summary of the current user's access, consistently ordered category children, and a back navigation button. Added a "View Managed Programs" tile for users with managed-program access, and the volunteer approval queue now lives under Users.
- **(New Feature: Master Schedule By Field)** Added a Schedule By Field view listing games by playing field, with field and date-range selection and an option to include unpublished games.
- **(Updated/Migration: Game Confirmation Emails)** Confirmation and cancellation email blasts for selected games migrated from inLeague Classic, including bulk sending across a program and division with per-game selection. Partial sends now report counts of emails sent and games skipped for lack of recipients.
- **(Updated/Migration: Team Assignment Email)** Team assignment email blasts migrated from inLeague Classic, with preview and an option to include family rosters. Division coordinators are limited to the divisions to which they have write access; league-wide sends remain available to registrars, competition managers, webmasters, and inLeague. Partial sends report sent and skipped counts.
- **(Updated/Migration: Division Staff Auto-Promotion)** The division staff auto-promotion tool has been migrated from inLeague Classic. Division Coordinators/Reporters or Chief Referees may be promoted to the next highest age division in bulk, falling back to neighboring divisions when no next-highest division is available.
- **(Updated/Migration: Roster Locks)** Roster locks migrated from inLeague Classic. Locks may be applied to individual team rosters, to an entire program, or to an entire region; locked rosters reject new assignments and removals until unlocked.
- **(Enhancements: Referee Scheduler)** Games locked from referee signups are now hidden from the self-scheduler list entirely rather than displayed as unavailable, and the referee schedule was reworked to drop Quasar tables in favor of a responsive table.
- **(Enhancements: Report Builder)** Chief Referees now have superuser access to volunteer reports, division selectors gained an "Any" option, volunteer preference data was added to division coordinator reports, a standard "Unrated Players" report was added, and previously saved legacy reports whose filters use lazy argument definitions now run correctly.
- **(Enhancements: Invoice Templates)** Added a "resend email" button to the payors view of an invoice template, and invoice template links now open in a new tab.
- **(Enhancements: Attendance & RSVP)** RSVP options for players are now displayed on the team schedule, and unpublished games are excluded from attendance tracking.
- **(Enhancements: Team Calendar Subscriptions)** Calendar serialization updated for better compatibility with Google Calendar and other subscribing clients.
- **(Enhancements: Division Statistics)** Division statistics are now served from cache where possible and display an "as of" timestamp for the data shown.
- **(Enhancements: Family Profile)** Only recent seasons are loaded into the family profile season selector, even if inLeague still shows a program from Fall 2023 as active.
- **(Enhancements: Name Handling)** Player, user, and volunteer name capitalization now correctly preserves hyphens, apostrophes (e.g. O'Brien), non-standard dash characters, and Hebrew maqaf.
- **(Bugfix: Risk Status)** A risk status expiration of 1/1/1900 is no longer displayed.
- **(Bugfix: Events)** Events now sort correctly, and the "All" division is no longer offered in the coach assignments menu.

### Version 2026.8.2 (Happy Fall Soccer 2026!)

- **(New Feature: Game Schedule Calendar Subscriptions)** inLeague now produces an ICS Calendar file for each team that calendar clients like Google Calendar, Outlook, and Apple Calendar can subscribe to and receive automatic updates (update frequency varies by provider).
- **(New Feature: Lock Referee Slots, Game-Wide)** Building on the existing individual referee slot lockout, the game scheduler can now lock entire games from referee signups right when they are created, or in the quick edit popup.
- **(Updated/Migration: Control Panel)** The control panel, along with user and player custom fields and volunteer code management, have all been migrated to the 20th anniversary app.
- **(Updated/Migration: Birth Certificate Management)** The birth certificate review and approval tool has been migrated from inLeague Classic.
- **(Updated/Migration: Player History Tab)** The player editor now has a Team Assignment History tab showing every team a player was assigned to (for more than two days), with season, team, coach, date assigned, and assigned-by — including custom rating values.
- **(Enhancement: Volunteer Approval Queue)** The volunteer approval queue gained a "bulk" button for background check approvals, live risk status display/update in the queue, and smarter handling of bulk selections where reject is disabled for some rows.
- **(Enhancement: Report Builder Bulk Updated)** Report Builder bulk updates are now enabled, including waitlist bulk operations.
- **(Updated/Migration: Event Batch Upload)** New Event Batch Upload tool (registrar/system admin/eventAdmin) — upload an XLSX of events, preview parsed rows, validation errors, entity-name mapping, and bulk-create committed results.
- **(Updated/Migration: Coach Eligibility Rules)** Program administration now supports configurable coach eligibility rules, with the ability to link eligibility rule sets to programs.
- **(Enhancements: Report Builder)** Report Builder gained a standard "Grade Check Report" — registered players whose grade is too high or too low for their core division (new "Registration Reports" group).
- **(Enhancements: Coach / Team Assignment Custom Question Display)** Player and volunteer registration question answers (per child, per question, showing which parent answered) now display on the Coach Assignments and Team Assignments pages via a selection modal.
- **(Enhancements: Game Scheduler Sticky Summary)** Added a sticky summary view to the scheduler, sticky headers on playing fields, "Bye" hidden in playing fields, and cross-gender game swaps allowed.
- **(Enhancements: Email Manager)** Email archive gained search; "Send as" functionality restored with who-can-send-as backend logic and remembered selection; sender button disables while sending; better error handling; SMS character tracker in the email builder; division directors granted email manager route access; opt-out exclusion note in email preview.

### Version 2027.8.1 (Fall 2026 Pre-Season Release)

- **(Updated/Migration: Roster Embargoes)** Per-program and per-division roster embargoes migrated from inLeague Classic.
- **(New Feature: Scoped API Keys)** Migrated API key management from inLeague Classic and added the ability to generate scoped API keys as well as listing partials for existing keys.
- **(New Feature: Field Status and Duda Widget)** The Field Status tool has been migrated from inLeague Classic and linked to a now-available Duda Widget for all inLeague-hosted public web sites, as well as public API endpoints for manual integration. 
- **(Updated/Migration: Volunteer Approval Queue)** Volunteer approval queue for background checks migrated from inLeague Classic with improved UI. 
- **(New Feature: Related Playing Fields)** Playing fields management utility migrated from inLeague Classic and now supports related-field assignments with conflict detection for overlapping requests on related fields.
- **(Enhancements: Report Builder)** Added starred and canned reports, volunteer pool options and season handling, Chief Referee access to volunteer reports, new game-score data, and additional report display options.
- **(Updated/Migration: Referee Statistics)** Referee statistics module migrated from inLeague Classic.
- **(Updated/Migration: Weekend Referee Report)** Weekend referee report and email blast migrated from inLeague Classic with a new 'filter by certificate' recipient function.
- **(Updated/Migration: Coach Conflicts)** The coach conflicts (aka 'busy coaches') tool migrated to inLeague Classic and now supports multi-program conflict checking.
- **(Updated/Migration: Volunteer Point Assignment)** Volunteer point assignment migrated from inLeague classic.
- **(Updated/Migration: Game Publishing)** Game publication management utility (per-program and per-division) migrated from inLeague Classic.

### Version 2026.7.1 (Summer 2026)

- **(New Feature: Email Manager Rewrite)** The email manager has been completely rewritten in the 20th anniversary app for increased usability and performance.
- **(New Feature: League Administration)** Board management and league administration list functions have been migrated to the 20th anniversary app. The board listing is publicly accessible (showing name, position, and email) without login, while authorized users (Division commissioners, Volunteer admin, Player admin, or Board) see full contact details. Board position editing is available to authorized administrators.
- **(New Feature: Division Commissioner Assignment Tool)** The Division Commissioner, Division Reporter, and Chief Referee assignment tool has been migrated to the 20th anniversary app.
- **(Enhancements: Email Manager)** Users who have opted out of marketing emails are now flagged in the recipient list display, so senders can see which recipients will not receive the message.
- **(Enhancements: Change Password)** The change password flow has been migrated from the legacy application to the 20th anniversary app.

### Version 2026.3.1 (Spring 2026)

* **(New Feature: Customizable Volunteer Registration Form)** Volunteer registration now supports league-supplied custom questions, similar to player registration. Data from these questions is available in the report builder.
* **(New Feature: Practice Schedule Cloning)** The [Practice Scheduler](https://github.com/inLeague/guides-and-documents/wiki/Practice-Scheduling) now supports cloning a finished schedule for one or more divisions' past seasons into a current or future season.
* **(New Feature: Persistent Mobile Logins)** inLeague mobile now leverages enhanced safety features on mobile devices and will preserve your login for up to three months (aside from app or phone upgrades) without requiring a new login.
* **(Enhancements: Invoice Templates)** Added a **date of last transaction** on the recipients view of an invoice template.
* **(Enhancements: Program Invitation Emails)** Program invitation emails now support variable text substitution (e.g. player name, region name)
* **(Enhancements: Program Invitation Emails)** Program invitation emails are now sent to all adults in the player's family profile.
* **(Enhancements: Coach Assignments)** The Coach assignment page will now show all volunteers assigned to a team and not just other coaches (e.g. assignable flex volunteer roles)

### Version 2026.1.1 (Winter 2025/Spring 2026)

* **(New Feature: Team Accounting)** The [Team Accounting and Check Request](https://github.com/inLeague/guides-and-documents/wiki/Team-Level-Accounting-(formerly-'Tournament-Payments')) has migrated from inLeague Classic and is now available to all leagues with postseason or variable-payment programs. 
* **(Enhancements: Family Profile)** The family profile UI has been rewritten for better handling on mobile devices.

### Version 2025.11.1 (Fall/Winter 2025)

* **(New Feature: Tryout Ratings)** When tryout ratings are enabled for a program, program and event administrators for tryouts can assign pinny numbers to the players and all head and co-coaches assigned to teams in that program can submit tryout ratings.
* **(New Feature: Tryout User Flow)** There is now a dedicated portal to which new users may be referred when those users are expected to sign up for tryouts rather than regular player registration.
* **(Enhancements: Referee  Scheduling)** Referee's highest referee grade and total number of past assignments is now visible in the admin view of the referee scheduler, unless disabled in program administration.
* **(Enhancements: New Player ID Cards)** Updated player ID card to new (2025) format submitted by Region 13 and authorized by AYSO National.
* **(Enhancements: Volunteer Resync with AYSO)** Added a 'Resync with AYSO' button available to registrars, volunteer administrators, and system administrators in the User Editor that will check the AYSO Association Platform for up-to-date values for Highest Coaching and Referee Licenses, Photo URL, and Risk Status.
* **(Enhancements: Attendance Tracking)** Coaches may now mark attendance as reviewed for both games and practices, establishing a paper trail of 'having taken attendance' regardless of whether players were marked absent
* **(Enhancements: Report Builder)** Added filterables for Volunteers: Volunteered in Season (Yes/No): Returns users who did (or did not) volunteer in any role in the selected season; and Family Volunteered in Season (Yes/No): Returns users who belong to families for which at least one family member did or did not volunteer in any role in the selected season
* **(Enhancements: Report Builder)** Added selectables for Volunteers: Number of Seasons with Registrations (total count of seasons having at least one player registration in the volunteer's family) and Total # of Registrations for All Seasons (total count of player registrations for all players in the user's family, across all seasons)
* **(Enhancements: Referee Confirmation Emails)** Added per-program, customizable text for the individual referee confirmation email sent from the referee scheduler.
* **(Enhancements: Game Scheduler Total Team Games)** Added a display in parenthesis of the number of games each team has already been scheduled for in the currently selected date range.
* **(Enhancements: Game Schedule)** Show team colors (if present)
* **(Enhancements: Tournament Module)** Highest CR and Highest AR for ref submissions are now required and have no default selection. Added 'actions' button to tournament overview.

### Version 2025.9.1 (Fall 2025)

* **(New Feature: Attendance Tracking)** Parents may now RSVP to games or practices and coaches may record absences (regardless of whether the parent RSVP'd); player absences added to the report builder.
* **(Enhancements: Mobile App)** "Game Day" update to inLeague Mobile supporting an improved UI for mobile messaging and attendance tracking.
* **(Enhancements: Report Builder)** 20th anniversary report builder now has all reporting functionality from the legacy report builder and new functionality as well. Numerous UI and engine updates.
* **(Enhancements: SMS Messaging)** For leagues using the Twilio SMS integration, inLeague will now respond to STOP messages in replies to league SMS messages and auto-unsubscribe the number.
* **(Enhancements: Player & Admin Photos)** Resolved Stack Sports / Association API issue with accepting photos from some leagues.
* **(New Feature: Coach Risk Status Enforcement)** The default behavior of the Coach Assignment module is to forbid the assignment of any coach who does not have a valid risk status (background check). There is now a control panel option that will allow the assignment (mimicking the behavior of the inLeague Classic assignment tool) but the coach will not be able to access any team functions until the risk status is valid, even with this option enabled.
* **(Enhancements: Referee Scheduler)** The referee scheduler will now gray out assignments that are too far in the future (as defined by the program administration option) with a tooltip indicating when signup will become available.
* **(Enhancements: Referee Scheduler)** It is now possible to link directly to a particular program in the referee scheduler, e.g. one link for the core program and a separate link going directly to the EXTRA scheduler.

### Version 2025.7.1 (Summer 2025)

* (**New Feature: AI-supported Team Building)** Implemented [Optaplanner ](optaplanner.org)AI-driven back-end for automated team assignment based on multiple constraints.
* (**New Feature: Coach Assignments**) The legacy utility for assigning coaches and team-level staff positions (e.g. Team Administrator) has been migrated to the 20th anniversary app with an improved interface.
* **(Enhancements: Division Coordinator Waitlist Control)** Added a program-level option that allows division coordinators to access the waitlist manager and process pending waitlist entries (auto-charge, invite to pay, or cancel).
* (**New Feature: 20th Anniversary Report Builder**) Beta release of a from-scratch re-write of the inLeague Classic report builder. Greatly improved performance; no restriction on the number of records returned; improved support for multi-parameter filters; and backwards compatibility with previously saved reports.
* (**Enhancements: Score Input & Game Schedules**) Uniform colors have been added to the score input page (when available) and to the mouseover showing the coaches for each team on the public game schedule.
* (**Enhancements: Customizable School Year Cutoff Date**) For leagues using a school year calendar for division placement rather than the full-year calendar, the month used may now be selected in the control panel (e.g. July vs. August 31)

### Version 2025.4.1 (Spring 2025)

* **(New Feature: **[**Practice Scheduling**](Practice-Scheduling)**)** Leagues may now scheduling recurring practice slots that are made available for coaches to self-select (one recurring slot per team) with the option of granting individual coaches additional permits to request more than one slot per team.
* **(New Feature: Managed Programs Division Summary)** Division commissioners and program administrators have a summary report of players in their division, color-coded according to family members who have volunteered to coach, are certified to coach, or are assigned to coach.
* **(New Feature: Division Welcome Emails)** Division Commissioners may compose, edit, and manage an automated welcome email that is sent to families upon the registration of a player in that division or their activation off the waitlist.
* **(Enhancements: Invoice Templates)** Invoice template system has been migrated to the 20th anniversary app. The inLeague Classic system will remain active only to manage and pay legacy invoice templates; new ones must be created in the 20th anniversary app.
* **(Enhancements: Invoice Templates)** Better handling of recurring payments on invoice templates when a payment after the first fails. The subscriber will have several opportunities to update their payment method before the subscription is canceled.
* **(Enhancements: Event Manager)** Emailing contacts on the event roster will now supply a popup where one, some, or all event attendees can be emailed instead of always emailing all attendees.

### Version 2024.12.1 (Winter 2024-25)

* **(New Feature: ACH Direct Debit)** Payments for registration, events, and tournament fees may now be made via ACH Direct Debit. Support for invoice templates and donations is forthcoming.
* **(Enhancements: Game Scheduler)** Added Game Swapper functionality to 20th anniversary game scheduler. Also added game comments to the visual display.
* **(Enhancements: Bracket Scheduler)** The two options for seed strategy are now selectable whenever the bracket scheduler is run. The previous selection will be remembered as the default for future bracket scheduling.
* **(Enhancements: EPIC Registration)** To reduce instances of incorrect program registration, parents selecting the EPIC (formerly VIP) program for player registration will receive an additional prompt with configurable text asking them to confirm that they understand that EPIC is a special needs program.

### Version 2024.9.1 (Fall 2024)

* **(Enhancements: Player Registration)** Regions can now supply inLeague with a spreadsheet of schools, which will replace the free text input for player school on the registration form with an auto-complete drop-down for consistency of school naming. ('Other' and free text input are still allowed)
* **(New Feature: Line-up Cards Back Side)** Added reverse side to all line-up cards and a transition pop-up window when line-up cards are selected to allow the user the option of printing the back or not.
* **(New Feature: Bracket Scheduler)** A new tool to seed elimination brackets and generate a bracket schedule for team pools in which subsequent round match-ups are automatically determined by the winner of previous games. Corresponding updates to score input to trigger these updates. Public bracket views linked from the game schedule and referee scheduler.
* **(New Feature: Team Pool Seed Assignments)** The team pools function now allows the assignment of seed numbers to each team.
* (**Enhancements: Tournament Module)** Regional coaches can now submit tournament team registrations for local tournaments (instead of requiring division coordinators to submit them)
* **(Bugfix: Rosters)** Made roster embargo date apply consistently across all roster functions for coaches while allowing administrative users to disregard it (but notify them that it's being disregarded)
* **(Bugfix: Picture Day Scheduler)** Updated legacy picture day scheduler to use new-style, seasonal team names.
* (**Enhancements: Report Builder)** Added 'Program Division' as a filter to the report builder to filter by a player's division in a specific program rather than overall 'league division'. Updated standard divisional registration and waitlist reports to use this filter.
* **(New Feature: Game Scheduler, Matchmaker)** The legacy game scheduler, matchmaker, and pool management tools have been migrated to the 20th anniversary app with an updated interface. The underlying functionality is the same.
* **(New Feature: Team Assignments Snapshots)** The team assignments module can now take a snapshot of an entire division's team assignments, download it to the administrator's local device, and restore the snapshot later, replacing the existing state of all team rosters with the state from the snapshot. This feature is intended to allow division administrators with mostly-formed teams to juggle re-assignments without losing all of their previous decisions.
* **(New Feature: Mojo Export**) The three Excel files required by Mojo Sports to populate their app can now be automatically generated on-demand by administrators with Game Scheduler access. This function is located in the 20th anniversary app until Utilities --\> Mojo Exports.
* **(Enhancements: Tournament Module):** Numerous enhancements to the tournament module, including: User-supplied Max AR and CR badge levels for instances where AYSO has none on file; option to display administrative reports on-screen instead of downloading; customizable headers and footers of referee submission emails; show referee assignments for a team's referee slate on the tournament team splash page.
* **(Enhancements: Game Schedule)** Added the ability for Division administrators to include unpublished games.

### Version 2024.7.1 (Summer 2024)

* **(New Feature: Team Assignments, Player Loans & Team Builder)** The legacy team assignments for players tools have been migrated to the 20th anniversary app. A new, all-in-one interface supports customizing the display of registration-related player data; a first-pass, automated team builder based on player ratings and other, optional axes; preview modes for manual and automated assignments; an auto-updating display-by-team of average rating as players are moved; and the ability to loan players from any program in any division to any team in any program in any division.
* **(New Feature: Roster Exclusions)** Migrated temporary roster exclusions from inLeague Classic to 20th anniversary app.
* **(New Feature: Team Pools)** Management of team pools for the purposes of game scheduling and matchmaking has been migrated to the 20th anniversary app.
* **(Enhancement: Age Cutoffs for Division Placement)** inLeague Registration now supports per-program age cutoffs for division placement; previously this was a season-wide settings.
* **(Enhancements: Mobile UI)** Improved mobile navigation to access outstanding invoices.
* **(Enhancements: Report Builder)** Improved program/competition manager access to report builder groups for players who are registered in their managed programs but not yet assigned to teams.

### Version 2024.4.1 (Spring 2024)

* **(Enhancements: Registration Payments)** Player registration now supports [payment plans](Invoicing-and-Payment-Templates). Contact inLeague Support to implement a payment plan for one or more programs.
* **(Enhancements: Simultaneous Program Registration)** Player Registration Side-by-Side controls now include a new option to 'register for B simultaneously when registering for A.' Each program will be assigned to the same registration invoice and the payments will be processed in one transaction, which reduces both Stripe and inLeague platform fees.
* **(Enhancements: Player Editor)** Added Parent contact info to the root of the player info section (removing the need to expand Parent 1 and Parent 2 to get names or phone numbers). Added a display of player photos when one is on file.
* **(Enhancements: Player Birth Certificates)** Added the ability to upload a player photo directly in the player editor, and (for birth certificate admin or registrars) the ability to validate it.
* **(Enhancements: Season Manager)** The legacy utility for creating and editing seasons has been migrated from inLeague Classic to the 20th anniversary app.
* **(Enhancements: Add and Edit Teams)** The legacy utility for creating, editing, and activating or deactivating teams has been migrated from inLeague Classic to the 20th anniversary app.
* (**New Feature: Team ID Cards)** 'Affinity-style' team ID cards have been added to Team Rosters and Reports and are available to coaches, division directors, and player administrators.
* **(New Feature: Team Rosters & Reports)** All of the legacy team roster and report functions have been migrated to the 20th anniversary app: Affinity-style rosters, classic eAYSO rosters, line-up cards, picture day rosters, contact info, ID cards, medical releases). **Performance optimizations are ongoing**.
* **(New Feature: Uniforms & Team Colors)** Legacy uniform & team colors functionality migrated to 20th anniversary app.

### Version 2024.1.1 

* **(Enhancements: Tournament Hosting)** Tournament hosting module updated with referee certification detail in ref submissions, better reporting, and bugfixes. Added tournament-related recipient groups to email manager.
* **(New Feature: Volunteer Certification Re-Sync)** Certifications tab updated to 20th anniversary app and added a button to force a re-sync of certifications with Affinity to handle edge cases where duplicates are merged on the Affinity side and new certifications are not sent to inLeague.
* **(New Feature: Theme variant based on Area-level Users)** Users not matching the local inLeague instance's region may be shown alternate visual branding (e.g. Area or Section) if desired.
* **(Enhancement: Regional User Search)** The user search will now exclude users belonging to other regions with local accounts unless a box is checked to include these users.

### Version 2023.9.1

* **(New Feature: Tournament Hosting)** Added a [tournament hosting module](Tournament-Hosting-Module) to allow teams, players, coaches, and referees from other regions to participate in local tournaments.
* **(Bugfixes: Game Schedules & Assignment Email Blasts)** Numerous functions throughout inLeague Classic will now correctly use the appropriate season start date for each program, rather than the deprecated, global season start date from the legacy season manager.
* **(Enhancement: Team Assignment Email Blast)** Added an option to CC head and co-coaches on the team assignment email blast function.
* **(New Feature: Administrator Program Dashboard)** Added a dashboard summary display of program registration, including registration totals and the fees that would be collected if a player were registered today, tomorrow, or next week.

### Version 2023.8.1

* **(New Feature: Player & Coach Photos)** Added integration with Affinity for player and coach photo submission and program-level options to solicit photos. Retrieved photos already on file with Affinity for existing players and coaches.
* **(New Feature: Volunteer Management)** Added volunteer dashboard to show certifications and training pertinent to their selected volunteer roles.
* **(Enhancement: Invoice Payment)** Added a link to outstanding 20th anniversary app invoices in the navbar.
* **(New Feature: Player Registration)** Added customizable header and footer text to registration receipts for each program, configurable from Program Administration.
* **(New Feature: Private Profiles)** Added a 'private profile' option to each user account that limits automatic information sharing between two user accounts belonging to the same family.

### Version 2023.4.1

* **(New Feature: Logins)** Two Factor Authentication support; option to require 2FA for administrative users.
* **(New Feature: 2FA)** Added SMS support and Google Authenticator app support.
* **(New Feature: Logins)** "Login with Google" support added.
* **(Enhancement: Events)** Event signups may now be transferred from one event to another.
* **(Enhancement: Events)** Expanded data available on the event roster.
* **(Enhancement: Referee Scheduling)** The referee scheduler will now correctly default to the "current" week.
* **(Enhancement: Referee Scheduling)** Restored match reports to the 20th Anniversary app scheduler.
* **(Enhancement: Referee Scheduling)** Made coach names accessible to mouseover/tap on team designation.
* **(Enhancement: Player Registration)** Added a separate 'which seasons are relevant' selector so that player registration will only show seasons with a program open for registration, rather than seasons that also have a program active right now.
* **(Enhancement: Player Registration)** Player registration invoices are now invalidated after 12 hours if they are not paid, such that any registrations more than 12 hours old which get to the payment page will have new invoices generated with fees or coupons pertinent to the current date.
* **(Enhancement: Division Statistics)** Added waitlist numbers for each program to the division statistics dashboard display.
* **(Enhancement: Player medical releases)** Added support for player loans to "team-wide" medical release document.
* **(Retired)** Removed support for pre-2022 Yozons / eAYSO electronic signatures.

### 2023.3.1

* (**New Feature: Registration**): Waitlist Manager and 'payment method now, pay later' style registrations.
* (**New Feature: Registration**): Coupon manager: create and apply $ or % coupons to registrations or events with options to limit coupons to specific families or players
* (**New Feature: API)** Added a seasonal volunteer report to the API that will show all volunteers for a season and their volunteer preferences.
* (**Enhancement: Rosters**) Added player loans to Affinity-style rosters.
* (**Enhancement: Score Input**) Adjusted alignment and added coach names to score input function
* (**Enhancement: Player Editor**) Better support and clarification for waitlisted vs. incomplete registrations when registrations use the new 'waitlisted pending payment' option; add a link to the waitlist manager for an individual player
* (**Enhancement: User Editor**) Changes to 'highest coach license' and 'highest referee grade' are now logged
* (**Enhancement: SMS Support**) inLeague now supports league-specific Twilio credentials so that leagues may use their own phone numbers rather than inLeague's.
* (**Enhancement: Report Builder**) Added filters and display targets for program fees and discounts.
* (**Bugfix: Background Checks**) Allow a new background check to be generated for a volunteer who has an open, but incomplete background check from a previous but recent season
* (**Infrastructure**) Lucee 5.3.9 --\> 5.3.10.

### Version 2022.12.1

* (**New Feature: Rosters**) Added the new 'Affinity-style' AYSO Official Team Roster.
* (**Enhancement: Rosters**) Added an additional line-up card option for 8ths.
* (**Enhancement: Games**) Score input enhancements to streamline UI navigation.
* (**Enhancement: Games**) Added comments to the game schedule.
* (**Enhancement: Reporting**) Added program-specific output fields to the report builder for program fee and program registration date.
* (**New Feature: Mobile**) Added 'remember password' feature.
* (**Enhancement: Mobile**) Improved mobile app performance and added support for Android 13
* (**New Feature: Meta**) Implemented Google Analytics / Google Tag Manager on 20th Anniversary Edition (via GTM ID specified in the control panel)
* (**Enhancement: Admin**) Added manual program reassignment and waitlist status modification from the player editor.
* (**New Feature: Admin**) Added a player merge tool to combine duplicate player records.
* (**New Feature: Admin**) Added 'reset volunteer' function to the user editor to disconnect volunteer AYSO ID and Affinity/Stack ID.
* (**Enhancement: Admin**) Updated registration clone tool to work with new-style program-specific registrations.
* (**Bugfix: AYSO**) When sending player and volunteer records to AYSO/Affinity, strip out unicode characters and replace them with non-unicode characters (via Junidecode)
* (**Enhancement: Referees**) Added field filter to the referee scheduler.
* (**Enhancement: Referees**) Replaced numerous references to 'eAYSO Current' with Risk Status & Risk Status Expiration.
* (**Enhancement: Referees**) When manually assigning a referee to a slot, the lookup will now retrieve any referee with a valid risk status instead of any referee who had logged in within the last year.
* (**New Feature: Rosters**) Updated medical release tool to retire legacy Yozons HTML form and replaced it with the Affinity ELA hydrated from inLeague e-signature data. Implemented individual medical release link on user dashboard and bulk medical release link from the team rosters function.
* (**Infrastructure: System**) Engine/Framework updates: Coldbox 6.6 --\> 6.8; Lucee 5.3.8 --\> 5.3.9

#### Version 2022.6.1 (Summer 2022)

* (**Admin**) Allow for program selection override in the player editor (moves player from program A to program B); allow for cancellation of program registrations separate from refunds
* (**Admin**) User & Volunteer lookup search results are preserved if the user navigates 'back' to the page
* (**Teams**) Legacy team assignment tools now respect program-specific registration for MY2022+ registrations
* (**Referee Scheduler**) Numerous UI tweaks & improvements (suggestions from Richard Safran @ WSSL)
* (**Report Builder**) Added additional filters for Program-specific registration
* (**Registration**) Added 'bulk invitation' tool for transferring result sets from the report builder to program registration eligibility
* (**Registration**) Expanded Side-by-Side functionality to render players eligible or ineligible for program A based on eligibility or registration status in Program B
* (**AYSOU**) Improved formatting on eTrainU/AYSOU transition page for some devices
* (**General**) Begin naming transition from "competition" to "program" (these are synonymous)
* (**General**) Bugfixes related to Stripe / card transactions and resulting email confirmations referring to the wrong league
* (**Volunteers**) Only collect DOB when a user volunteers in a role triggering AYSO Membership; allow users to edit their names and DOBs prior to registering with AYSO for the first time.
* (**Registration**) Show the summary of the registration fee (i.e. why that particular fee is due).
* (**Registration**) Re-write of back-end fee processing with Stripe to discourage / retire Stripe Invoices (which add an additional 0.4% charge); preserve inLeague invoice functionality.
* (**General**) Formatting improvements to password reset link & related emails
* (**Registration**) Restore Tryouts functionality to Family Profile
* (**Registration**) Better handling / user flow for no-fee registrations
* (**General**) Prevent volunteer registration during Stack Sports / AYSO Maintenance windows
* (**Registration**) Gender is no longer a locked field and may be edited by administrators

### Version History

* **v0.xx** (2002 - 2008) - inLeague's predecessor was known as **AYSO-Online**, which was completely re-written and adapted to the first release of the inLeague Sports Management Suite in 2008.
* **v1.xx** (2008 - 2015) - The first commercial availability of inLeague to AYSO regions.
* **v2.xx** (2015 - 2019) - inLeague 'NEXT' was a major UI and software overhaul that incorporated most of the software into the Coldbox HVMC Devleopment Framework (by Ortus Solutions).
* **v3.xx** (2019 - 2022) - The underlying application engine that drives the inLeague tech stack was changed from Adobe Coldfusion to an open-source Java Application engine.
* **v4.xx** (2022- July 2026) - 20th Anniversary Edition: a Lucee-driven API with a VueJS front end.
* **202x.##.#** (July 2026+) - 20th Anniversary Edition powered by Boxlang; change to date-driven release numbers.