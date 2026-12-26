---
name: tour-and-activity-booking-playbook
description: >-
  Build a free Tour and Activity Booking module on Semantius. Use for requests
  to build a Tour and Activity Booking, tour booking, activity booking or tour
  operator system, in any wording. Typical entities: Booking, Booking Line,
  Customer, Departure, Participant Type, Tour or Activity, Location, Payment,
  Refund, Activity Price, Departure Schedule, Tax or Fee, Booking Tax or Fee,
  Promo Code, Reseller, Add-on, Booking Add-on, Booking Answer, Booking
  Question, Blackout Date, Channel Listing, Gift Voucher, Voucher Redemption,
  Activity Option, Participant. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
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

- Bookings. Entities: Booking, Booking Line, Customer, Departure,
  Participant Type. Enums: Booking Source, Cancellation Reason.
- Tour and activity catalog. Entities: Tour or Activity, Departure,
  Location. Enums: Activity Category.
- Departure calendar. Entities: Departure, Tour or Activity.
- Payments and refunds. Entities: Payment, Refund, Booking. Enums:
  Cancellation Reason, Payment Method.
- Prices by participant type. Entities: Activity Price, Participant Type,
  Booking Line, Tour or Activity.
- Recurring schedules. Entities: Departure Schedule, Departure, Tour or
  Activity.
- Taxes and fees. Entities: Tax or Fee, Booking, Booking Tax or Fee, Tour or
  Activity.
- Promo codes. Entities: Promo Code, Booking, Tour or Activity.

**Common:**

- Reseller bookings. Entities: Reseller, Booking. Enums: Reseller Type.
- Add-ons. Entities: Add-on, Booking Add-on, Booking, Tour or Activity.
- Booking questions. Entities: Booking Answer, Booking Question, Booking,
  Tour or Activity.
- Blackout dates. Entities: Blackout Date, Departure, Tour or Activity.
- Online marketplace listings. Entities: Channel Listing, Reseller, Tour or
  Activity.
- Gift vouchers. Entities: Gift Voucher, Voucher Redemption, Booking,
  Customer, Payment.
- Activity options. Entities: Activity Option, Tour or Activity.
- Participant details. Entities: Participant, Booking.

**Also available:**

- Seasonal prices. Entities: Season, Activity Price, Participant Type, Tour
  or Activity.
- Guide scheduling. Entities: Guide, Guide Assignment, Departure. Enums:
  Guide Role.
- Cancellation policies. Entities: Cancellation Policy, Cancellation Policy
  Rule, Booking, Tour or Activity.
- Vehicles and equipment. Entities: Resource, Resource Assignment,
  Departure. Enums: Resource Type.
- Meeting points. Entities: Departure, Meeting Point, Tour or Activity.
- Waivers. Entities: Signed Waiver, Waiver Template, Participant, Tour or
  Activity.
- Individual tickets. Entities: Ticket, Booking, Departure, Participant.
- Activity packages. Entities: Activity Package, Package Item, Booking, Tour
  or Activity.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Customer invoices. Entities: Booking, Customer, Customer Invoice,
  Payment.
- Reseller commission rates. Entities: Commission Rate, Reseller, Tour or
  Activity.
- Group and private tour quotes. Entities: Booking, Customer, Group
  Inquiry, Quote, Quote Line, Tour or Activity.
- Guide availability. Entities: Departure, Guide, Guide Assignment, Guide
  Availability.
- Hotel pickup. Entities: Booking, Pickup Location, Pickup Time, Tour or
  Activity.
- Reseller settlement. Entities: Booking, Reseller, Reseller Statement.
- Store credit. Entities: Booking, Customer, Store Credit, Store Credit
  Use.
- Standard equipment per activity. Entities: Departure, Resource, Resource
  Assignment, Resource Requirement, Tour or Activity.
- Deposits and installments. Entities: Booking, Payment, Scheduled
  Payment.
- Equipment rentals. Entities: Customer, Equipment Rental, Resource.
- Rental prices by duration. Entities: Customer, Equipment Rental, Rental
  Duration, Resource.
- Waitlist. Entities: Customer, Departure, Waitlist Entry.
- Equipment downtime. Entities: Departure, Equipment Closure, Resource,
  Resource Assignment.
- Guest reviews. Entities: Booking, Guest Review, Tour or Activity.
- Guide certifications. Entities: Certification Type, Guide, Guide
  Certification.
- Guide tips. Entities: Booking, Guide, Tip.
- Itemized reseller statements. Entities: Booking, Commission Statement
  Line, Reseller, Reseller Statement.
- Partner activities for resale. Entities: Booking, Partner Operator, Tour
  or Activity.
- Passes and memberships. Entities: Booking, Customer, Customer Pass, Pass
  Type, Tour or Activity.
- Reseller price lists. Entities: Reseller, Reseller Price, Reseller Price
  List, Tour or Activity.
- Tour itineraries. Entities: Itinerary Stop, Tour or Activity.
- Reseller allotments. Entities: Departure, Reseller, Reseller Allotment.
- Assigned seats. Entities: Departure, Participant, Seat, Seat Assignment,
  Seat Map.
- Incident records. Entities: Departure, Incident.
- Operating permits. Entities: Operating Permit, Tour or Activity.
- Pass visit log. Entities: Customer, Customer Pass, Pass Type, Pass Use.
- Permit use counts. Entities: Departure, Operating Permit, Permit Use,
  Tour or Activity.
- Supplier bookings. Entities: Departure, Supplier, Supplier Booking.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Payment Processing
- Accounting (Customer, Location, Supplier)
- HR and Payroll (Location)
- Fleet and Equipment Maintenance (Location, Supplier)
- Marketing and Customer Relations (Customer)
- Retail Point of Sale (Customer, Location, Supplier)

Similar products: Bókun, FareHarbor, Peek Pro, Rezdy, Xola, Checkfront,
Ventrata.

**Notes (modeling facts the build applies):**

- Each Booking Line names its Departure, so one Booking can hold several
  activities with one total.
- Each Tour or Activity and each Departure names its Location, so that
  several bases are kept apart.
- Departure records the count of passengers who board and leave (vessel
  safety rules).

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
   Customer invoices, Reseller commission rates, Group and private tour
   quotes, Guide availability, Hotel pickup and 23 more. Just ask if you
   want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Reseller bookings, Add-ons,
   Booking questions, Blackout dates, Online marketplace listings, Gift
   vouchers, Activity options, Participant details), and apply any feature
   choices already named in the request. Also available features (Seasonal
   prices, Guide scheduling, Cancellation policies, Vehicles and equipment,
   Meeting points, Waivers, Individual tickets, Activity packages) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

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
