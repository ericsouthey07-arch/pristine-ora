# Pristine_ORA Cleaning Services website

A one-page, mobile-first website. No database or server needed, so it can be hosted almost anywhere for free or cheaply.

## Files
- `index.html`: the whole site (layout, styles, booking form). Search it for `EDIT:` to find every placeholder.
- `images/`: photos (cropped from the client's banner for now). Replace with real job photos using the same file names.
- `sitemap.xml`, `robots.txt`: help Google find and index the site.

## How bookings work
The customer fills in the form and taps "Send booking request". The site sends the booking to pristineoracleaning@gmail.com through Web3Forms (web3forms.com, free tier 250 submissions/month). The access key is WEB3FORMS_KEY in index.html; it is meant to be public. The email's reply-to is the customer, so pressing Reply in Gmail emails the quote straight to them. If sending fails or takes over 20 seconds, the customer gets a "Send by email" button instead. (FormSubmit was used first but stopped responding on 6 Dec 2026; it is only used if WEB3FORMS_KEY is empty.)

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
6. **Collect reviews.** The `Leave a Google review` button on the site opens the profile's review form. Send the same link to every happy customer on WhatsApp: https://search.google.com/local/writereview?placeid=ChIJ4-UtEjHE-a8R7_tHzlSnXls
7. **Submit the site to Google Search Console** and send it `sitemap.xml`.
8. Optional: list the business on free SA directories (e.g. Facebook page, Yellow Pages SA, Snupit, Bark) with the same details.

Searches for close spellings such as "Prestine Ora" or "PristineORA" are covered by the site's alternate names and FAQ; Google also corrects small spelling differences itself once the profile has reviews and activity.
