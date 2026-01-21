#### January 2026 Update: Legacy Team Payments retired; Invoice Templates Updated

With the migration of the Team Accounting system to the 20th anniversary app, the biggest change is that **arbitrary payments with user-entered amounts are no longer supported** and the legacy team payment system in which families would enter the amount to pay can no longer be used. In its place is an updated **invoice template** system with the ability to credit teams for selected invoices. More details below!

### **Introduction**

The inLeague Team-level Accounting system provides a mechanism for fee collection and bookkeeping designed for teams that have irregular expenses (e.g. a travel team that has to make referee deposits or pay tournament fees) as well as credits (parent, coach, or region contributions). Although it was originally called 'tournament accounting,' it can be used for any program in which fees need to be collected or expenses tracked after players have already been assigned to a team.

When team-level accounting is enabled for a program, it can:

1. (League Administrators) Create invoices for collecting funds from families (credit card or ACH debit) that should be applied to a team's ledger balance; standard Stripe and inLeague platform fees apply
2. (League Administrators) Record manual entry of funds collected offline (paper check or some other mechanism) that should be applied to a team's ledger balance
3. (League administrators) Record expenses incurred (debits against the team's balance), e.g. tournament fees, referee deposits
4. (Team Coaches) Allow coaches to submit check requests to the league for an expense incurred by the team, and then have the league process the request and record the debit

<img width="602" height="749" alt="image" src="https://github.com/user-attachments/assets/c2a8409d-30b5-4153-aac2-9a965ebbaba7" />

Team-level accounting is a **ledger-based** system for tracking receipts and expenses in which a central administrator (either a program manager or someone with treasurer, registrar, or system administrator access) may view and administer receipts and expenses for all teams while coaches and division directors can view the ledger and see the running balance for their teams and make check requests as expenses arise.

### **Activating Team-level Accounting - How and When to Turn it On**

Team-level accounting is activated by either a system administrator or program manager user on a per-competition basis by checking the 'enable team-level payments' and 'enable team-level accounting' option in the competition setup screen. The first option (team-level payments) adds teams from the selected program to the invoice template system; the second option enables administrative functions and reports related to those payments. 

### **Creating Invoices and Inviting Teams**

Families submit payments on behalf of their teams when an invoice template is created and applied to one or more teams that include their player(s). Team payments use the same [invoice template system](https://github.com/inLeague/guides-and-documents/wiki/Invoicing-and-Payment-Templates) that can be used for any arbitrary, post-registration payment; the only difference is that, in inviting a **team** rather than a player or a list of players, the resulting payment gets applied to that team's ledger balance.

#### Create the Invoice Template

We call these **templates** because they're the recipe from which each individual player's invoice is generated. Invoice templates for team payments are created in just the same way as any other invoice template:

<img width="891" height="1006" alt="image" src="https://github.com/user-attachments/assets/c7d9f57e-e2c6-41c4-8849-b060d7270cfa" />

The regular options on any invoice template (credit card, ACH payments, payment schedules) apply to team payments. See the [documentation]((https://github.com/inLeague/guides-and-documents/wiki/Invoicing-and-Payment-Templates)) for invoice templates for more details.

Once your invoice template has been created, select **Payor Information** and change the default selection of **Player** to **Team**, which will present a list of all teams belonging to programs with team payments enabled. 

This process looks identical to the regular invoice template invitation, but the selection of a team rather than individual players ensures that the payments will be credited toward that team.

<img alt="image" src="https://github.com/user-attachments/assets/9e96b9d8-de15-46ec-9f99-cef054aa48cc" />


### **Tracking Credits and Expenses**

Select **Payments & Accounting** from the **Competitions** menu. The top portion of this page, labeled **Tournamnet Receipts and Charges**, is a general-purpose input form for credits and receipts belonging to either or both of a tournament player or a tournament team. Payments and payment refunds made on-line via credit card are automatically entered into the appropriate team's ledger, but all other transactions are input via this screen.

The bottom portion of the page, labeled **Team Accounting**, will display a complete ledger for any one team (including a list of players who are assigned but have not made payments) or a full list of transactions for an entire competition.

### **Issuing Refunds and Re-allocating Payments**

A transaction may be edited (and a credit card payment refunded) by clicking on the **Amount** field for an individual transaction. An administrator may issue a partial or full refund, leave a comment on the transaciton, or re-allocate the transaction to a different tournament team for any other player in the same family.

### **Making Team-level Payments - For Parents**

All invoices (team payments or otherwise) can be paid by selecting the dollar sign icon in the top nav. 

<img width="292" height="66" alt="image" src="https://github.com/user-attachments/assets/931c3471-1f1d-4e1d-84cd-628fb1bf03e9" />


### **Making Team-level Payments - For Coaches**

Coaches have the option of making a 'coach contribution' to their team or teams from the Team Assignments display. Please note that coaches who have children on their team will not have this option.

### **Check Requests**

Coaches may make **check requests** from the Team Payments page. Coaches may specify an amount to request and provide details for the requested check. Administrators may view a list of check requests and 'process' outstanding requests, which will automatically enter the appropriate amount into the team's ledger.

Processing a check request records an offline payment; it does not transact any funds through Stripe. 