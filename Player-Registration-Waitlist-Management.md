# How The Waitlist Works

Waitlist status has a handful of meanings in the inLeague universe, some of which impact how inLeague reports player registrations to national associations. Waitlist status is **independent of registration status**: that is, a player may be **registered and not waitlisted**, **registered and waitlisted** or **not yet registered and waitlisted**.

**AYSO National Player Fee**: The National Player Fee is due **for any player that is registered and not waitlisted**. inLeague reports these registrations to the AYSO National Association platform within minutes of the registration becoming active. Per AYSO policy, it makes no difference if the player is later dropped. Players cannot be 'un-reported' and a player who was registered and not waitlisted but later placed on the waitlist will still be reported and trigger the National Player Fee. The National Player Fee is due once per Membership Year per player, paid by the region in which the player is first registered.

As of February 2023, inLeague supports three "modes" of waitlist operation that govern whether, how, and when payment is submitted for a player registration.

## What Determines Waitlist Status

1. **Divisional Settings** under **Program Administration** set optional registrations caps for each division. If the cap is reached and the **Close Action** is set to 'waitlist', any player registered in that division will be waitlisted.

2. **Seasonal Settings** under **Program Administration** has an optional **Waitlist Date** that will apply to all registrations in that program, regardless of division. Any registration submitted on or after the date entered will be waitlisted. This setting is unique to each program and each season, such that a waitlist date configured for the core program for Fall 2022 will not impact a different program for Fall 2022, or the core program for Fall 2023.

3. **Player Editor**: An individual program waitlist status may be changed in the player editor by a registrar-level user.

4. **Team Assignments**: A player assigned to a team is automatically removed from the waitlist, but only players flagged as **registered** may be assigned to teams (see below for which waitlist methods result in a **registered** player)
 
## Program Waitlist vs. Overall Waitlist 
 
Players may register for multiple programs in one season and it is possible for a player to be waitlisted in one program but not in another. The player's 'overall' registration status for the season (displayed in the player editor) is determined by whether **any** of their program registrations are not waitlisted, e.g. a player who is waitlisted for a core program but not waitlisted in a secondary program is considered 'not waitlisted' for reporting purposes aside from the specific waitlist for the core program.

## Waitlist Modes

Waitlist modes are configured in the **Seasonal Settings** tab of **Program Administration**:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/54883295b1f66adedda6edbbd7c42ff5/image.png" alt="image">

### Classic Waitlist (Full Payment at Registration - Default)

The default waitlist style for every program is that waitlisted players submit payment at the time of registration. 

**Pros**: Fully paid players have the benefit of 'skin in the game' as this discourages 'maybe' registrations.

**Cons**: Credit card processing fees are collected for these payments even if the registration is later refunded (inLeague fees are returned, per our [Platform Fees Policy](inLeague-Platform-Fees,-Stripe-Fees,-and-Refunds). inLeague recommends use of the **default holdback** and a refund policy to cover the expense of registering these players.

**Classic Mode** waitlisted players are marked as **registered** and **waitlisted**.

### Waitlist Manager (Register Now, Pay Later)

Launched in early 2023, the waitlist manager solution requires a payment method to be submitted with the registration but does not issue a charge until the registration is activated.  Registrars use the Waitlist Manager tool to process payments when a place becomes available for the player, either by sending an email invitation to the submitter to complete payment, or simply automatically charging the payment method that was supplied with the registration.

Please note that inLeague never saves credit card numbers and that payment methods submitted in this manner rely on a unique token issued by Stripe that can only be used by the league. 

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/46f0b2d49d0fa3dd7ddf1ea49cbe8760/image.png" alt="image">

**Pros**: No fees are collected either by the credit card processor or by inLeague until payment is actually collected; the league has granular control over whom to 'activate' off the waitlist and when (e.g. players could register in January but have payment completed in August).

**Cons**: Requires willingness to automatically charge a previously submitted credit card, or else waiting for registrants to submit payment after being invited from the waitlist manager. 

inLeague recommends customizing the content of the 'invitation to complete payment' email (under **seasonal settings**) for leagues that do not intend to automatically charge the submitted card. Each invitation email consists of two customizable sections:

1. A league-wide **content chunk** that applies to all invitations for all programs in all seasons, editable from the **content search** utility:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/03ef4ab83910ed962aae5dfbc9152e1b/image.png" alt="image">

2. A program- and season-specific message that can be edited from **Seasonal Settings** under **Program Administration**.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/50cd9a3eed42ce37c7b798f8e6a91fa9/image.png" alt="image">

**Waitlist Manager** waitlisted players are marked as **not registered** and **waitlisted** until their registration is activated off the waitlist manager, at which time they are marked **registered** and **not waitlisted**

### Waitlist is Free (Payment only through separate means)

Players waitlisted for any reason are able to register for free, with no payment method or pending payment automatically created.

This option is intended for edge cases, like expressions of interest, or cases where payment will be managed through a separate mechanism, like invoice templates.

**Waitlist is Free** waitlisted players are marked as **registered** and **waitlisted** until they are assigned to a team or manually removed from the waitlist. 