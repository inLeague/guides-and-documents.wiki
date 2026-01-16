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

### **Creating Invoices**

(this section under construction as we revise this system! Pardon our dust while we update the below section.)

Invoices may be paid by any user in a player's family profile after the child has been assigned to a team belonging to a competition with team-level payments enabled. Parents may make any number of payments throughout the season and the payment page will track the total amount they have paid, both for the competition and for the child. Fees may be configured in the competition manager as **static** or **variable**:

* A **static** fee is a fixed amount: all payments made for the selected competition will be set at the amount specified.
* A **variable** fee (specified by entering '0' in the 'payment amount' field) will permit parents to enter the amount amount to pay for each payment they make.
* A brief message may be set for each competition to provide instructions to parents regardless of whether the fee is static or variable.

### **Tracking Credits and Expenses**

Select **Payments & Accounting** from the **Competitions** menu. The top portion of this page, labeled **Tournamnet Receipts and Charges**, is a general-purpose input form for credits and receipts belonging to either or both of a tournament player or a tournament team. Payments and payment refunds made on-line via credit card are automatically entered into the appropriate team's ledger, but all other transactions are input via this screen.

The bottom portion of the page, labeled **Team Accounting**, will display a complete ledger for any one team (including a list of players who are assigned but have not made payments) or a full list of transactions for an entire competition.

### **Issuing Refunds and Re-allocating Payments**

A transaction may be edited (and a credit card payment refunded) by clicking on the **Amount** field for an individual transaction. An administrator may issue a partial or full refund, leave a comment on the transaciton, or re-allocate the transaction to a different tournament team for any other player in the same family.

### **Making Team-level Payments - For Parents**

A link to make a payment will appear next to a child's team assignment in the Family Profile under the 'Assignments' tab and on the 'team assignments' quick display on the login/home page.

### **Making Team-level Payments - For Coaches**

Coaches have the option of making a 'coach contribution' to their team or teams from the Team Assignments display. Please note that coaches who have children on their team will not have this option.

### **Check Requests**

Coaches may make **check requests** from the **Teams** page. Coaches may specify an amount to request and provide details for the requested check. Administrators may view a list of check requests and 'process' outstanding requests, which will automatically enter the appropriate amount into the team's ledger.