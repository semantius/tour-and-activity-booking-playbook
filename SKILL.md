---
name: tour-and-activity-booking-playbook
description: >-
  Build a free Tour and Activity Booking module on Semantius. Also use for
  requests to build tour booking, activity booking or tour operator systems,
  in any wording. Typical entities: Bookings, Customers, Activities, Booking
  Tickets, Departures, Ticket Types, Meeting Points, Payments, Refunds, Guide
  Assignments, Guides, Departure Schedules, Taxes and Fees, Booking Taxes and
  Fees, Activity Prices, Resellers, Promo Codes, Participants, Add-Ons,
  Booking Add-Ons, Resource Assignments, Resources, Signed Waivers, Waiver
  Templates, Cancellation Policies, Cancellation Policy Rules, Seasonal
  Prices. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# Tour and Activity Booking Playbook

Build a Tour and Activity Booking module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Bookings. Reserve places for a customer on a departure, and change or
  cancel them later. Entities: Bookings, Customers, Activities, Booking
  Tickets, Departures, Ticket Types. Enums: Booking Source, Cancellation
  Reason.
- Tours and activities. Describe each tour or activity on offer: what it is,
  how long it takes, how many guests it takes and the place where it meets.
  Entities: Activities, Meeting Points. Enums: Activity Category, Difficulty
  Level.
- Payments and refunds. Record deposits, payments and refunds for each
  booking and see what is still owed. Entities: Payments, Refunds, Bookings.
  Enums: Payment Method.
- Departures. Put an activity on a date and time with a number of places,
  and see how many are left. Entities: Departures, Activities. Enums:
  Departure Cancellation Reason.
- Guide assignment. Assign guides to departures and see who leads what.
  Entities: Guide Assignments, Guides, Departures. Enums: Guide Role,
  Language.
- Recurring schedules. Set once on which days and times an activity runs in
  a season, so its departures do not have to be entered one by one. Entities:
  Departure Schedules, Activities, Departures.
- Taxes and fees. Add the right taxes and mandatory fees to each booking.
  Entities: Taxes and Fees, Activities, Booking Taxes and Fees, Bookings.
- Ticket types and prices. Set what an adult, a child or another kind of
  guest pays for each tour. Entities: Activity Prices, Ticket Types,
  Activities, Booking Tickets.

**Common:**

- Resellers. Keep the hotels, agencies and online sellers that sell the
  activities, with their commission, and see which bookings came from each.
  Entities: Resellers, Bookings. Enums: Reseller Type.
- Promo codes. Give a discount to customers who enter a code, within its
  dates and number of uses. Entities: Promo Codes, Bookings.
- Participant details. Record the name, age and needs of every person in a
  booking, not only of the person who booked. Entities: Participants,
  Bookings.
- Add-ons. Sell extras with a booking, such as lunch, photos or gear.
  Entities: Add-Ons, Booking Add-Ons, Activities, Bookings.
- Vehicle and equipment scheduling. Assign boats, vans and gear to
  departures so that nothing is used twice at the same time. Entities:
  Resource Assignments, Resources, Departures. Enums: Resource Type.
- Waivers. Have each participant sign the waiver for the activity and check
  before departure who has not signed. Entities: Signed Waivers, Waiver
  Templates, Activities, Bookings, Participants.
- Cancellation policies. Set up once how much a customer gets back when
  canceling early or late, and use it for many activities. Entities:
  Cancellation Policies, Activities, Bookings, Cancellation Policy Rules.
- Seasonal prices. Charge other prices in high season, on weekends or on
  holidays, set up ahead of time. Entities: Activity Prices, Seasonal Prices,
  Ticket Types.

**Also available:**

- Gift cards. Sell gift certificates, keep their balance and take them as
  payment for bookings. Entities: Gift Cards, Payments, Bookings, Customers.
- Guide availability. Record when each guide can or cannot work before
  departures are staffed. Entities: Guide Availability, Guides.
- Booking questions. Ask guests the questions an activity needs, such as
  height, weight or shoe size, and keep the answers. Entities: Booking
  Answers, Booking Questions, Activities, Bookings, Participants.
- Group inquiries. Record requests for private and group outings and follow
  them until they are won or lost. Entities: Inquiries, Customers.
- Blackout dates. Close an activity or the whole operation for a period,
  such as a holiday or a storm, so nothing can be booked. Entities: Blackout
  Dates.
- Incidents. Record injuries, accidents and near misses on a departure, who
  was involved and what was done. Entities: Incidents, Departures,
  Participants. Enums: Incident Type.
- Guide certifications. Keep each guide's first aid, captain's license and
  other certificates with their expiration dates. Entities: Guide
  Certifications, Guides. Enums: Certification Type.
- Reseller invoices. Settle with each reseller for the bookings of a period:
  bill what they collected or pay the commission they earned, and track what
  is settled. Entities: Reseller Invoices, Bookings, Reseller Invoice Lines,
  Resellers.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Commission rates by activity. Entities: Activities, Commission Rates,
  Resellers.
- Orders. Entities: Bookings, Customers, Orders, Payments.
- Guest pickup. Entities: Bookings, Pickup Locations.
- Quotes. Entities: Bookings, Customers, Quote Lines, Quotes, Ticket
  Types.
- Resource requirements. Entities: Activities, Resource Assignments,
  Resource Requirements, Resources.
- Tips. Entities: Bookings, Guide Assignments, Guides, Tip Shares, Tips.
- Packages. Entities: Activities, Bookings, Package Activities, Packages.
- Itineraries. Entities: Activities, Itinerary Stops.
- Operating locations. Entities: Locations.
- Permits. Entities: Activities, Permits.
- Tour options. Entities: Activities, Tour Options.
- Waitlist. Entities: Customers, Departures, Waitlist Entries.
- Resource downtime. Entities: Resource Downtime, Resources.
- Customer invoices. Entities: Customer Invoices, Customers, Invoice
  Items, Payments.
- Reviews. Entities: Bookings, Customers, Reviews.
- Customer credits. Entities: Customer Credits, Customers, Payments.
- Ticket scanning. Entities: Booking Tickets, Bookings, Departures,
  Tickets.
- Pre-trip safety checks. Entities: Checklist Items, Departures, Guides,
  Safety Checklists, Safety Checks.
- Price lists. Entities: Activities, Price List Items, Price Lists, Ticket
  Types.
- Supplier services. Entities: Departures, Supplier Bookings, Suppliers.
- Passes. Entities: Bookings, Customers, Pass Types, Pass Uses, Passes.
- Scheduled payments. Entities: Bookings, Payments, Scheduled Payments.
- Equipment rentals. Entities: Customers, Rentals, Resources.
- Guide pay rates. Entities: Guide Assignments, Guide Pay Rates, Guides.
- Reseller allotments. Entities: Allotments, Departures, Resellers.
- Payment disputes. Entities: Payment Disputes, Payments.
- Pickup routes. Entities: Departures, Pickup Locations, Pickup Routes,
  Pickup Stops, Resources.
- Reseller agents. Entities: Bookings, Reseller Agents, Resellers.
- Security deposits. Entities: Security Deposits.
- Seat assignment. Entities: Bookings, Departures, Seat Assignments, Seat
  Maps, Seats.
- Booking pickups. Entities: Booking Pickups, Bookings, Pickup Locations.
- Incident people. Entities: Guides, Incident People, Incidents,
  Participants.
- Pickup times by activity. Entities: Activities, Pickup Locations, Pickup
  Times.
- Safety check results. Entities: Checklist Items, Safety Check Results,
  Safety Checks.
- Shared seasons. Entities: Activity Prices, Seasonal Prices, Seasons.
- Standard supplier services. Entities: Activities, Supplier Bookings,
  Supplier Services, Suppliers.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Customers, Locations, Suppliers)
- Payroll and human resources (Locations)
- Marketing (Customers)
- Retail point of sale (Customers, Locations)
- Fleet and equipment maintenance (Suppliers)
- Equipment rental

Similar products: Bokun, Checkfront, FareHarbor, Peek Pro, Rezdy, Xola.

**Notes (modeling facts the build applies):**

- Departure records the count of passengers aboard and when it was given to
  someone ashore (passenger vessel safety law).
- Booking records the accommodation a guest with a disability asks for
  (disability access law).
- Customer records when consent to marketing texts was given and when it was
  withdrawn (telemarketing law).
- Signed Waiver keeps the exact text that was signed (electronic signature
  law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Card payments (Payments, Refunds): Charge and refund cards through a
  payment processor.
- Online booking on the website (Activities, Bookings, Departures): Show
  open departures and prices on the company's website and take bookings
  there.
- Booking confirmations and reminders to guests (Bookings, Customers):
  Send the guest a confirmation and a reminder before the start by email or
  text message.
- Online waiver signing (Signed Waivers): Let guests sign the waiver on
  their own phone or on a tablet at the counter.
- Online marketplace connection (Bookings, Departures, Resellers): Send
  open places and prices to marketplaces such as Viator and GetYourGuide and
  bring their bookings in.
- Review requests after the tour (Bookings, Customers, Reviews): Ask
  guests after the tour for a review and send them to public review sites.
- Accounting export (Payments, Refunds): Send payments, refunds and taxes
  to the accounting system.
- Ticket scanning at check-in (Bookings): Scan the code on a guest's
  ticket with a phone to check the guest in.
- Abandoned booking follow-up (Bookings, Customers): Send a message to
  people who started an online booking and did not finish it.
- Guide calendar sync (Departures, Guide Assignments): Show assigned
  departures in the guide's own calendar.
- Marketing list sync (Customers): Add customers who agreed to be
  contacted to the email marketing system.
- Demand-based prices (Activity Prices, Departures): Raise or lower the
  price by itself as a departure fills up.
- Booking protection sold at checkout (Bookings): Offer guests a partner's
  protection for their booking while they book online.
- Photo delivery to guests (Bookings, Customers): Send the guest list to a
  photo service that delivers or sells the photos after the tour.
- Self check-in at a kiosk (Bookings, Participants): Let guests check in
  or buy a spot by themselves at a tablet on site.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `tour-and-activity-booking` ("Tour and Activity Booking") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Commission rates by activity, Orders, Guest pickup, Quotes, Resource
   requirements and 31 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Resellers, Promo codes,
   Participant details, Add-ons, Vehicle and equipment scheduling, Waivers,
   Cancellation policies, Seasonal prices), and apply any feature choices
   already named in the request. Also available features (Gift cards, Guide
   availability, Booking questions, Group inquiries, Blackout dates,
   Incidents, Guide certifications, Reseller invoices) are included only
   when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Tour and Activity Booking" with slug `tour-and-activity-booking`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `tour-and-activity-booking-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
