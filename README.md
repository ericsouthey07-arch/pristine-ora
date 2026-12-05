# Pristine_ORA Cleaning Services website

A one-page, mobile-first website. No database or server needed, so it can be hosted almost anywhere for free or cheaply.

## Files
- `index.html`: the whole site (layout, styles, booking form). Search it for `EDIT:` to find every placeholder.
- `images/`: photos (cropped from the client's banner for now). Replace with real job photos using the same file names.
- `sitemap.xml`, `robots.txt`: help Google find and index the site.

## How bookings work
The customer picks services, a date, a time slot, their address, name, phone and email, then taps "Send booking request". The site sends the booking straight to pristineoracleaning@gmail.com through FormSubmit (formsubmit.co, free, no server). The email's reply-to is the customer, so pressing Reply in Gmail sends the quote straight to them. If the send fails, the customer is shown a "Send by email" button instead.

**One-time activation:** the first booking sent from the live site makes FormSubmit email pristineoracleaning@gmail.com an "Activate Form" link. Until that link is clicked, bookings are not delivered. After activation, FormSubmit may offer a random alias for the email address; it can replace the address in the fetch URL in index.html to hide it from spam bots.

## Confirmed details (4 Dec 2026)
- Address: 10324 Ndlovu Street, Tembisa (Gauteng). Hours 07:00 to 18:00, 7 days a week.
- Pricing and payment: no prices on the site. The owner receives each booking and sends a quote with payment details by email.
- Social: Facebook and Instagram pages called "Pristine_ORA Cleaning". The correct spelling is Pristine with an i.

## Still needed
1. Exact Facebook page link (footer icon and "sameAs" in index.html). Instagram added: https://www.instagram.com/prestine_ora_cleaning/ (handle still spelled "prestine").
2. Domain name (suggestion: pristineora.co.za).

## Getting the Google business panel (later)
The panel on the right of Google results (address, reviews, phone, website) comes from a **Google Business Profile**, not from the website itself. The website prepares the ground; the profile makes the panel appear.

1. **Go live on a real domain.** Buy the domain, host the site (Netlify, Cloudflare Pages, GitHub Pages or a local host such as Afrihost/xneelo), and replace `https://www.pristineora.co.za/` in `index.html`, `sitemap.xml` and `robots.txt` if a different domain is chosen.
2. **Create the Google Business Profile** at business.google.com using exactly `Pristine_ORA Cleaning Services`. Category: "Carpet cleaning service" (add "Upholstery cleaning service", "Pressure washing service"). Because they do house calls, it can be set up as a **service-area business** that hides the home address and lists the suburbs served.
3. **Verify it** (Google usually asks for a short video of the business, equipment, or branded vehicle, or a phone/email code).
4. **Keep name, phone and area identical everywhere**. (website, Google, Facebook, directories). Use 072 213 2477 as the main number.
5. **Add photos, hours, services and the website link** to the profile.
6. **Collect reviews.** Copy the profile's "Ask for reviews" link into the `Leave a Google review` button on the site, and send it to every happy customer on WhatsApp.
7. **Submit the site to Google Search Console** and send it `sitemap.xml`.
8. Optional: list the business on free SA directories (e.g. Facebook page, Yellow Pages SA, Snupit, Bark) with the same details.

Searches for close spellings such as "Prestine Ora" or "PristineORA" are covered by the site's alternate names and FAQ; Google also corrects small spelling differences itself once the profile has reviews and activity.
