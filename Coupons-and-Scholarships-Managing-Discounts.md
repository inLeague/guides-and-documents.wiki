---
title: 'Coupons and Scholarships: Managing Discounts'
---
inLeague offers two mechanisms to reduce fees for individual users or players: **Coupons** (recommended) and **Scholarships**. These two systems both apply to the most common types of inLeague, with a couple exceptions. Both systems require registrar-level permissions.

| Type | Registration | Events | Team Payments | Invoice Templates | Donations |
|------|--------------|--------|---------------|-------------------|-----------|
| Coupons | Yes | Yes | No\* | Yes | No |
| Scholarships | Yes | Yes | Yes | No | No |

(\*) Future support planned

## How Discounts Work

* Both coupons and scholarships can apply a **percentage** discount or else a **fixed** dollar amount.
* Both coupons and scholarships can reduce a payment to $0.
* Both coupons and scholarships can have expiration dates.
* Coupons and scholarships do not stack with one another (only the 'best' will apply)
* Neither coupons nor scholarships will apply to donations.

## Coupons

The Coupon Manager is the recommended vehicle for managing discounts: it has the most options and can be easily tailored to individual cases. Released in the Spring of 2023, it is part of the 20th Anniversary Edition of inLeague.

![image](uploads/6eb060ef6f957b4ed53007a35b006411/image.png)

Coupons are based on unique **coupon codes** generated through the **Coupon Manager** utility under the **Programs** menu.

In order to be valid, a coupon must apply to either:

1. A program + season, e.g. 'Fall 2023 Core Program', or
2. At least one event that has been created through the event manager.

When creating a coupon, you will be prompted to select one of the above, or else designate a **wildcard** coupon that can apply to all programs in all seasons, and all events.

Coupons applied to registration for a program are not automatically renewed for following seasons: for example, if you create a coupon for the Fall 2023 season of your Core Program, it will not automatically apply to your Fall 2024 season unless you explicitly attach it to Fall 2024 as well.

### Coupon Redemption: Number of Uses, Expiration Date, and How To Use

Coupon codes are entered on the payment page for any invoice in the 20th Anniversary Edition app. If an expiration date is set, coupons can be used up until the expiration date (e.g a coupon that expires on January 1, 2023 can be used at any point up to or on January 1st, until midnight on January 2nd in your league's local time). Coupons without an expiration date will never expire.

Coupons may have unlimited uses or a fixed number of uses. Coupons are considered 'redeemed' once the coupon code has been entered and applied to an invoice, even if the invoice has not actually been paid. Coupons are valid if they are applied prior to the expiration date of the coupon, even if the invoice is not paid until after the expiration date.

### Restricting a Coupon to Individual Users or Players

The default configuration for a new coupon will allow anybody with the coupon code to redeem it for any program or event to which the coupon is applicable. You may further restrict coupons to one or more specific users or players when creating or editing a coupon by searching for the players or users in question.

Restricting a coupon to a specific user will additionally limit use of that coupon to any payment involving that user, which includes payments made for players in their family.

For example:

1. To give a one-time coupon to Jane Player for your Fall 2023 Core Program, you would create a coupon with a single redemption that applies to the Core Program for Fall 2023 and add an explicit **player** restriction to Jane Player.
2. To give a one-time coupon to Jane Parent for any of the players in her family for the Fall 2023 Core Program, you would create a coupon with a single redemption that applies to the Core Program for Fall 2023 and add an explicit **User** restriction to Jane Parent.

Since users have to know the coupon code in order to use it, it's not entirely necessary to implement the explicit restrictions; but we assume that users will share coupon codes and so these restrictions enable leagues to be certain that the coupons are only being used by the intended recipients.

### (\*) Coupon Limitations: Team Payments, Invoice Templates

As of Spring 2023, the Team / Tournament payment and invoice template systems belong to the inLeague legacy app. These systems do not support coupons, but when they are moved over to the 20th Anniversary Edition app, support for coupons will be added.

Until then, discounts for team payments can be achieved with scholarships, and the invoice template system has its own discount mechanism that is applied when families are first invited (or 'attached') to the invoice template.

## Scholarships

Scholarships are a legacy system that applies either to an individual player or an entire family. Scholarships are assigned from the user or player editors and can apply to payments made either via the 20th Anniversary Edition app or the inLeague legacy app.

When a scholarship is assigned, the league designates whether the discount applies to registration payments, team payments, and/or event payments.

A **family** refers to all users (adults) and players in the same family profile. All player records are part of one family, while user/adult records may belong to multiple families.

A registration payment is the seasonal payment made to activate a player's registration.

A **team payment** (aka 'tournament payment') is a payment made after a player is registered that is applied to a team to which the player has been assigned. Any program may support team payments -- they are sometimes referred to as 'tournament payments' only because the system was designed to serve tournament teams with variable and ongoing expenses throughout the season.

An event payment is a fee charged to either a user or a player when signing up for an event created using the event manager.

Scholarships are persistent -- they last until they are removed and do not need to be renewed each season, though they may (optionally) have expiration dates after which they will be automatically purged.

## Adding or Removing Scholarships

To add or remove a scholarship from a family, search in the User Editor for any adult in the family to which you would like to add a scholarship. Access the adult's user record and select the Scholarships tab. You will see a list of all users and players in that user's family.

To add or remove a scholarship from an individual player, access the Player Editor and search for the player to whom you would like to add a scholarship. Note that you can only add a scholarship to a player that exists in the system (whether or not they have ever been registered). Providing a discount to a player that has not yet been created should be done either via a family scholarship (if one of their family members exists in the system) or the coupon manager.

If a scholarship already exists, you may remove it and then add a new one. If a scholarship does not exist, you can specify whether you want a 'flat' (dollar amount) discount or the inLeague-recommended percentage-off discount.

Check the box next to registration payments, team payments, and/or event payments as desired. Scholarships will only apply to tournament payments with fixed amounts and not 'variable' payments, since any dollar amount can be entered for a variable tournament payment.

## FAQ

Q: Is it possible to apply a 100% discount (via scholarships or coupons) and make registration or events with fees free of charge?

A: Yes - it is possible to permit 'zero fee' registrations.

Q: Do scholarships 'stack' with ecoupons?

A: No. Only one discount can be applied, and inLeague will select the 'best' discount.

Q: Is it possible to apply different scholarship rates to the three kinds of payments, e.g. a 10% discount for registration payments but a 20% discount for tournament payments?

A: No. This scenario should be handled with coupons for the registration and event payments and scholarships for team payments.

Q: If both the family and an individual player within the family have a scholarship, are they added together? Which one is used?

A: A player-specific scholarship will always be used if it exists and discounts are not added together. Even if a player has a player-specific scholarship, however, the system will still check for a family scholarship if the player's does not apply. For instance, if the family has an Event payment discount but the player has only a registration discount, the family scholarship will apply to events the player signs up for even though the player's scholarship does not specify an event discount.