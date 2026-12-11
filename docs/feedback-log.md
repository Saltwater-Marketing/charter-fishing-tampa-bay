# Feedback Log: Charter Fishing Tampa Bay

Every website change, newest at the top.

## December 11, 2026: December promo taken down

Requested by SWM: the December Special is not ready yet.

- Set `"show": false` in `src/_data/promo.json`. This removes the orange banner on every page and the promo callout on the Charters page. The promo files and text are kept, so it can go back up by setting `"show": true`.

## December 3, 2026: Offshore captain and Capt. Gonzalez bio corrections

Requested by the client (Capt. Ashmore), relayed by SWM.

- Capt. Hahn runs most offshore trips; Capt. Ashmore runs the rest.
  - Home page, "Offshore Fishing Past the Nine Mile Line" section: now says Capt. Hahn runs most offshore trips and Capt. Ashmore the rest ("your captain calls it straight" instead of "he").
  - Home page "Meet Our Captains" cards and Our Captains page (/about/) bios: Capt. Hahn runs most offshore trips; Capt. Ashmore runs some.
  - Offshore page (/offshore-fishing/): Capt. Hahn listed first and described as running most trips, Capt. Ashmore the rest.
- Capt. Gonzalez home page card: removed "One family's shark trip with him landed an 80 pound bull." (client: they catch much larger). Replaced with a line from a real Google review (Kim H., May 2025): Guests say he "knows the bay like the back of his hand."
- Not changed: the 80 pound bull shark still appears in Jason P.'s word-for-word review on the Shark page and as a highlight on the Reviews page.

## December 2, 2026: Gratuity note and December promo (live)

Requested by Danny (SWM brief "CFTB website changes: gratuity, December promo").

### Changes
- **Charters page (/charters/, the "Fishing Trips & Prices" page):** added a short "Gratuity" section after "Every trip includes": "Gratuity for your captain and crew is not included in the trip price and is always appreciated."
- **Every page:** added an orange announcement bar above the header: "December Special: Book a trip in December and get $150 off your next trip." with a link to the booking page (book.vallypro.com). On phones the button becomes a bold inline link so the bar fits on two lines.
- **Charters page:** added a promo callout at the top of the content with the same message and a booking button. No fine print: per Danny (Dec 2), the offer details are left off the site so people go book; the captains handle specifics when guests book.
- The booking label is "Reserve a Date" (not "Book Now") to keep one booking label sitewide, per SWM page standards.
- The promo is not in any page title, meta description, schema, sitemap or llms.txt.

### Files
- `src/_data/promo.json` (on/off switch and promo text)
- `src/_includes/promo-bar.njk`, `src/_includes/promo-callout.njk`
- `src/_includes/base.njk` (bar include; header script keeps the home page header below the bar)
- `src/charters.md`, `src/assets/css/site.css`

### PROMO REMOVAL: January 1, 2027
Take the promo down on **January 1, 2027** unless the client extends it. To remove it, set `"show": false` in `src/_data/promo.json` and push. That removes the banner on every page and the callout on the Charters page in one step.

### Placeholders
None on the site. Fine print was dropped at Danny's request, so booked vs. taken, the credit deadline, redemption and limits are not stated on the site. The captains should know how they will honor it.

### Checks
- Built and screenshotted home, Charters and FAQ at 1280px and 390px: no sideways scrolling, bar does not overlap the header (including the home page's transparent header while scrolling), booking links go to book.vallypro.com.
- Local Lighthouse (mobile) on the home page: same range before and after (74 to 81 across runs, noise from local testing). Re-run PageSpeed Insights on the live home page after launch.
