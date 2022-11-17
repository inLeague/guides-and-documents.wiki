> [Community Guide Index](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/inLeague-Community-Guide)

This page contains the official inLeague 'changelog' and outlines major changes between the legacy inLeague platform and the 20th Anniversary Edition launched in the Spring of 2022 for Fall 2022 registration.

# Table of Contents

1. [Development Roadmap](#development-roadmap)
2. [System Updates & Patch Notes](system-updates-and-patch-notes)

## Development Roadmap

This roadmap is not exhaustive. inLeague is required to maintain integration with third parties (Affinity, Stripe, Sterling, and others) and this roadmap refers exclusively to development we undertake when those obligations are satisfied. Additionally, other features not listed below may be implemented.

1. **Spring 2023**: The major projects underway in advance of the Fall 2023 season are the **Event Manager re-write**, **Registration waitlist/delayed payment management**, and **registration coupons**.
2. Additional projects pending requirements gathering and review include the **game scheduler re-write** and **Affinity Team Roster integration**.

### Version History

* **v0.xx** (2002 - 2008) - inLeague's predecessor was known as **AYSO-Online**, which was completely re-written and adapted to the first release of the inLeague Sports Management Suite in 2008.
* **v1.xx** (2008 - 2015) - The first commercial availability of inLeague to AYSO regions.
* **v2.xx** (2015 - 2019) - inLeague 'NEXT' was a major UI and software overhaul that incorporated most of the software into the Coldbox HVMC Devleopment Framework (by Ortus Solutions).
* **v3.xx** (2019 - 2022) - The underlying 'engine' that drives the inLeague tech stack was changed from Adobe Coldfusion to the open-source Lucee JVM Application engine. 
* **v4.xx** (2022+) - 20th Anniversary Edition.

20th Anniversary Edition of inLeague is referred to below as **v4.xx**.

This section summarizes all of the enhancements and bugfixes to the inLeague platform made since May of 2022. Development on the legacy platform shifted to the 20th Anniversary Edition in the Fall of 2020; updates prior to that point may be found on our [legacy documentation site](https://confluence.inleague.org/display/IUG/System+Updates). 

### Release Notes

### Version 4.2.0 (Winter 2022-23; inLeague Mobile v3.19)
* (**Rosters**) Added the new 'Affinity-style' AYSO Official Team Roster. 
* (**Rosters**) Added an additional line-up card option for 8ths.
* (**Games**) Score input enhancements to streamline UI navigation.
* (**Games**) Added comments to the game schedule.
* (**Reporting**) Added program-specific output fields to the report builder for program fee and program registration date.
* (**Mobile**) Added 'remember password' feature.
* (**Mobile**) Improved mobile app performance and added support for Android 13
* (**Meta**) Implemented Google Analytics / Google Tag Manager on 20th Anniversary Edition (via GTM ID specified in the control panel)
* (**Admin**) Added manual program reassignment and waitlist status modification from the player editor.
* (**Admin**) Added a player merge tool to combine duplicate player records.
* (**Admin**) Added 'reset volunteer' function to the user editor to disconnect volunteer AYSO ID and Affinity/Stack ID.
* (**Admin**) Updated registration clone tool to work with new-style program-specific registrations.
* (**AYSO**) When sending player and volunteer records to AYSO/Affinity, strip out unicode characters and replace them with non-unicode characters (via Junidecode)
* (**Referees**) Added field filter to the referee scheduler.
* (**Referees**) Replaced numerous references to 'eAYSO Current' with Risk Status & Risk Status Expiration.
* (**Referees**) When manually assigning a referee to a slot, the lookup will now retrieve any referee with a valid risk status instead of any referee who had logged in within the last year.
* (**Rosters**) Updated medical release tool to retire legacy Yozons HTML form and replaced it with the Affinity ELA hydrated from inLeague e-signature data. Implemented individual medical release link on user dashboard and bulk medical release link from the team rosters function.
* (**System**) Engine/Framework updates: Coldbox 6.6 --> 6.8; Lucee 5.3.8 --> 5.3.9

#### Version 4.1.0 (Summer 2022)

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