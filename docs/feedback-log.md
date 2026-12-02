# Feedback Log: Charter Fishing Tampa Bay

Every website change, newest at the top.

## December 2, 2026: Gratuity note and December promo

Requested by Danny (SWM brief "CFTB website changes: gratuity, December promo").

### Changes
- **Charters page (/charters/, the "Fishing Trips & Prices" page):** added a short "Gratuity" section after "Every trip includes": "Gratuity for your captain and crew is not included in the trip price and is always appreciated."
- **Every page:** added an orange announcement bar above the header: "December Special: Book a trip in December and get $150 off your next trip." with a link to the booking page (book.vallypro.com). On phones the button becomes a bold inline link so the bar fits on two lines.
- **Charters page:** added a promo callout at the top of the content with the same message, the fine print (small, dark text) and a booking button.
- The booking label is "Reserve a Date" (not "Book Now") to keep one booking label sitewide, per SWM page standards.
- The promo is not in any page title, meta description, schema, sitemap or llms.txt.

### Files
- `src/_data/promo.json` (on/off switch and promo text)
- `src/_includes/promo-bar.njk`, `src/_includes/promo-callout.njk`
- `src/_includes/base.njk` (bar include; header script keeps the home page header below the bar)
- `src/charters.md`, `src/assets/css/site.css`

### PROMO REMOVAL: January 1, 2027
Take the promo down on **January 1, 2027** unless the client extends it. To remove it, set `"show": false` in `src/_data/promo.json` and push. That removes the banner on every page and the callout on the Charters page in one step.

### Placeholders still open (confirm with the client)
- Does the offer count trips *booked* in December, or only trips *taken* in December? (Fine print currently says booked.)
- Deadline to use the $150 credit: `[a future trip taken by (date)]`
- How guests redeem it: `[How to redeem: mention the offer when booking your next trip.]`
- Limits: `[One credit per booking. Can't be combined with other offers.]` (minimum trip length? one per customer?)
- Start date of the promo on the site (now, or a specific date).

### Checks
- Built and screenshotted home, Charters and FAQ at 1280px and 390px: no sideways scrolling, bar does not overlap the header (including the home page's transparent header while scrolling), booking links go to book.vallypro.com.
- Local Lighthouse (mobile) on the home page: same range before and after (74 to 81 across runs, noise from local testing). Re-run PageSpeed Insights on the live home page after launch.
