# Health Buddy: product development plan

How the product works, how customers and trainers move through it, what
the screens look like, and the order to build it in. Prices and trainer
pay come from [pricing-plan.md](pricing-plan.md); the launch comes from
[marketing-plan.md](marketing-plan.md).

## The gist

- **What it is.** A booking service. A customer abroad picks a trainer in
  India, books a 45 or 60 minute live video class, and pays per class or
  by monthly membership.
- **Who it is for.** Indians in Singapore, the UAE and the US first,
  Europe later; their parents in India as a gift plan.
- **Why they choose it.** A real trainer who corrects them live, the same
  one each week, with diet and Ayurvedic lifestyle guidance built on
  Indian home food, at about a third of a local private session.
- **Where trainers come from.** Gym Armor, Gurgaon, for the pilot. Other
  gyms and independent trainers once the model is proven.
- **How it makes money.** Customer pays in local currency, trainer gets a
  fixed amount per class, roughly 40 to 55% is left before marketing and
  overheads.
- **How it gets built.** No app for the first 8 weeks. Build the product
  only once customers renew.

## Customer flow

```mermaid
flowchart LR
  A[Finds us] --> B[Free 20 min assessment]
  B --> C[Trainer recommends a routine]
  C --> D[Buys Starter, $19]
  D --> E[Books classes in own time zone]
  E --> F[Joins live class]
  F --> G{Class 3 of Starter}
  G -->|Takes membership| H[Monthly plan]
  G -->|Not yet| I[Pays per class]
  H --> J[Progress note, food plan, referral]
  I --> E
  J --> E
```

1. **Finds us** through a referral, a community group or a short video.
2. **Free assessment.** Five questions (goal, city, preferred time,
   language, injuries), then a 20 minute call with a trainer.
3. **Routine.** Trainer recommends classes per week and the plan that
   fits.
4. **Starter.** $19 for 4 group classes in 2 weeks.
5. **Books.** Free slots are shown in the customer's own time.
6. **Joins.** One tap from the WhatsApp reminder or the product.
7. **Membership.** Offered by the trainer on class 3 of the Starter.
8. **Stays.** Monthly progress note, food plan, referral reward.

## Trainer flow

```mermaid
flowchart LR
  A[Certificates checked, mock class audited] --> B[Profile and intro video]
  B --> C[Sets weekly hours in India time]
  C --> D[Gets bookings]
  D --> E[Reads client notes]
  E --> F[Takes the class]
  F --> G[Writes a two line note]
  G --> H[Paid weekly per class]
  H --> D
```

## Product flow: what happens behind one booking

| Step | Customer sees | The system does | Trainer sees |
|---|---|---|---|
| Assessment | Short form, then a time picker | Stores goals, time zone, language and health notes; matches trainers who fit | New assessment in the day view |
| Booking | Free slots in local time | Converts to India time, holds the slot, blocks double booking | Slot filled, client notes attached |
| Payment | Price in local currency | Charges through the payment provider, starts or renews the membership, counts classes used | Nothing |
| Reminders | WhatsApp 12 hours and 1 hour before | Sends reminders with the join link to both sides | Same reminders in India time |
| Class | Join button, live video | Opens the video room, records attendance and length | Start button, client notes on screen |
| After class | Trainer's note, rating prompt | Saves note and rating, updates progress, flags a missed week | Note form |
| Money out | Receipt by email | Adds the class to the trainer's weekly payout; applies the late-cancel rule | Earnings for the day and month |
| Changes | Reschedule free until 12 hours before | Frees the slot, offers a substitute if the trainer is away | Updated day view |

## Screens

Mock-ups of the product to be built, not a working app. Names, times and
amounts are examples. The example customer is in New York in January, so
7:00 am there is 5:30 pm in India. Source: `product/screens.html`.

| 1. Home | 2. Assessment | 3. Trainers |
|---|---|---|
| ![Home](product/screens/01-home.png) | ![Assessment](product/screens/02-assessment.png) | ![Trainers](product/screens/03-trainers.png) |
| One clear action: the free assessment | Five questions; the time zone drives every time shown afterwards | Matched to goal and language, sorted by next free slot |

| 4. Trainer and time | 5. Plan and payment | 6. My classes |
|---|---|---|
| ![Trainer and time](product/screens/04-trainer-and-time.png) | ![Plan and payment](product/screens/05-plan-and-payment.png) | ![My classes](product/screens/06-my-classes.png) |
| Profile, intro video, slots in the customer's time | Per class or membership, in local currency | What is next, how to join, what the plan has left |

| 7. Live class | 8. Progress and food plan | 9. Trainer's day |
|---|---|---|
| ![Live class](product/screens/07-live-class.png) | ![Progress](product/screens/08-progress.png) | ![Trainer's day](product/screens/09-trainer-day.png) |
| Video inside the product with the trainer's cue | Attendance, monthly note, diet and lifestyle plan | Evening shift in India time, client notes, earnings |

Not drawn yet: the admin page (all bookings, trainer roster, payouts,
refunds, substitutions) and the group class view.

## Build stages

### Stage 0: pilot with no app (weeks 1 to 8)

Purpose: find out whether people pay and renew before spending on
software.

- One-page website with the free assessment button.
- Booking through Cal.com or Calendly, one calendar per trainer, time
  zones handled by the tool.
- Payment links from the chosen provider, memberships as recurring links.
- Classes on Zoom or Google Meet.
- WhatsApp Business for reminders and support, sent by a person.
- One shared sheet: customers, classes taken, classes left, trainer
  payouts.

Move on when: 50 paying customers and 60% renew for a second month.

### Stage 1: first product (weeks 9 to 16)

A mobile website, not a phone app. Screens 1 to 6, 8 and 9.

- Accounts with email or phone sign-in.
- Assessment form and trainer matching.
- Trainer profiles with intro video, certificates, languages, ratings.
- Booking across time zones, including daylight saving changes.
- Memberships, class packs and single classes; class counting; pause,
  cancel and refund rules.
- Automatic WhatsApp and email reminders with the join link.
- Trainer day view, weekly hours, class notes.
- Admin page: bookings, roster, substitutions, refunds, payout report.
- Video still on Zoom or Meet, opened from the Join button.

Move on when: every booking and payment runs through it and fewer than
5% need fixing by hand.

### Stage 2: better classes (months 5 to 7)

- Video inside the product (screen 7), with attendance recorded.
- Group classes: caps, waitlists, minimum of 4 to run.
- Progress page and the monthly diet and lifestyle plan.
- Referral codes, household add-on, parents plan in rupees.
- Automatic weekly trainer payouts.
- Ratings after each class and a quality score per trainer.

Move on when: 300 paying customers and group classes average 5 or more.

### Stage 3: open up (months 8 to 12)

- Phone apps for customers and trainers.
- Other gyms and independent trainers can apply; vetting stays manual.
- Company group bookings and invoices.
- Europe: euro and pound prices, data handling under GDPR.
- Recorded class library for members, if they ask for it.

Scope to be decided from stage 2 results.

## Suggested tools

Recommendations to confirm with whoever builds it.

| Need | Stage 0 | From stage 1 |
|---|---|---|
| Website and product | Simple site builder | Next.js web app, PostgreSQL database |
| Booking | Cal.com or Calendly | Own booking logic, calendar sync kept |
| Payments | Payment links | Stripe (needs a US or Singapore entity) or Razorpay international |
| Video | Zoom or Google Meet | Same, then an embedded video service in stage 2 |
| Messages | WhatsApp Business app | WhatsApp Business API through a provider, plus email |
| Records | Shared sheet | Admin page |

## People needed

| Stage | People |
|---|---|
| 0 | Owner, one operations person on WhatsApp, 4 to 6 trainers. No developer. |
| 1 | One full-stack developer, one part-time designer, for about 8 weeks. |
| 2 | Same developer plus a second, part-time tester. |
| 3 | Mobile developer added. |

## What to measure

- Trial to Starter, Starter to membership, month 2 renewal.
- Share of booked classes that take place; late cancellations.
- Group class attendance.
- Trainer rating and rebooking rate per trainer.
- Share of bookings needing manual help.
- Customers and trainers who leave, with the reason.

## Decisions for the owner

1. **Website or phone app first.** Recommended: mobile website through
   stage 2. It is faster to build, needs no app store approval, and
   customers arrive from WhatsApp links anyway.
2. **Build in-house or hire an agency** for stage 1.
3. **Payment provider**, which depends on the legal entity (see README).
4. **Whether trainers can be booked by name** or only by class type.
   Recommended: by name. It is the reason people stay, even though it
   makes going direct easier.

## Risks in the build

- **Time zones.** The US and Europe change clocks on different dates and
  India does not. A weekly 7:00 am class must stay at 7:00 am for the
  customer, which moves the trainer's slot by an hour twice a year.
- **Payments failing on renewal.** Needs retries and a clear message, or
  members drop without meaning to.
- **Health data.** Injury and health notes are sensitive. Store only what
  the trainer needs, restrict who sees it, and let customers delete it.
- **Video quality from India.** Trainers need a tested connection and a
  backup; the product should let a class move to a phone call link fast.
