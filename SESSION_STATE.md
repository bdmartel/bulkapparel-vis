# Session State
**Updated:** 2026-11-30 09:20
**Chat:** bulkapparel-deals-check

## Currently Working On
The Cyber Monday check is done and texted to Ben (Nov 30). All three deal checks Ben asked for on Nov 18 are finished; nothing is running.

## Done This Session
- Cyber Monday check (Nov 30): code CMSALE15 takes 15% off any size order, today only, with free shipping kept at $79. It beats Black Friday (12%) and Nov 18 (7%), and unlike before the code also replaces the bulk discount on big orders ($1,078 came to $916.64 against $970.56). 1717 prices unchanged. Findings in DEALS-2026-11-30.md, texted to Ben.
- Claude's replace tags brought up to date with the new order (Nov 27 evening): shirts whose replacement is now ordered carry "claude: replacement ordered"; the ones still to buy keep "claude: replace".
- New order added to the bought list (Nov 27 evening): Ben placed a fourth BulkApparel order that day; its lines were read from his order history and added to the bought list and bought tags on the color page (kept on the server, not in this public repo).
- Phone fixes on the color page (Nov 27): Tags row moved out of Filters; the single-color viewer now clears the phone's status bar, has a round close button on the photo and closes on a swipe down (its buttons had been hidden under the status bar).
- Add to cart button on the color page (Nov 27): one in each color's tag row with a size picker, one in the Select bar. In Safari (his phone) it fills the BulkApparel cart and lands on the cart page; in Chrome on a computer the store drops such adds, so there it opens the store page on that color and size. A color tagged qty 2 adds two. Details in CLAUDE.md.
- Claude's own condition tags from Ben's floor photo (Nov 27): replace, worn but keeping, good, and check name on the close calls, each starting with "claude:" and drawn in blue so they stand apart from his. Ben's own tags were left alone. Which colors got which is on the page only (signed in), not in this public repo.
- Naming real shirts from photos (Nov 27): the neck labels carry no color name, so a shirt is named by narrowing to the colors tagged bought and comparing against the model photos. Edit tags (rename a tag everywhere) is live on the color page. Lesson in CLAUDE.md.
- Tags on the color page (Nov 27, from the ops session): the 17 colors Ben has bought are tagged bought, with order dates; Select for bulk tagging, a tag row on each color, Tags filter with only/not. Synced for him when signed in. Details in CLAUDE.md.
- Black Friday check (Nov 27): the Thanksgiving code GRATEFUL10 still works and takes 10% off any order under $1,000, with free shipping kept. At $1,000 and up nothing changed (bulk discount, codes refused). No separate Black Friday sale, 1717 prices unchanged. Findings in DEALS-2026-11-27.md, texted to Ben.
- Earlier: Nov 18 baseline in DEALS-2026-11.md; Black Friday and Cyber Monday reruns set up.

## Next Steps
### For Ben
- **Check four shirt names on the color page at bulkapparel.benmartel.com.** Claude named your shirts from the floor photo and tagged each one replace, worn but keeping, or good. Four were close calls between two similar shades, and those four carry the blue tag "claude: check name". Tap that tag in the Tags row to see them; if one is the wrong shade, tell Claude which and it will move the tags.
### Waiting on someone else
- Nothing.
### For Claude
- Nothing.

## Key Decisions / Context
- Safari on the Mac has a guest BulkApparel cart holding two Yam M from the button test (Nov 27); Safari cannot be scripted to empty it. Harmless, nothing ordered.
- The Cyber Monday job (`com.benmartel.bulkapparel-cybermonday` in LaunchAgents) ran on Nov 30 and has no further work; it runs `scrape/bf_job.py`, which opens a Remote Control session here with the task, and texts Ben if the session cannot start. Needs the Mac on, cmux and Chrome running.
- Chrome on the Mac is signed in to Ben's BulkApparel account again (he signed in Nov 27 evening). The Nov 30 cart test ran in his account cart, which was empty before and was emptied after.
- Ben, Nov 27: browser work must not take focus while he is at the Mac. Open tabs in the background of the rearmost Chrome window (make the tab, then set that window's active tab back), never `open location` or activate.
- Codes as of Nov 30: CMSALE15 (15%, billed as Cyber Monday only), BFSALE12 (12%, still working), AUTUMN7 (7%, still listed); GRATEFUL10 has expired.
- `scrape/site.py` drives Chrome through Apple Events. Cart page notes for Monday: the code box is `#formCouponDesktopInput` with button `#couponid`, the quantity box is `input.input-quantity.qty`, and the summary is `.new-cart-sidebar__container`. After applying a code over $250 the summary shows the old bulk line until the cart page is reloaded.
- Pushing to main deploys the public site at bulkapparel.benmartel.com and the repo is public, so keep private details out of commits.
