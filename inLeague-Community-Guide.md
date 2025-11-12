# inLeague 20th Anniversary Edition Community Guide

![inleague-20th](uploads/45580694fc426e05d78e20932403a8fc/inleague-20th.png)

# Table of Contents

 1. [Introduction and General Changes](#introduction-and-general-changes)
 2. [Who This Guide Is For](#who-this-guide-is-for)
 3. [Contributing and League-Specific Guides](#contributing-and-league-specific-guides)
 4. [Development Roadmap and System Updates](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/inLeague-Development-Roadmap)
 5. [Changes from the inLeague Legacy Platform](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Changes-from-the-inLeague-Legacy-Platform)
 6. [Accounts & Access Roles](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Accounts-and-Access-Roles)
 7. [Player Registration and Administration](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Player-Registration)
 8. [Player Registration - Waitlist Management](Player-Registration-Waitlist-Management)
 9. [Player Registration - Coupons and Scholarships](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Coupons-and-Scholarships-Managing-Discounts)
10. [Volunteer Registration and Administration](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Volunteer-Registration-and-Administration)
11. [inLeague Platform Fees, Stripe Fees, and Refunds](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/inLeague-Platform-Fees,-Stripe-Fees,-and-Refunds)
12. [Tryouts, Tryout Rankings, and Invitation-Only Programs](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Tryouts-Registration,-Rankings-and-Team-Invitations)
13. [Game Scheduling](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Game-Scheduling-Overview)
14. [Practice Scheduling](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Practice-Scheduling)
15. [Referee Program & Division Setup](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Referee-Program-&-Division-Setup)
16. [Tournament Hosting Module](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Tournament-Hosting-Module)
17. [Team-Level / Tournament Accounting](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Team-Level-Accounting-\(also-known-as-'Tournament-Payments'\))
18. [Two Factor Authentication](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Two-Factor-Authentication)
19. [Player and Coach ID Cards](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Player-and-Coach-ID-Cards)
20. [Invoicing and Invoice Templates](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Invoicing-and-Payment-Templates)
21. [Eligibility Rules (Player Registration, Coaches, or Referees)](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Eligibility-Rules-\(Registration,-Coaches,-and-Referees\))
22. [Referee Scheduler Program & Division Setup](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Referee-Program-&-Division-Setup)
23. [Team-Level Accounting (aka 'Tournament Payments')](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Team-Level-Accounting-\(also-known-as-'Tournament-Payments'\))
24. [Volunteer Points](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Volunteer-Points)
25. [Document Management](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Document-Management)
26. [Acceptable Use Policy](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/Acceptable-Use-Policy)

## Introduction and General Changes

The "20th Anniversary Edition app" refers to a new "section" of your inLeague instance (available at the base URL followed by `/app`). Users can toggle back and forth between "inLeague Classic" and the 20th Anniversary Edition; logging into one will grant access to both.

The first release of the 20th Anniversary Edition app focuses on the functions used by the largest number of users: player registration, volunteer registration, account creation and dashboards, and the family profile, as well as referee scheduling. Over time, we will be migrating functions used by the next two largest groups of users (coaches and referees) as well as division coordinators. Check out our [Roadmap](https://gitlab.inleague.io/content/guides-and-documents/-/wikis/inLeague-Beta:-Roadmap-and-Changes) for more information.

One of the biggest changes is that inLeague's interface is now unified inLeague Mobile such that all features may be accessed from the web or from the mobile app on iOS or Android. There may be individual cases where functionality differs between the web and mobile versions, but these are likely to be based on Apple policies or UI considerations.

Navigation, displays, and form inputs have been optimized for mobile use. In practice, this means a (slightly) larger number of pages with smaller display areas; public-facing items like registration should feel cleaner and 'simpler' (but may need additional instructional text or polish!)

For leagues with tech-savvy users and developers, all functions available in the 20th Anniversary Edition app are accessible via the inLeague API, which is documented according to the OpenAPI specification.

## Who This Guide is For

**League Administrators** are the intended audience for this guide: Division coordinators, game and referee schedulers, registrars, commissioners, and board members.

<table>
<tr>
<th>If You Are A...</th>
<th>The Right Place For Help & Support Is...</th>
</tr>
<tr>
<td>

**PARENT**
</td>
<td>

* Your league's public web site
* Your division coordinator
* Your registrar
</td>
</tr>
<tr>
<td>

**COACH**
</td>
<td>

* Your division coordinator
* Your coach administrator
</td>
</tr>
<tr>
<td>

**REFEREE**
</td>
<td>

* Your referee administrator
</td>
</tr>
<tr>
<td>

* **DIVISION COORDINATOR**
* **REGISTRAR**
* **REFEREE ADMINISTRATOR**
* **BOARD MEMBER**
* **TREASURER**
</td>
<td>

* This Guide
* inLeague Support: support@inleague.org
</td>
</tr>
</table>

## Registrar & Regional Contact Information by League

| Region | League | Contact Information |
|--------|--------|---------------------|
| 13 | Pasadena AYSO | https://ayso13.org/contact-us/ |
| 20 | Santa Monica AYSO | https://www.ayso20.org/contact-us-2/ |
| 69 | Pacific Palisades AYSO | https://www.ayso69.org/ |
| 70 | West Los Angeles AYSO | https://www.ayso70.org/contact-us/ |
| 76 | Beverly Hills AYSO | https://www.ayso76.net/inleague/rosters/admin-roster.cfm |
| 78 | Hollywood Wilshire AYSO | https://www.ayso78.info/Default.aspx?tabid=943548 |
| 122 | Santa Barbara AYSO | https://ayso-santabarbara.org/contact/ |
| 210 | Hinsdale AYSO | http://aysohinsdale.org/Home/BoardMembers |
| 223 | Mt Diablo Soccer | https://www.mdsoccer.org/board-and-staff/ |
| 300 | Western Springs, IL AYSO | http://www.ayso300.org/ayso-board/ |
| 362 | Glenview, IL AYSO | https://www.glenviewayso.org/Default.aspx?tabid=610860 |
| 418 | Chicago, IL AYSO | https://www.ayso418.org/Default.aspx?tabid=865077 |
| 425 | Winnetka, IL AYSO | https://www.ayso425.org/Default.aspx?tabid=917784 |
| 473 | Brooklyn, NY AYSO | [https://www.brooklynayso.org/Contact](https://www.brooklynayso.org/contacts) |
| 611 | West Side Soccer League | https://www.wssl.org/about/contact/ |
| 644 | Weston, Florida AYSO | http://ayso644.org/contact-2/ |
| 1328 | Greenpoint Williamsburg AYSO | https://www.gwysl.org/contact |
| 1505 | San Elijo AYSO (CA) | https://www.sanelijoayso.org/Default.aspx?tabid=451597 |
| 1567 | Los Feliz AYSO (CA) | https://www.aysoregion1567.org/ |

## Contributing and League-Specific Guides

While this guide is maintained by inLeague, all inLeague liaisons and commissioners can submit edits or additions or even publish their own guides. All you need is a (free) login to our wiki & issue tracker -- contact support@inleague.org to get one!