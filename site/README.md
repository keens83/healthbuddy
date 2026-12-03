# Landing page (stage 0)

One file, `index.html`, with no build step. Host it on any static host.

## Before going live

Set the three values in `CONFIG` near the bottom of `index.html`:

- `whatsappNumber`: country code and number, digits only. The form then
  ends with a "Send on WhatsApp" button carrying the visitor's answers.
- `bookingUrl`: the Cal.com or Calendly link for the free assessment.
- `contactEmail`: shown in the footer.

With both of the first two empty, the form tells the visitor that booking
is not connected and sends nothing.

Also needed before launch: Gym Armor's consent to use its name, a privacy
policy page (the form asks about health), and a domain.

## What the page does

- Shows three class times in the visitor's own time zone against Gurgaon
  time, and marks which are offered (trainers teach 5:00 am to 9:30 pm
  India time).
- Picks the currency from the visitor's time zone; prices come from
  `../pricing-plan.md` and must be changed in both places.
- Stores nothing. Answers leave the page only in the WhatsApp message the
  visitor sends.
