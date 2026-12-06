# Simbarashe & Rujeko wedding website

A standalone, responsive HTML/CSS/JavaScript wedding website. All photographs are
served from `src/images/`; the source does not include external fonts, trackers,
widgets or photo-CDN dependencies. Netlify adds its own hosting HUD to the live
Free-plan pages. The Get directions button opens the locally hosted
directions picture from the original reference; a separate link opens Google Maps.
The travel-plans form collects names, optional plus-one names and arrival/departure dates
through Netlify Forms. Wedding RSVP is intentionally omitted. Guests book their
own accommodation directly; there is no central accommodation booking.

## Local preview

With Python 3 installed:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory src
```

Open http://127.0.0.1:8000. `npm start` runs the same command if Node/npm are
available. No dependency installation or build step is required.

Check page navigation and cross-page links with
`python3 -m unittest discover -s tests`.

## Editing wedding details

The welcome page is `src/index.html`. The menu opens separate static pages,
not sections further down the home page: `wedding.html`, `dress-code.html`, `story.html`,
`party.html`, `gallery.html`, `schedule.html`, `travel.html`,
`international.html`, `travel-plans.html`, `gifts.html` and `questions.html`. Edit the relevant page
and the colour/typography variables in `src/styles.css`. Each content page
includes the same navigation with its current page marked; keep those menus
consistent when changing a destination. No router or build step is required.
The confirmed invitation is **15 August 2027 at 11:30am,
The Raintree Venue, Harare, Zimbabwe**, with directions to **1 Langhorn Lane,
Umwinsidale**. Times are local to Harare (UTC+02:00).

The full schedule,
bridal party headshots
are visibly marked as awaiting confirmation. Replace those messages only with
approved information. There is no payment processing on this website.
The couple's approved story is displayed in `src/story.html`; preserve their
wording when making layout changes.
The Questions page confirms an adults-only wedding and permits only plus-ones
already personally confirmed by the couple. Keep travel-plan guidance consistent
with this policy.

The supplied SR monogram is edited into `src/images/monogram.png`, with a
transparent background and muted green lettering to match the site. The bridal
party is linked from the story page and includes 11 named cards; the TBC card
has been removed. Simon, Tarrell and Itai use the supplied portraits cropped to
the existing 4:5 framing. To add a headshot, save it in `src/images/` and replace that
member's `headshot-placeholder` div with an image using `class="headshot"` and
descriptive alt text; keep the adjacent name heading.

The story page's "A little glimpse of us" and the menu's "Photos" links open
`gallery.html`; the photo grid is not displayed on the home page. The gallery's
back link returns to `story.html`. The home page redirects previously shared
section links such as `/#party` and `/#travel-plans` to their new pages when
JavaScript is available. All new menu links work without JavaScript.

The gallery contains 14 local photographs in responsive columns, preserving
portrait and landscape framing. The ten additional photos are resized to a
maximum 1800-pixel edge, subtly enhanced and exported without source EXIF metadata.
Gallery links open the full local photographs without JavaScript; JavaScript
adds a native modal viewer with previous/next controls, arrow keys and Escape to
close. FAQs use native keyboard-accessible disclosure elements.

## Dress code

`src/dress-code.html` is linked from every shared menu, immediately after The
wedding. It displays the supplied attire guide from `src/images/dress-code.jpg`
without cropping, with a full-size image link and readable HTML guidance.
The confirmed palette is champagne beige, taupe, mocha, caramel, cognac,
chocolate, espresso and dark brown. Ladies are asked to wear elegant styles;
gents can wear suits, blazers and smart attire in complementary shades.
White, ivory, cream and any shade of white are explicitly excluded. Keep the
Questions answer consistent with this page when updating the dress code.

## Gifts

`src/gifts.html` links to the couple's Wedding Shop registry and displays their
approved bank transfer details. The supplied QR image is served locally from
`src/images/gift-registry-qr.jpg`, with only excess side margins cropped.
CSS multiply blending makes its white background match the site's sage without
changing the QR pattern or removing its quiet border. Keep the QR destination
consistent with the registry link when updating it. Gifts and transfers are
handled outside this website; no payment details are collected from guests.
Guests can also bring a gift to the gifts table on the wedding day.

## International guest guide

`src/international.html` has Flights, Accommodation, Activities, Restaurants & bars
and Shopping categories. `src/guests.js` enhances the ordinary section links into accessible
tabs, supporting arrow keys, Home/End, direct fragment links and browser history.
Without JavaScript all categories remain visible and linked.
A note in Flights, below the Before you travel card, explains that private drivers will
be organised for international guests during their stay. Guests are encouraged
to bring US dollar cash, budgeting roughly US$20 per day, with driver arrangements
and payments managed centrally by the couple;
this is an estimate, not a guaranteed rate.

Descriptions are original summaries of the linked venues, checked in November
2026. Confirm routes and venue offerings again before the August 2027 wedding.
Air Zimbabwe's official London announcement confirms its direct Gatwick service;
do not treat published routes as a guarantee of future schedules or prices.
The Johannesburg route includes British Airways and Virgin Atlantic, with an
Airlink, Fastjet and South African Airways onward-flight selection. A Skyscanner
link lets guests compare flight options. RwandAir is also listed as a connection
via Kigali.
`travel.html#entry-requirements` reminds guests to check passport, visa and transit
requirements and links to the government's official eVisa application portal at
`https://www.evisa.gov.zw/app/index.html#/start`. No visa applications or passport
details are collected by this website.
Wild Is Life advertises wildlife visits and high tea/sundowners, while Bushman
Rock advertises wine-tasting lunches. These are independently booked suggestions,
not organised wedding events or accommodation bookings.
The Accommodation tab recommends Manna Resorts, Residence Hotel, Highlands
House and Hyatt Regency Harare The Meikles, with photographs and provider links.
Guests book directly with their chosen hotel. Recommendations are not
reservations; no rooms, rates or central bookings are arranged by this website.

Small local photographic previews are credited to their providers in the guide.
Their sources are Lion Park's game-drive page, Wild Is Life's sanctuary page,
Bushman Rock's day-trip page, Victoria 22's Wine Bar preview on its home page,
and the hotels' home pages.
Google and Facebook links are retained for the supplied places whose photos are
viewed on those services; Facebook may require sign-in. There are no embedded
third-party widgets or image requests during normal page loading.

## Travel-plans form

The form in `src/travel-plans.html` uses native HTML validation and Netlify Forms,
with a hidden honeypot for spam filtering. No JavaScript, browser-only storage,
payment collection or external form account is required. Arrival and departure dates can be
left blank when not yet confirmed. Plus-one names are optional, one per line.
Only the full name is required. Accommodation interest is no longer collected.
Keep the existing `travel-plans` form identity so earlier responses are preserved;
do not delete the form or historical submissions when updating its fields.

In the existing Netlify project's **Forms** settings, enable form detection
before deploying the form. After deployment, check that `travel-plans` appears
in Forms. Responses are available there to the project's authorized members;
use **Download CSV** to review the arrival details. Earlier responses may retain
the former accommodation-interest column. The standard `name` field identifies the guest in
Netlify's submissions list. Responses are not published in the repository or
on the website. Monitor the Free
plan's usage and limits in Netlify rather than upgrading automatically.

Netlify handles the POST and redirects accepted submissions to
`travel-thanks.html`. Local Python preview and the existing Azure static hosting
do not process these submissions: use the live Netlify website to submit, and
do not treat a local preview as a working backend. Verify new deployments with
a clearly labelled synthetic test response, not real guest information.

## Hosting

### Live Netlify website

The public website is https://simbaandrujeko.netlify.app/ on Netlify's Free plan.
It was deployed by uploading the contents of `src/`, with `index.html` at the
upload root. No build step is required.

This is a **manual upload**, not a Git-connected deployment. Pushing commits to
GitHub does not update this Netlify website. Publish an updated upload through
the existing `simbaandrujeko` project's Netlify dashboard to update the live site;
do not create another project. Upload **all** of `src/`, including every HTML
page. Netlify serves clean page URLs such as `/gallery`, `/party` and
`/travel-plans`, and rewrites the `.html` navigation links accordingly.

### Existing Azure workflow

The existing Azure Static Web Apps workflow serves `./src` directly, with no API
or build output directory. This implementation preserves those settings.
Azure deployment requires the repository's existing Azure deployment secret.
The workflow deploys on pushes to `main` and pull requests targeting `main`;
local preview alone does not deploy anything.