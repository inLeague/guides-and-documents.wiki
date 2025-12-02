

<!-- toc -->

- [Invoice Management](#invoice-management)
- [Invoice Templates, Invoice Instances, and Recipient Management](#invoice-templates-invoice-instances-and-recipient-management)
  * [Invoice Recipients (Assigning Payments to Families)](#invoice-recipients-assigning-payments-to-families)
    + [Invoice Payment Invitation Link and the Invoice Summary page](#invoice-payment-invitation-link-and-the-invoice-summary-page)
    + [Individual Invoice Recipient Invitation](#individual-invoice-recipient-invitation)
    + [Bulk Recipient Assignment](#bulk-recipient-assignment)
    + [Closing and Opening Invoices](#closing-and-opening-invoices)
  * [Recurring Payment Plans](#recurring-payment-plans)
  * [Payment Plans for Player Registration](#payment-plans-for-player-registration)
  * [Payment Plan Suspensions](#payment-plan-suspensions)
- [Invoice Administration and Refunds](#invoice-administration-and-refunds)

<!-- tocstop -->

**Invoicing** is an umbrella label covering any payments created by a league for one or more players outside of registration or an event signup. **Invoice Templates** are a standalone system for creating and managing payments owed by one or more families, assigning them to players, and collecting the payment, either all at once or through installments.

## Invoice Management

**Authorization Required:** Invoice templates may be created and managed by users with **Registrar, Treasurer**, or **System Administrator** roles by navigating to the **Invoice Templates** option on the **Utilities** menu.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/85f92fb3cfde698f9741b59747cb176e/image.png" alt="image.png" width="174" height="134">

## Invoice Templates, Invoice Instances, and Recipient Management

An invoice template defines most of the essential ingredients of a payment, much like a game slot does for a game: it won't 'do anything' until it's been matched up to one or more invoice payers, but it enables you to group 'like' transactions. Invoice templates contain high-level information about an amount owed that is common to every payer:

* Invoice label, or short name
* Invoice description (for all payers)
* Amount due (prior to discounts)
* Contact email and an option to notify the contact email whenever a recipient of the invoice makes a payment
* Merchant account to process payments (Only Authorize.net accounts are supported)
* Season relevant to the invoice
* Optional payment schedules

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/483253edd846a94eaee1bd01a605ba19/image.png" alt="image.png" width="616" height="774">

**Invoice Template Numbers and Editing Invoice Templates**

Every invoice template receives a simple invoice number, beginning with #1, that refers only to the template. This number is the prefix for each "instance" (or recipient) of the invoice. Every invoice "instance" is appended with a P (for player), followed by the player's internal inLeague ID number; inLeague player #350 assigned to Invoice template #1 will have a unique invoice ID of #1-P350. 

Invoice templates may be edited after they have been created by selecting the invoice name in the main invoice template display (Under the "Label" column in the screenshot below.)

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/589e814ebdf7b1201352a6cc6d6776d0/image.png" alt="image.png" width="899" height="324">

### Invoice Recipients (Assigning Payments to Families)

There are two mechanisms to assign invoice templates to players: individual invitation for adding one player at a time, and bulk assignment.  Every player added to an invoice may receive **unique recipient instructions** that will be appended to the invoice template instructions, both in the email invitation and on the invoice summary page available to all users. Each recipient may also have a discount applied to their specific invoice, either a dollar amount or a percentage; **please note that scholarship discounts entered elsewhere are not currently used by the invoice system.** 

#### Invoice Payment Invitation Link and the Invoice Summary page

Regardless of the method used to add one or more recipients to an invoice, the option **Email Invoice Link on Creation** (default: Yes) governs whether inLeague will immediately send the player's "Parent 1" an email invitation with a link specific to that player's payment. 

Whether or not an email invitation is sent, any parent in the player's family can access and pay outstanding invoices from the **$** icon in their topmost navbar:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/3e5f18176c58ba811e5813f79059aeef/image.png" alt="image.png" width="313" height="38">

#### Individual Invoice Recipient Invitation

To assign a player to an invoice, select the number of recipients (**# Recipients** column above) and enter a search parameter for a player. By default, the search will be confined to players registered in the invoice template's season, but the "restrict search" box may be un-checked to include even players without registrations (whether in the correct season, or at all).

#### Bulk Recipient Assignment

The result set of any report of Registered Players or All Players in the report editor may be transferred to an invoice template by selecting **Show Bulk Operations** after a report is displayed, checking the boxes for the player(s) you wish to invite, and then selecting "**Invite to Invoice Payment**" and "**Send**". The invoice template bulk assignment tool will show all available invoice templates, remove any players that have already been assigned to the invoice, and supply form fields to enter instructions or discounts that will be applied to all players being invited. 

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/44a9917ec318d1a0fe9151970ee1fb6a/image.png" alt="image.png" width="1081" height="491">

#### Closing and Opening Invoices

Once an invoice has been assigned to a player, it cannot be un-assigned, but it can be **closed**, which will prevent any payments from being made. Invoices are closed automatically if they are paid in full, but they may be manually closed by selecting the recipient's invoice number from the invoice recipient management page and then selecting **Void Invoice**. Closed invoices may be re-opened if an outstanding balance remains.

### Recurring Payment Plans

After invoice templates are created, recurring payment plans (termed "subscriptions" by Stripe) may be added. **Please note that Stripe charges an additional 0.5% on all payments that belong to a payment plan** as part of their [**Stripe Billing**](https://stripe.com/billing) package. This feature is enabled on all Stripe accounts, but the fee only applies when recurring payments are used.

**inLeague Platform Fees:** inLeague collects the same platform fee for invoices using payment plans as it does for regular payments: A $3 flat fee (applied only against the first payment) and 3% of each payment.

The structure of payment plans is governed by Stripe:

* Every payment plan must have more than one "regular" payment of a fixed amount
* Payment plans may, optionally, have a number of "initial" payments with a different amount
* The payer (and, optionally, the contact for the invoice template) will receive an email confirmation for every payment made, including the date of the next payment and the remaining balance.
* Recurring payments may happen over intervals of days (e.g. every X days) or months; the interval must be the same between all payments (e.g. payments cannot be scheduled to occur on specific dates)
* If the payment interval is measured in days, payments must be at least 7 days apart
* Regular (non-recurring) payments are accepted or declined immediately. Subsequent payments may be declined, triggering a 'subscription suspension' (below). By default, Stripe uses a mechanism called 'Card Account Updater' which attempts to contact the issuing bank in the event that the card has expired or been replaced; Stripe charges around $0.25 every time it does this and it can be disabled, but it does save time and prevent subscription suspensions.
* When a user goes to pay an invoice that has one or more payment plans available, they will have the option to pay the entire amount up front or to select one of the payment plans. Once a payment plan has been selected, it must be either completed or canceled; it is not possible, for instance, to select a payment plan, and then decide partway through to pay the full balance.
* Invoice templates with recurring payment plans may still have discounts applied to one or more recipients, but only percentage discounts are supported. Any percentage discount entered will be applied to all payments (both initial and regular).

### Payment Plans for Player Registration

Invoice templates with payment plans can be used for player registration. Please contact [inLeague Support](mailto:support@inleague.org) to implement an invoice template with a payment plan as your primary registration payment.

### Payment Plan Suspensions

When a credit card is declined on for a recurring payment, the payment plan goes into a "suspended" state. The payer (and, optionally, the contact for the invoice template) receive an email notification and a link to update the payment method on the invoice. If the payment method is updating, the "missed" payment will be processed the next day, and the intervals will then resume from the date of the successful payment. If the payment method is not updated prior to to the _next_ payment date, the payment plan will be cancelled: for example, if the payment interval is 10 days and a payment fails on October 1, the payor has until around midnight on October 11th to update the payment method, after which the plan will be canceled.  The invoice will retain the balance of any successful payments, and the payer may return to pay the full balance if so desired.

## Invoice Administration and Refunds

inLeague administrators with Registrar, Treasurer, or System Administrator privileges can view invoice transactions and issue refunds. Transaction history and refunds are managed from the **Recipients** page, accessed by selecting the number of recipients attached to the invoice template. Each recipient will have an **invoice #** link in the row with their name and parent's email.  The invoice page will show all associated transactions and supply refund options and, when appropriate, the option to cancel an ongoing payment plan.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/3b8d40da892da775b9910d63dbadff49/image.png" alt="image.png" width="982" height="765">

Refunds for payments made via credit card or ACH Debit work the same way as for any other transaction and can be issued in whole or in part; alternatively, paper checks or offline refunds may be recorded, but these are not processed electronically. The user who submitted the payment will receive an email notice of the refund.

If a payment is refunded, the "assignment" of the invoice to the recipient will remain; if the invoice is left open, the player's family will be prompted to re-submit payment if they return to the payment summary page. If the invoice is closed, the invoice will be removed from their payment summary page.