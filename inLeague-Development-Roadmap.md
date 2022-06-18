> [Community Guide Index](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/inLeague-Community-Guide)

This page outlines major changes between the legacy inLeague platform and the 20th Anniversary Edition launched in the Spring of 2022 for Fall 2022 registration.

# Table of Contents

1. [Development Roadmap](#development-roadmap)
2. [System Updates & Patch Notes](system-updates-and-patch-notes)

## Development Roadmap

We will be maintaining an informal roadmap for development at least through 2022. The roadmap currently has three phases:

1. Launch (Late April - Early May 2022)
2. Pre-Season (July/August 2022)
3. Season/Postseason (September-December 2022)

This roadmap is not exhaustive and other features not listed below may be implemented in 2022.

### Phase 1: Launch (Mid April - Early May 2022)
* [x] Registration Configuration (bugfixes/polish)
* [x] Player Registration (bugfixes/polish)
* [x] Volunteer Registration (bugfixes/polish)
* [x] Family Profile 
* [x] Birth Certificate Collection (bugfixes/polish)
* [x] Updated Sterling Background Checks (bugfixes/polish)
* [x] inLeague Platform Fee Accounting Visibility
* [x] inLeague Platform Fee Transferrable Registration Credit
* [x] Expanded navigation links between legacy and 20th Anniversary Edition app

### Phase 2: Pre-Season (July/August 2022)

* [ ] Team Assignments
* [ ] Updated Medical Releases

### Phase 3: Season/Postseason (September-December 2022)

* [ ] Updated Team Rosters
* [ ] Updated Team Medical Releases
* [ ] Referee/Volunteer Point Assignment

## System Updates and Patch Notes

1. [Version History](#version-history)
2. [Release Patch Notes](#release-patch-notes)

### Version History

* **v0.xx** (2002 - 2008) - inLeague's predecessor was known as **AYSO-Online**, which was completely re-written and adapted to the first release of the inLeague Sports Management Suite in 2008.
* **v1.xx** (2008 - 2015) - The first commercial availability of inLeague to AYSO regions.
* **v2.xx** (2015 - 2019) - inLeague 'NEXT' was a major UI and software overhaul that incorporated most of the software into the Coldbox HVMC Devleopment Framework (by Ortus Solutions).
* **v3.xx** (2019 - 2022) - The underlying 'engine' that drives the inLeague tech stack was changed from Adobe Coldfusion to the open-source Lucee JVM Application engine. 
* **v4.xx** (2022+) - 20th Anniversary Edition.

20th Anniversary Edition of inLeague is referred to below as **v4.xx**.

This section summarizes all of the enhancements and bugfixes to the inLeague platform made since May of 2022. Development on the legacy platform shifted to the 20th Anniversary Edition in the Fall of 2020; updates prior to that point may be found on our [legacy documentation site](https://confluence.inleague.org/display/IUG/System+Updates). 

### Release Patch Notes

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