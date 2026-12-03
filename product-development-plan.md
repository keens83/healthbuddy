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

## Phase plans: phase 0 to the final phase

Five phases. Each one has a gate: the next phase starts only when the
gate is met. Customer targets from phase 2 onward are aims, not
forecasts. Costs are rough estimates in rupees to be replaced with real
quotes; they exclude trainer pay, which is covered by class revenue.

| Phase | When | In one line | Paying customers at the end | Trainers |
|---|---|---|---|---|
| 0. Pilot | Weeks 1 to 8 | Prove people pay and renew, with no app | 50 | 4 to 6 |
| 1. First product | Weeks 9 to 16 | Replace the manual tools with a mobile website | 150 | 8 to 10 |
| 2. Better classes | Months 5 to 7 | Make the class and the habit better; add plans | 300 | 15 to 20 |
| 3. Open up | Months 8 to 12 | Phone apps, more gyms, companies, Europe | 1,000 | 50 to 60 |
| 4. Scale (final) | Year 2 | More class types, more markets, own trainer programme | Set at the end of phase 3 | Set at the end of phase 3 |

Trainer numbers assume about one trainer for every 15 to 20 paying
customers. The pilot will give the real figure.

### Phase 0: pilot with no app (weeks 1 to 8)

**Goal.** Find out whether people pay and renew before spending on
software.

| Week | Work |
|---|---|
| 1 | Sign the Gym Armor agreement and name the trainers free in both shifts. Decide the legal entity and payment provider. Get a WhatsApp Business number and a domain. |
| 2 | Audit each trainer with a mock class. Make profiles and 30 second intro videos. Set up booking calendars, payment links and the shared sheet. Put the landing page live. Prepare the health questionnaire and waiver. Film the first 12 short videos. |
| 3 to 4 | Reach personal networks and Gym Armor members' families abroad. Run free assessments. Sell the first Starters. |
| 5 to 6 | Community groups and free weekend community classes. Switch on referrals. Start small paid adverts. Open a group slot only when 4 people commit. Test a $30 private class in the US. |
| 7 | Trainers offer memberships on class 3 of each Starter. Follow up every trial that did not buy. |
| 8 | Review against the gate. Speak to every customer who left. Decide: go on, adjust and repeat, or stop. |

**What runs it.** Landing page, Cal.com or Calendly (one calendar per
trainer), payment links, Zoom or Google Meet, WhatsApp sent by a person,
one shared sheet for customers, classes used and trainer payouts.

**People.** Owner, one operations person on WhatsApp, 4 to 6 trainers,
one nutritionist on call. No developer.

**Rough cost.** About ₹3.5 lakh for marketing, trials and tools over the
first 90 days (see the marketing plan), plus the operations person.

**Gate.** 50 paying customers, at least 40% of trials pay, and at least
60% renew for a second month. Renewal can only be measured on customers
who joined by week 4, so that group needs to be at least 15 people.

**Main risks.** Trainers not free in the two shifts; group classes
running below 3 people; payments failing because the entity or provider
is not ready.

### Phase 1: first product (weeks 9 to 16)

**Goal.** Every booking and payment runs through our own product, so the
service can grow past what one person on WhatsApp can handle.

| Week | Work |
|---|---|
| 9 to 10 | Final screen designs. Decide how customers, plans, classes and payouts are stored. Connect the payment provider in test mode. |
| 11 to 13 | Build accounts, the assessment form, trainer profiles, booking across time zones, memberships, class packs and single classes. |
| 14 | Automatic WhatsApp and email reminders. Trainer day view, weekly hours and class notes. Admin page. |
| 15 | Trial with all trainers and 10 friendly customers. Fix what breaks. |
| 16 | Move every customer and membership across. Retire the shared sheet. |

**What gets built.** A mobile website, not a phone app. Screens 1 to 6,
8 and 9. Video stays on Zoom or Meet, opened from the Join button.

- Accounts with email or phone sign-in.
- Assessment form and trainer matching.
- Trainer profiles with intro video, certificates, languages, ratings.
- Booking across time zones, including daylight saving changes.
- Memberships, class packs, single classes; class counting; pause,
  cancel and refund rules.
- Trainer day view, weekly hours, class notes.
- Admin page: bookings, roster, substitutions, refunds, payout report.

**Meanwhile.** Classes carry on with the phase 0 tools until week 16.
Marketing keeps the channels that worked and adds the first creator
partnerships. 3 to 4 more trainers are audited and added.

**People.** One full-stack developer and a part-time designer for about
8 weeks; the operations person; 8 to 10 trainers.

**Rough cost.** ₹4 to 8 lakh for design and build if contracted in
India. Get two quotes before committing.

**Gate.** All bookings and payments run through the product, fewer than
5% need fixing by hand, and 150 paying customers.

**Main risks.** Time zone and daylight saving mistakes; renewals failing
silently; moving existing members across without double charging.

### Phase 2: better classes (months 5 to 7)

**Goal.** Raise how long customers stay and how much each one buys, and
remove the remaining manual work.

| Month | Work |
|---|---|
| 5 | Video inside the product (screen 7) with attendance recorded. Group classes with caps, waitlists and a minimum of 4 to run. |
| 6 | Progress page and the monthly diet and lifestyle plan. Rating after each class and a quality score per trainer. Referral codes. |
| 7 | Parents plan charged in rupees. Household add-on. Automatic weekly trainer payouts. Trial of morning and lunchtime classes for Europe. |

**Operations.** Appoint a head trainer responsible for quality and for
auditing new trainers. Add a second nutritionist. Start a waiting list of
trainers from outside Gym Armor, still vetted by hand.

**People.** The developer continues, with a second developer and a
part-time tester; two operations people covering both shifts; 15 to 20
trainers.

**Rough cost.** ₹2 to 4 lakh a month for the product team.

**Gate.** 300 paying customers, group classes averaging 5 or more, and
fewer than 10% of members cancelling in a month.

**Main risks.** Video quality from India; trainers and customers
arranging classes directly; quality slipping as trainers are added.

### Phase 3: open up (months 8 to 12)

**Goal.** Grow beyond one gym and beyond individual customers.

| Months | Work |
|---|---|
| 8 to 9 | Phone apps for customers and trainers. Application and vetting flow for other gyms and independent trainers. |
| 10 | Company group bookings with invoices. Start selling to Indian employee networks. |
| 11 | Europe launch: euro and pound prices, morning and lunchtime timetable, data handling under GDPR. |
| 12 | Recorded class library for members, if they have asked for it. Review the year and set phase 4. |

**Operations.** Sign 2 or more further gyms on the same terms as Gym
Armor. A support person in a time zone that covers US evenings. Written
standards for trainers: camera set-up, punctuality, class notes, what
they may and may not say about health.

**People.** A mobile developer added; a part-time person for company
sales; 50 to 60 trainers.

**Rough cost.** ₹4 to 7 lakh a month for product and operations staff.
This is the point to decide between growing on revenue and raising
outside money.

**Gate.** 1,000 paying customers, at least 3 gyms supplying trainers,
ratings holding at the phase 2 level, and the business covering its
monthly costs.

**Main risks.** Quality control across gyms; app store approval delays;
legal and tax obligations in each new market.

### Phase 4: scale (year 2, the final phase)

A direction to confirm at the end of phase 3, not a commitment.

**Goal.** Become the default way for Indians abroad to train with an
Indian trainer, and widen what a member can do.

- **More class types.** Strength at home, meditation and breath work,
  prenatal and postnatal, seniors. Each new type needs its own trainer
  qualification and health screening.
- **Own trainer programme.** A short paid course and certificate on
  teaching over video, so supply does not depend on what gyms provide.
- **Trainers from more Indian cities**, to widen the hours covered and
  the languages offered (Tamil, Telugu, Gujarati, Marathi, Bengali,
  Punjabi).
- **More markets.** Canada, Australia and the wider Gulf, each with
  local currency and a timetable that fits.
- **Company wellness contracts** sold by the year.
- **Local entities** in the largest markets for payments, tax and trust.
- **Beyond the Indian community**, if demand shows up: the same trainers
  for anyone who wants yoga from India.

**What decides the order.** Which class types members ask for, which
markets the waiting list comes from, and what company buyers will pay
for.

## Suggested tools

Recommendations to confirm with whoever builds it.

| Need | Phase 0 | From phase 1 |
|---|---|---|
| Website and product | Simple site builder | Next.js web app, PostgreSQL database |
| Booking | Cal.com or Calendly | Own booking logic, calendar sync kept |
| Payments | Payment links | Stripe (needs a US or Singapore entity) or Razorpay international |
| Video | Zoom or Google Meet | Same, then an embedded video service in phase 2 |
| Messages | WhatsApp Business app | WhatsApp Business API through a provider, plus email |
| Records | Shared sheet | Admin page |

## People needed

| Phase | People |
|---|---|
| 0 | Owner, one operations person on WhatsApp, 4 to 6 trainers. No developer. |
| 1 | One full-stack developer, one part-time designer, for about 8 weeks. |
| 2 | Same developer plus a second, part-time tester. |
| 3 | Mobile developer and a part-time company sales person added. |
| 4 | Set at the end of phase 3. |

## What to measure

- Trial to Starter, Starter to membership, month 2 renewal.
- Share of booked classes that take place; late cancellations.
- Group class attendance.
- Trainer rating and rebooking rate per trainer.
- Share of bookings needing manual help.
- Customers and trainers who leave, with the reason.

## Decisions for the owner

1. **Website or phone app first.** Recommended: mobile website through
   phase 2. It is faster to build, needs no app store approval, and
   customers arrive from WhatsApp links anyway.
2. **Build in-house or hire an agency** for phase 1.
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
