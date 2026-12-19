# Daylance
A freelancer organizer that keeps schedules, clients, income, content and messages in one place, because a freelancer's work is usually scattered across many apps.

## MTM1544 Week 7

### Breakpoints (found by widening the browser in Chrome DevTools)

I started at 320px and widened the browser slowly, noting where the layout stopped looking right.

- **~401px:** below this, the 5 nav links wrap onto two lines. No media query needed, `flex-wrap: wrap` handles it.
- **600px (2 columns):** at 599px one card was over 550px wide with lots of empty space. At 600px two cards fit (~260px each) without "Upcoming Tasks" wrapping onto two lines.
- **720px (header):** below this, "Daylance" and the nav links are too crowded to sit side by side, so the header stays stacked. This was 600px before styling, but once the nav links got padding they wrapped onto 2 rows next to the name from 600-699px. At 720px they fit on one row.
- **880px (3 columns):** from 880px, three cards fit side by side without looking cramped. Recent Messages becomes a tall column on the right, like my desktop mockup.

## Container query
- `.card` is a container (`container-type: inline-size`, `container-name: card`).
- At 500px+ card width, the card's items sit side by side using Grid.
- Tested in two spots: from 600-879px, Recent Messages spans 2 columns (wide spot), so its messages sit in a 2-column grid, while the other cards (narrow spots) stay stacked at the same screen width.

## Small-screen decisions (not shown in the mockup)
- **Header:** the name stacks above the nav on phones, and links wrap instead of shrinking, so all 5 pages stay easy to tap.
- **Cards:** 1 column on phones instead of a sideways scroll, keeping the same order as desktop, with a thin Muted border so each card stays defined.
- **Recent Messages:** spans 2 columns from 600px so the grid has no empty gap, then becomes a tall right-hand column from 880px.
- **Form:** fields are full width so they're easy to tap. Radio options stack one per row so a label never gets split from its button.
- **Table:** stays a table on phones. At 320px all 4 columns still fit, so no horizontal scroll was needed. Text is left-aligned to match the page.
- **100dvh:** used `min-height: 100dvh` on the wrapper so the footer stays at the bottom of short pages.

## Fluid sizing
- Site heading originally used `clamp(1.75rem, 1rem + 3vw, 2.75rem)`. Replaced in Week 12 by the fixed 3-size type scale (see Week 12).
- Intro text and forms are capped at `max-width: 65ch`.
- `img { max-width: 100%; height: auto; }` applied site-wide.

## Testing
- **Real phone:** iPhone 13, Safari. Homepage and calendar page checked. Found that iOS Safari shows date/time inputs wider than other fields. The full fix was added in Week 8 (see Week 8 testing).
- **Second browser:** Safari on Mac (I normally use Chrome).
- **Chrome DevTools:** checked every width from 320px to 1440px with no horizontal scroll.

## MTM1511 Midterm: Multi-Page Site

### Pages
- index.html: Home dashboard (profile avatar, welcome, Quick Actions, To Do List, Upcoming Tasks, October mini calendar, Recent Messages)
- calendar.html: Add an Event form and a table of upcoming events
- messages.html: Recent client messages and a Send a Message form (the site's contact form)
- income.html: Table of client payments with a total
- content.html: Empty uploads state, upcoming posts, and content ideas
- result.html: Confirmation page that both forms submit to. It isn't in the nav because it's a confirmation page, but it's linked under the Calendar form so it isn't an orphan.

### Departures from the plan
- The brief suggests Home, About, Projects/Work and Contact pages. Daylance follows my Week 5 site map instead, using app-style pages (Calendar, Messages, Income, Content) that suit a freelancer tool.
- The contact form lives on the Messages page ("Send a Message"), since that's where a freelancer contacts clients.
- The Content page shows an empty-state section ("No content uploaded yet") with a folder icon. In a finished version, this would only appear when a user has no uploads.
- The Home page shows a default profile avatar that users would later replace with their own photo.

### Folders and files
- images/: profile-avatar.jpeg, profile-avatar-2x.jpeg, folder-icon.png and og-calendar-image.jpeg
- style.css: all styles for the site

### Image credits
- Profile avatar by WandererCreative from Pixabay: https://pixabay.com/vectors/blank-profile-picture-mystery-man-973460/
- Folder icon by janjf93 from Pixabay: https://pixabay.com/vectors/folder-flat-design-icon-symbol-2103508/
- App icons (mail, message-circle, users-round, camera) from Lucide: https://lucide.dev (ISC licence)
- Open Graph preview image: designed by me in Canva

### Accessibility and validation testing (Nov 8, 2026)
- Keyboard test: PASSED on all 6 pages. Skip link appears on the first Tab, focus is visible on every link and form control, and both forms submit using only the keyboard.
- Lighthouse Accessibility: PASSED with 100% on all 6 pages.
- W3C Markup Validator: PASSED with zero errors on all 6 pages.

### Note on forms
Both forms use method="post" because they send new data that includes client details, which shouldn't appear in the URL. On GitHub Pages, submitting a form shows a "405 Not Allowed" error because static hosting can't receive POST data. The forms are built correctly and would work on a real server.

## MTM1544 Project: Styling the MTM1511 Midterm Site

- One external stylesheet (style.css) linked from all 6 pages, with `box-sizing: border-box` set globally.
- Typography: system font stack ending in `sans-serif`, all font sizes in `rem`, `line-height` 1.6 for body text and 1.2 for headings.
- Colour palette: 5 colours named by job (Page, Card, Text, Muted, Brand), cut down from 13 in Week 12. Every pair is documented with its contrast ratio at the top of style.css.
- Grid: page layout on `.wrapper` (header / main / footer), dashboard cards, upcoming posts, and forms.
- Flexbox: header, nav links, welcome section, Recent Messages rows, empty uploads box.
- Mobile-first: `min-width` queries only, at 600, 720 and 880px, each chosen from where the content broke (see Breakpoints above).

### Why Grid and Flexbox where I used them
- **Grid for the page and the dashboard:** both are two-dimensional. The wrapper needs rows that size differently (`auto 1fr auto`) so the footer stays at the bottom. The dashboard needs rows and columns at the same time, because Recent Messages spans 2 rows on the right like my mockup. Flexbox only lays things out in one direction, so it can't do that.
- **Flexbox for the nav bar:** the links are one row of items with different widths that just need to sit side by side and wrap on small screens. That's a one-dimensional problem, so Flexbox with `flex-wrap` and `gap` fits, and there are no columns to line up.

### How the palette works on a new page
The colours are named by job, so a page I haven't built (for example, a Settings or Invoice page) would use them the same way: Page for the background and tiles, Card for grouped content, Text for headings and body text, Muted for helper text and borders, and Brand for the main button and current page. No new colours would be needed, and every pair is already checked.

### Week 8 testing
- Chrome DevTools: all 6 pages checked from 320px to 1440px, no horizontal scroll.
- Real phone (iPhone 13, Safari): found the date and time fields running off the right edge of the Calendar page, because Safari's built-in date styling ignores `width: 100%`. Fixed with `appearance: none` (and `-webkit-appearance: none` for Safari) on those two fields. Re-tested: all pages fit with no layout breaks.
- W3C CSS Validator: 0 syntax errors in my own code. It flags 3 lines (`container-type`, `container-name`, `@container`) for my container query. As the Week 7 Container Queries module says, "The W3C CSS Validator has not caught up yet and will report an error here. That is the tool lagging the specification, not a problem with your code." The 1 warning is `-webkit-appearance`, which I kept on purpose because Safari on iPhone needs it to keep the date and time fields on screen.
- Lighthouse Accessibility and keyboard test re-run after styling: PASSED.

## MTM1544 Week 10: Accessible Styling Pass

### Keyboard test (before changes)
- PASSED on all 6 pages with the mouse put away. Every link, button and form field could be reached and used with Tab and Enter, focus was always visible, and both forms worked with only the keyboard. No issues found.

### Changes
- **Focus styles:** I already had a `:focus-visible` outline (`3px solid #b45309`, `outline-offset: 3px`) on links, buttons, inputs, selects and textareas. Contrast on every background it sits on: 4.74:1 on Page, 4.94:1 on Surface, 4.08:1 on Card and 4.15:1 on Brand tint. All are over 3:1. I changed the bare `:focus` on the nav links and buttons to `:focus-visible` so the hover colour doesn't show after a mouse click.
- **rem:** Most of my sizes were already in rem. I converted the last few px values: the wrapper `max-width` (75rem), the card `min-height` (12.5rem), the skip link padding, the container query `minmax` and the empty-state icon width. I kept px on borders, border-radius, the skip link's `top: -100px` and the 1px `.visually-hidden` box, because those shouldn't grow with text.
- **Visually hidden:** I added the `.visually-hidden` class and used it on the Recent Messages headings. The icon squares are a `::before` pseudo-element, so screen readers skip them, and the headings only read as "Email", "Messenger" and "Instagram". Now they read as "Email messages", "Messenger messages" and so on.
- **Skip link:** On all 6 pages, pointing to `#main-content`. It has `top`, `left`, `z-index` and `background-color`, so it actually shows up when it gets focus.
- **Reduced motion:** Added the `prefers-reduced-motion` block at the bottom of style.css. `!important` is OK here because this rule has to override any other rule that sets motion.

### Week 10 testing
- **Reduced motion:** Turned on `prefers-reduced-motion: reduce` in the DevTools Rendering panel. The Styles panel showed the rule at the bottom of style.css applying, with all 4 properties active. Nothing visibly changed because I don't have any animations yet. It'll matter in Week 13.
- **200% zoom:** PASSED on all 6 pages in Chrome. Nothing was cut off or overlapped, there was no sideways scrolling, and everything was still reachable. I think it held up because my sizes are in rem, the cards use `min-height` instead of a fixed height, and the nav links wrap with `flex-wrap`.
- **Lighthouse Accessibility:** PASSED with 100% on all 6 pages.
- **axe DevTools:** PASSED with 0 issues on all 6 pages (WCAG 2.1 AA).
- **Keyboard test (after changes):** PASSED on all 6 pages.
  - The skip link showed up on the first Tab, and Enter took me past the nav into the main content.
  - The orange focus ring showed on everything, including the blue "Add to Calendar" button. The 3px offset leaves a gap of page colour so the ring doesn't blend into the blue.
  - On the desktop dashboard (880px+), Tab went through the cards in the order I read them, even though `grid-auto-flow: column` changes the layout.
  - Clicking a button with the mouse showed no outline, but tabbing to it did, so `:focus-visible` is working.

### What the manual test caught that automation missed
Lighthouse gave me 100% and axe found 0 issues, but neither one could check these:
- **Bare `:focus` rules:** Both tools passed the site while my nav links and buttons still used bare `:focus`. I only caught this by going through my stylesheet against the assignment requirements.
- **Recent Messages headings:** Both tools passed headings that only said "Email", "Messenger" and "Instagram". A heading just has to exist to pass. It took me looking at it to see it didn't make sense without the icon.
- **Skip link:** The tools can tell the link is there, but not that it actually shows up and moves focus to the main content. I had to tab to it.
- **Tab order:** Nothing automated compares the tab order to the order the cards appear on screen. I checked that myself on the desktop layout.
- **Mouse vs. keyboard focus:** I had to click and then tab to make sure the outline only shows for keyboard users.

## Week 11: Custom properties, tokens and dark theme

### Token system
All repeated values are hoisted into `:root` and named for meaning, not appearance. Categories: colour, spacing, border radius, type sizes and border widths. The palette table at the top of `style.css` lists every colour token with its light and dark value and what it is used for.

### Spacing scale
All padding, margins and gaps use a five-step scale instead of one-off numbers:
`--space-xs` 0.25rem, `--space-sm` 0.5rem, `--space-md` 1rem, `--space-lg` 1.5rem, `--space-xl` 2.5rem.

| Selector | Before | After |
|---|---|---|
| `p` | `margin: 0 0 0.5rem;` | `margin: 0 0 var(--space-sm);` |
| `main` | `padding: 1.5rem 0 2.5rem;` | `padding: var(--space-lg) 0 var(--space-xl);` |
| `.nav-list a` | `padding: 0.5rem 1rem;` | `padding: var(--space-sm) var(--space-md);` |
| `#welcome img` | `margin-bottom: 0.75rem;` | `margin-bottom: var(--space-md);` |

Most values stayed the same and just got a name. The avatar's 0.75rem margin wasn't on the scale, so it was moved to the nearest step (`--space-md`, 1rem). Every gap on the page now comes from the same five values, so spacing stays consistent and changing one token updates it everywhere.

Full diff: https://github.com/shep0199/Daylance/commit/31eb0ecc87

### Variant via override
The highlighted card is built by overriding one variable, `--card-background`, instead of redeclaring `background-color`. Because `var()` is resolved on each element, the `.card` rule's background picks up the brand tint wherever `.card-highlight` is applied.

### Dark theme
The dark theme uses `@media (prefers-color-scheme: dark)` and only overrides colour variables, so no styling rules are duplicated. Every text/background pair was checked in the WebAIM Contrast Checker for both themes, and all results are recorded in the comment at the top of `style.css`. Two colours were changed because of testing: the card hover border (dark) and the focus outline (light).

### Nesting
The navigation is one nested block. `a` without `&` is a descendant selector (`.nav-list a`), while `&:hover` and `&[aria-current="page"]` attach to the link itself.

### Validation
The W3C validator only flags `container-type`, `container-name` and `@container`, because it hasn't caught up with container queries yet. These are supported in all modern browsers. The `-webkit-appearance` warning is the intentional iOS Safari date/time fix.

## MTM1544 Week 12: Visual Design Cutting-Back Pass

### Self-audit (done before any changes)

#### 1. Squint test (hierarchy)
I zoomed the browser out to about 25% and noted what my eye landed on first, second and third on each page, then checked if that order matched what matters most.

- **Home:** I notice the teal Recent Messages card first, then the brown cards as one block, then "Daylance" and "Dashboard" together. The teal card standing out is intended, because it's my highlighted card variant. The problem is that "Daylance" and "Dashboard" are the same size and weight, so there's no single primary heading. The card headings are also so small that the empty coloured boxes outrank the words inside them.

- **Calendar:** I notice the "Add to Calendar" button first, then the brown table header, then the form as one block. The button standing out works because it's the main action on the page. The problem is that the page title "Calendar" barely registers. It's smaller than the site name and close to the size of the section headings "Add an Event" and "Your Week". The brown table header also gets noticed before the "Your Week" heading and the events themselves.

- **Messages:** I notice the "Send Message" button first, then the Recent Messages tiles, then the form. Both work, since the button is the main action and the tiles group each message clearly. The problem is that the page title "Messages" looks identical to the section headings "Recent Messages" and "Send a Message", because it's an h2 here. The site name is still the h1 on Messages, Content and Result, so "Daylance" outranks the page topic.

**Overall:** my main actions (buttons) and highlighted card are ranked correctly, but my page titles are not. Across the site the page title is either tied with the site name or the same size as section headings, so pages don't have a clear primary level.

#### 2. Near-duplicates (contrast)
I searched style.css for every font-size, font-weight, colour and border-radius value and looked for ones that are almost the same but not quite. These read as mistakes rather than deliberate choices.

- **Type sizes:** 1rem (body), 1.125rem (lead) and 1.25rem (subheading) are only 2px apart, so the difference between them is too timid to notice. The welcome paragraph on Home uses 1.25rem, but the intro paragraphs on the inner pages use 1.125rem, even though both do the same job (intro text under the page title).
- **h1 sizes:** there are two different `clamp()` values for big headings: `clamp(1.75rem, 1rem + 3vw, 2.75rem)` on the site name and `clamp(2rem, 1.5rem + 2vw, 2.75rem)` on "Dashboard". They end at the same size, so they compete. The h1 on Calendar and Income has no size set at all, so it uses the browser default. That's three different h1 styles.
- **Font weights:** 600, 700 and 800 are all in use. 600 (labels, legend, caption, buttons) and 700 (current nav link, table totals) are hard to tell apart.
- **Colours:** Page `#FAF6F5`, Surface `#FFFDF9` and Stripe `#F6F2EB` are three near-identical whites. Link and Brand are the same hex (`#247A6D`) in light mode, and Card hover is just a copy of Text, so some of my tokens aren't separate decisions.
- **Border radius:** 8px (icon), 10px (control) and 14px (tile) are near-duplicates, and so are 20px (card) and 32px (large card).

#### 3. Misaligned edges (alignment)
I imagined vertical lines down each page and used the DevTools element overlay to check where text actually starts.

- **Mobile header (under 720px):** when the header stacks, "Daylance" sits on the left edge of the page, but the text of the first nav link ("Home") starts 1rem in, because the links have `padding: var(--space-sm) var(--space-md)`. The two lines of the header don't share an edge.
- **Table caption (Calendar and Income):** the caption has `padding-left: 0`, but the table cells have 0.5rem of padding, so the caption text and the column text sit on two different edges.
- **What's working:** the welcome section, page headings, intro text, forms and cards all line up on the same left edge. Centring is only used on the short empty-state message on Content, which is the right place for it.

#### 4. Grouping via spacing (proximity)
I checked the space inside each group against the space between groups, using the margin, padding and gap overlays in DevTools.

- **Content page, "Upcoming Posts":** the heading is a grid item, so it gets the 1rem grid gap plus its own 0.5rem bottom margin. The heading ends up 1.5rem from its tiles while the tiles are only 1rem apart, so the heading floats away from the group it labels.
- **Message and post tiles (Messages and Content):** each tile has 1rem of padding inside and 1rem of space between tiles. The space inside equals the space outside, so the tiles don't separate as strongly as they should.
- **Dashboard cards on mobile:** 1.5rem of padding inside each card and a 1.5rem gap between cards, the same problem.
- **What's working:** form labels sit 0.25rem from their input and 1rem from the next field, so each label clearly belongs to its own field. Sections are separated by 2.5rem, which is bigger than any space inside them.

#### 5. Decision count
I counted every distinct value currently in use in style.css.

| Category | Before | Values | Target |
|---|---|---|---|
| Font sizes | 8 | 0.875rem, 1rem, 1.125rem, 1.25rem, 1.75rem, two different h1 clamps, browser-default h1 | ~3 |
| Colours | 13 distinct (15 tokens) in light theme | Page, Card, Brand tint, Brand/Link, Brand hover, Text/Card hover, Muted, Surface, Divider, Field border, Stripe, Button text, Focus | 4-5 |
| Spacing | 5 | 0.25, 0.5, 1, 1.5, 2.5rem | ~5 |
| Font weights | 4 | 400, 600, 700, 800 | not required |
| Border radius | 6 | 8px, 10px, 14px, 20px, 32px, 50% | not required |

Spacing is already on target from Week 11. Font sizes and colours are where most of the reduction needs to happen.

#### Before screenshots
Saved in `screenshots/week-12/` before any CSS changed:
- `before-hierarchy-home.png`: site name and "Dashboard" competing
- `before-hierarchy-messages.png`: page title same size as section headings
- `before-alignment-header.png`: mobile header, name and nav on different edges
- `before-alignment-table.png`: table caption off the column edge
- `before-proximity-content.png`: "Upcoming Posts" heading floating from its tiles

#### Root causes
- **Hierarchy:** my heading sizes were picked one element at a time instead of from one scale, so page titles, the site name and section headings ended up too close in size. The h1 fix from Nov 15 was only applied to 3 of 6 pages, so the site name is still the h1 on Messages, Content and Result.
- **Contrast:** I added tokens in Week 11 by naming every value I already had, instead of deciding how many I actually needed. That kept near-duplicates (three near-whites, 1rem/1.125rem/1.25rem) as separate decisions.
- **Alignment:** padding was added to the nav links and table cells for click area and readability, but nothing pulled the text back onto the page's left edge.
- **Proximity:** I used the same spacing token for inside and between groups (1rem in tiles, 1.5rem in mobile cards), and a heading margin stacks on top of the grid gap.

### Reduced token set

#### Font sizes (8 → 3)
Built from the Week 12 type scale (base 1rem, ratio 1.25), one size per hierarchy level.

| Token | Value | Level | Used for |
|---|---|---|---|
| `--size-title` | 1.953rem | Primary | Page titles |
| `--size-heading` | 1.5625rem | Secondary | Section headings, card headings, site name |
| `--size-body` | 1rem | Supporting | Body text, h3, intro text, tables, footer, tile details |

Removed `--size-small`, `--size-lead`, `--size-subheading`, the 1.75rem h2 and both clamps. Supporting text is set apart with the muted colour instead of a smaller size.

#### Colours (13 → 5)
| Token | Light | Dark | Used for |
|---|---|---|---|
| `--colour-page` | #FAF6F5 | #201D1B | Background, fields, tiles, tables, text on brand |
| `--colour-card` | #A68E84 | #493D37 | Dashboard cards and table header |
| `--colour-text` | #1B1F3B | #F5F0EC | Text, headings, focus, hover borders, button hover |
| `--colour-muted` | #5E5850 | #C7BEB7 | Secondary text, placeholders, borders |
| `--colour-brand` | #247A6D | #8DDCC8 | Buttons, links, radio, current nav, highlighted card |

Merged: Surface → Page (near-duplicate whites), Link → Brand, Card hover → Text, Brand tint → Brand, Brand hover → Text, Divider and Field border → Muted, Button text → Page, Focus → Text. Removed: Stripe.
Kept the brown Card colour so the four dashboard boxes stay part of the design, with the highlighted card in Brand so it still stands apart.
Rules: text on Brand uses Page. Muted text and links are never placed on Card, because they fail there.

| Pair | Light | Dark |
|---|---|---|
| Text on Page | 14.98 | 14.81 |
| Text on Card | 5.23 | 9.25 |
| Muted on Page | 6.55 | 9.16 |
| Brand on Page | 4.80 | 10.54 |
| Page on Brand | 4.80 | 10.54 |
| Page on Text (button hover) | 14.98 | 14.81 |

#### Spacing (5 → 5)
Kept the Week 11 scale: 0.25, 0.5, 1, 1.5, 2.5rem.

#### Not reduced this pass
- Font weights (600, 700, 800) and border radii (8, 10, 14, 20, 32px, 50%) were flagged in the audit but are outside the brief's targets (font sizes, colours, spacing), so I left them for a later pass.

### Rebuild
- Rebuilt style.css from the reduced set: 3 font sizes, 5 colours, 5 spacing values.
- Removed: the Surface colour (merged into Page), the brand tint, link, brand hover, divider, field border, stripe, button text, focus and card hover colours, the table stripes, the 1.75rem h2 and both fluid heading clamps.
- Kept the brown Card colour for the four dashboard boxes. The highlighted Recent Messages card now uses full Brand green instead of the lighter tint, so it still stands apart from the other cards without a 6th colour.
- Text on Brand now uses Page, and in dark mode buttons are light green with dark text, so one Brand token works for buttons and links in both themes.
- style.css went from 756 lines to 669.

#### Testing
- Light and dark mode checked at 320px, 600px and 1200px on Home, Calendar and Income.
- 320px: the Income table still fits with no horizontal scroll.
- 600px: "Upcoming Tasks" and "View Calendar" both wrap onto two lines because of the larger card headings, but nothing overlaps.
- Keyboard: the focus ring shows on every link, field, button and the current nav link on Home and Calendar.

### Documented fixes

#### Fix 1: Hierarchy (page titles)
- **Audit finding:** on Messages, Content and Result, the page title was an h2, so it looked the same as section headings, and the site name was the h1.
- **Root cause:** the Nov 15 heading fix was only applied to 3 of 6 pages.
- **Fix:** changed the site name to `<p class="site-name">` and the page title to `<h1>` on all 3 pages, and removed the unused `.site-header h1` selector. Page titles now use `--size-title`, one level above section headings.

Before: ![Messages before](screenshots/week-12/before-hierarchy-messages.png)
After: ![Messages after](screenshots/week-12/after-hierarchy-messages.png)

(The Home page tie between "Daylance" and "Dashboard" was already fixed by the rebuild, since the site name now uses `--size-heading`.)

#### Fix 2: Alignment (mobile header)
- **Audit finding:** at 375px, "Home" started 1rem in from "Daylance".
- **Root cause:** the nav links have 1rem of side padding for click area, but nothing pulled the text back onto the page edge.
- **Fix:** `.nav-list { margin: 0 calc(var(--space-md) * -1); }` pulls the list out by the link padding, so the text lines up with "Daylance" on mobile and the header line's right end on desktop. The links keep their padding for tapping.

Before: ![Header before](screenshots/week-12/before-alignment-header.png)
After: ![Header after](screenshots/week-12/after-alignment-header.png)

#### Fix 3: Proximity (Upcoming Posts)
- **Audit finding:** the "Upcoming Posts" heading sat 1.5rem from its tiles, but the tiles were only 1rem apart.
- **Root cause:** the heading's 0.5rem margin stacked on top of the 1rem grid gap.
- **Fix:** `margin-bottom: calc(var(--space-sm) * -1)` on the heading cancels half the gap, so it sits 0.5rem from its tiles, matching every other heading on the site.

Before: ![Upcoming Posts before](screenshots/week-12/before-proximity-content.png)
After: ![Upcoming Posts after](screenshots/week-12/after-proximity-content.png)

## MTM1511 Week 12: Code Quality and Validation

### Page validated
- calendar.html: the most complex page on the site (about 257 lines). It holds both the Week 7 Add an Event form and the upcoming events table.

### First validation run
- Tool: W3C Markup Validation Service, Validated by File Upload
- Result: 0 errors, 0 warnings. The page was already clean from the Week 11 SEO pass, so no markup fixes were needed.

### File and folder names
- Checked every file and folder against the course convention: lowercase, hyphenated, descriptive.
- Deleted mtm-1511-assignment5.pdf (my Week 5 site map and wireframes). It wasn't used by the site, and "assignment5" didn't describe what the file was. No pages linked to it, so no links needed updating.
- Removed .DS_Store files (hidden Mac system files) that had been committed before .gitignore could catch them.
- Kept README.md in capitals, since that's the standard name for a repo's readme.
- Checked every href, src and form action on all 6 pages. Each one points to a file that exists, with matching case.

### Comments
- Added section markers in the course format (`<!-- ===== Label ===== -->`) to every major region of calendar.html: skip link, page wrapper, site header, main navigation, main content, calendar intro, Add an Event form, Your Week table and site footer.
- Added end markers to the long regions (page wrapper, main content, form and table) so it's clear where each one closes.
- Rewrote comments that only named the element (like "Intro" and "Wrapper: holds all page content") so they explain why the code is there.
- Kept the existing why comments: why the form uses post, why two table cells use colspan, and why the table holds sample rows.

### Dev tools check
- Inspected calendar.html in Chrome DevTools (Live Server).
- **Elements panel:** expanded every level from body down. Nesting matches the plan: skip link, then the wrapper holding the header (site name and nav), main (intro, form and table sections) and footer. The table has caption, thead, tbody and tfoot in order. No nesting problems found. The data-new-gr-c-s-check-loaded attribute on body comes from my Grammarly extension, and the "Code injected by live-server" comment and script at the end of body come from the VS Code Live Server extension. Neither is in my code.
- **Console:** found a red 404 error for favicon.ico. The browser requests a tab icon automatically, and the site has no logo yet. Fixed by adding an empty icon link (href="data:,") to all 6 pages, to be replaced with the real logo later. After a hard refresh, the Console shows no errors.

### Final validation run
- Tool: W3C Markup Validation Service, Validate by URI (live GitHub Pages URL)
- Result: 0 errors, 0 warnings after the comment and favicon changes.

## MTM1544 Week 13: Transitions and Motion

### Reduced-motion guard
- Confirmed the Week 10 prefers-reduced-motion guard is still the last rule in style.css, so it overrides every transition added this week. All new motion CSS goes above it.

### Motion tokens
- Added --motion-duration (200ms) and --motion-ease (ease-out) to :root, so every transition on the site shares one speed and one easing, the same way the Week 11 colour and spacing tokens work.
- 200ms sits inside the 150-250ms range for hover and focus feedback. ease-out starts fast and slows down, so the response feels immediate.

### Transitions: nav links and buttons
- Added transitions to the base rules (.nav-list a and button), not to :hover, so each change eases in and also eases back out.
- Named only the properties that change: background-color and color on nav links, background-color on buttons. No transition: all.
- Both use --motion-duration and --motion-ease, and both already had matching :hover and :focus-visible rules, so keyboard users get the same fade.

### Transitions: links
- Plain links had no hover state, so there was nothing to transition. Added a matching a:hover and a:focus-visible rule: colour changes from Brand to Text (the same as the button hover) and the underline thickens from 1px to 2px.
- The underline change is what makes the "View Calendar" card link respond, because it's already Text-coloured. Brand stays off Card, following the Week 12 contrast rule.
- The transition is on the base a rule, names only color and text-decoration-thickness, and uses the existing border-width tokens, so no new values were added.

### Card lift
- Dashboard cards lift 4px with transform: translateY(-4px) and move from a soft resting shadow to a deeper one on hover and focus-within. The existing border change to Text is kept.
- Used transform instead of margin or top, so the card moves without shifting the layout around it. No width or height is animated.
- focus-within is the keyboard match for hover, because the cards themselves can't take focus. It fires when a link inside a card, like "View Calendar", is focused.
- Added --shadow-rest and --shadow-lift tokens. Transparent black is a shade rather than a 6th palette colour, and it works in both themes.
- The transition is on the base .card rule and names transform, box-shadow and border-color only.

### Hover and focus audit
Checked every :hover rule in style.css for a matching keyboard state.

| Element | :hover | Keyboard match | Transition |
|---|---|---|---|
| Plain links | Yes | a:focus-visible | color, text-decoration-thickness |
| Nav links | Yes | &:focus-visible | background-color, color |
| Buttons | Yes | button:focus-visible | background-color |
| Cards | Yes | .card:focus-within (cards can't take focus) | transform, box-shadow, border-color |
| Skip link | No hover (hidden until focused) | .skip-link:focus-visible | transform, text-decoration-thickness |

- Every hover already had a focus match. The one gap was the skip link: it snapped into view by changing top. It now slides down with transform: translate(0, -100%) to translate(0, 0), which shows where it came from. -100% always matches the link's height, unlike the old fixed -100px.
- Keyboard-only test: navigated Home and Calendar using only Tab, Shift+Tab and Enter, with no mouse. Every link, nav link and button showed the same change as its hover, the Upcoming Tasks card lifted when "View Calendar" was focused, and the skip link slid in on the first Tab.

### Reduced-motion testing
- The blunt guard stops every transition, but the card would still jump 4px on hover. Added a rule inside the guard that sets transform: none on .card:hover and .card:focus-within, so no movement is left. The border and shadow still show the state.
- **Reduce motion ON** (macOS System Settings > Accessibility > Display): cards change border and shadow instantly with no lift, nav links and buttons change colour with no fade, and the skip link appears instantly.
- **Reduce motion OFF:** the card lift, colour fades and skip link slide all came back.

### Cutting-back pass
Checked every transition against the brief: does it show a state change, a response to input, or where something went?

| Transition | Communicates |
|---|---|
| Plain links: colour and underline | Response to hover and focus |
| Nav links: background and colour | Response to hover and focus |
| Buttons: background | Response to hover and focus |
| Cards: lift, shadow and border | Response to hover and focus |
| Skip link: slide down | Where it came from |

- No keyframe animations, nothing animates on page load, and nothing moves unless the visitor causes it, so nothing needed to be removed.
- Judgment call: three dashboard cards (November 2026, To Do List, Quick Actions) don't contain links yet, so their lift could suggest they're clickable. Kept it because my Week 5 wireframe puts interactive content in every card: month arrows on the calendar, checkboxes and View all links on the lists, and buttons in Quick Actions. Once those are built, focus-within will lift each card for keyboard users too.

### Syntax check
- VS Code Problems panel: 0 errors, 0 warnings.
- W3C CSS Validator: all Week 13 motion CSS passes. The only errors flagged are container-type, container-name and @container from the Week 7 container query. These are valid CSS supported in all current browsers, but the validator doesn't recognise container queries yet.

## MTM1511 Week 13: Advanced HTML Patterns

### Embed
- Added a "Content Tips" section to content.html with a YouTube tutorial on building a monthly content calendar and generating content ideas, because the Content page is where users plan the videos they make for clients.
- The iframe has a title that describes the video, the same job alt text does for an image, so screen reader users know what the embed is before entering it.
- loading="lazy" because the video sits at the bottom of the page, so it doesn't slow the first load.
- Wrapped the iframe in div.video-wrapper. The iframe's width and height are fixed pixels and don't keep a ratio on their own, so the wrapper is what will hold 16:9 in CSS.
- Copied only the src from YouTube's embed code and left out frameborder, which is obsolete and fails the W3C Validator.
- Tested in Live Server: the video plays and the player can be reached with Tab.

### Sandbox
- Added sandbox to the iframe so the YouTube embed only gets the permissions it needs, instead of running with every default permission.
- allow-scripts: the YouTube player needs JavaScript to run.
- allow-same-origin: lets the player use its own cookies and storage. The video won't play without it.
- allow-presentation: keeps the fullscreen button working.
- Left out allow-popups, allow-forms and the other tokens because the video doesn't need them. Clicking "Watch on YouTube" inside the player does nothing, which shows popups are blocked.
- Tested in Live Server: the video plays, fullscreen works, and "Watch on YouTube" is blocked.

### Head audit
Checked every page's <head> against the course checklist: charset, viewport, title, description, canonical, favicon, stylesheet.

| Page | Before | Fixed |
|---|---|---|
| index.html | Complete | - |
| calendar.html | Complete | - |
| income.html | Complete | - |
| content.html | No description or canonical, generic title | Added both, title now "Content Planner \| Daylance" |
| messages.html | No description or canonical, generic title | Added both, title now "Client Messages Inbox \| Daylance" |
| result.html | No description or canonical, generic title | Added both, title now "Submission Received \| Daylance" |

- All six pages already had charset and viewport.
- Titles now follow "Specific Page Title | Site Name", matching the pages that were already complete, so the page topic shows first in browser tabs and search results.
- Descriptions summarize what each page does for a freelancer, written as a search-result summary rather than a keyword list.
- Canonical links point at each page's GitHub Pages address.

### FAQ
- Added a Frequently Asked Questions section to content.html with 4 questions built with <details> and <summary>, the browser's own disclosure widget, so no JavaScript is needed.
- Questions come from what my site map says the Content Planning page does: content ideas, uploads, multiple clients and scheduling into the main calendar.
- <summary> is the first child of every <details>, so the question stays visible when closed.
- "What is the Content page for?" uses open so the most basic question is answered on page load.
- "Will scheduled posts show up on my calendar?" is nested inside "Can I schedule posts from this page?" because it's a natural follow-up, and it only appears once the parent is open.
- Didn't use the name attribute (exclusive accordion) because it isn't widely supported yet.
- Tested with no scripting: the open panel starts expanded, every question opens and closes by click and by Enter/Space from the keyboard, and the nested question only shows inside its open parent.

### Responsive embed
- Gave .video-wrapper aspect-ratio: 16 / 9 and set the iframe to fill it with width and height 100%, overriding its fixed 560x315 so it no longer overflows on phones.
- border: 0 replaces the obsolete frameborder attribute.
- Tested in DevTools device toolbar at 375px, 768px and 1280px: the video holds 16:9 at every width with no horizontal scroll.

### Final validation
Validated every page with the W3C Markup Validator after all Week 13 changes.

| Page | Errors |
|---|---|
| index.html | 0 |
| calendar.html | 0 |
| messages.html | 0 |
| income.html | 0 |
| content.html | 0 |
| result.html | 0 |

- content.html shows one validator warning (not an error) for using allow-scripts with allow-same-origin. Kept both because the YouTube player won't play without them, and since the embed comes from YouTube's origin, not mine, it can't remove its own sandbox.
- Clicked through the live site as a visitor: every page's title shows in the browser tab, the video plays with the sandbox on, and every FAQ entry opens and closes with mouse and keyboard.

## Final Project: Pre-submission Checklist

### Images

| Image | Before | After | Shown at |
|---|---|---|---|
| og-calendar-image | 911 KB PNG | 59 KB JPEG | Share previews only (1200x630) |
| profile-avatar | 2 KB (64x64) | 2 KB 1x + 2 KB 2x (128x128) | 64px |
| folder-icon | 4 KB PNG (96x85) | No change | 3.75rem (60px) |

Total image weight went from about 917 KB to 67 KB.

- **Open Graph image:** it was 911 KB, more than the rest of the site put together. Converted it to JPEG at actual size, so it stays 1200x630 to match og:image:width and og:image:height. It's now 59 KB, about 94% smaller, with no visible difference. Used JPEG rather than WebP because not every site reads WebP in share previews. Renaming it from .png to .jpeg meant updating the og:image tag and the SEO comment on calendar.html. I searched the project for the old name afterwards and found 0 results. The Facebook Sharing Debugger shows the new image after Scrape Again.
- **Avatar (srcset):** the avatar was 64x64 and shows at 64px, so it looked soft on my Mac and iPhone, which use 2 screen pixels per CSS pixel. I added a 128x128 copy made from the original Pixabay file, not upscaled from the small one, and used srcset with 1x and 2x. I used x descriptors instead of w and sizes because the avatar is always 64px wide. w and sizes are for images that change width with the layout. Kept width and height so the space is reserved while it loads. Checked in Live Server: my retina Mac loads profile-avatar-2x.jpeg.
- **Folder icon:** left as is. At 4 KB, a second copy wouldn't save anything noticeable, and 96px is already close to 2x its 60px display size.
- **No loading="lazy" on images:** both images sit near the top of their pages, and lazy loading something already on screen only delays it. The YouTube iframe is lazy because it's at the bottom of the Content page.

#### Alt text decisions
- **Avatar:** alt="Your profile picture" tells the user what the image is for (their own photo spot), not what it looks like (a grey silhouette).
- **Folder icon:** alt="" because "No content uploaded yet" right below it already says everything. Reading out "folder" would just repeat it.
- **Lucide app icons:** inline SVGs with aria-hidden="true", because each heading already names the app.

### File renames and link updates
- **results.html to result.html (Oct 27):** both forms already used action="result.html", so the file name didn't match and every form submit would have hit a 404. Renamed the file to match the forms instead of changing two form actions, because "result" also matches the singular names used everywhere else in the site.
- **og-calendar-image.png to og-calendar-image.jpeg (Dec 19):** changing the format changed the name. Updated the og:image tag and the SEO comment on calendar.html, then searched the whole project for "og-calendar-image.png" and got 0 results.
- Every href, src and srcset on all 6 pages was re-checked after both renames, and each one points to a file that exists, with matching case.

### Reachability (click-through, Dec 19)
Started on the live Home page and clicked through to every page as a visitor.

| Page | Path from Home | Clicks |
|---|---|---|
| index.html | Home page | 0 |
| calendar.html | Nav: Calendar | 1 |
| messages.html | Nav: Messages | 1 |
| income.html | Nav: Income | 1 |
| content.html | Nav: Content | 1 |
| result.html | Nav: Calendar, then the "submission confirmation page" link under the form | 2 |

- The nav is identical on all 6 pages, so every main page is 1 click from anywhere, not just from Home.
- result.html isn't in the nav on purpose, because it's a confirmation page, not a destination. It's linked under the Calendar form so it isn't an orphan, since submitting the form on GitHub Pages gives a 405.
- Quick Actions on Home also link straight to the Calendar and Messages forms (#add-event and #send-message).

### Captions
- The original embed (Modern Millie) only had auto-generated English captions, which don't meet the "real captions" requirement, so I swapped it for "How to Create Monthly Content Calendar & Generate Content Ideas as a Social Media Manager" by Shara Obligar, which has creator-written English captions.
- Confirmed under Settings > Subtitles/CC that it lists "English (United States)", not only "English (auto-generated)".
- Added ?cc_load_policy=1 to the embed src so captions show by default.
- Tested in Live Server: captions appear as soon as the video starts, and the video still plays with the sandbox on.

### FAQ styling
- Added class="faq" to the FAQ section as the styling hook instead of its ID.
- Each <details> is a tile using the same tokens as the message and post tiles (Page background, Muted border, tile radius, md spacing), so it reads as part of the same system with no new values.
- <summary> has md padding top and bottom, making each question row about 57px tall, above the 44px touch target from the Week 10 module.
- Questions change from Text to Brand on hover and focus (4.80:1 light, 10.54:1 dark). The transition names only color and uses the motion tokens, so the reduced-motion guard covers it.
- Added summary:focus-visible to the site-wide focus rule, so FAQ questions get the same 3px Text outline as every other control.
- Tested: keyboard-only (Tab, Enter, Space), light and dark mode, and 375px width with no horizontal scroll.

### ID hooks to classes
- The stylesheet was styling 12 IDs. Replaced every one with a class, so no IDs are used as styling hooks. The id attributes stay in the HTML but nothing in the CSS targets them.
- Merged the four page intro IDs into one .page-intro class and the two form section IDs into .form-section, so a new page gets the intro styling just by adding the class, without editing the stylesheet.
- Split the shared tile style (.tile-list, used on Messages and Content) from the grid layout only the Content page uses (.post-grid).
- Other swaps: #welcome to .welcome, #messages to .card-messages (matching the existing .card-highlight naming), #empty-state to .empty-state, #results to .confirmation.
- Searched style.css for # afterwards: only hex colour values remain.
- Fixed a missing comma in the focus rule that turned summary:focus-visible into a descendant selector, which had removed the focus outline from textareas and FAQ questions. Tested both with Tab afterwards.
- Clicked through every page in Live Server: the site looks identical to before.

### Header and footer contrast (peer feedback)
- Peer review said the main navigation needed more contrast to stand out and that the header and footer should be more separated from the main content. Agreed, since the nav is the anchor of every page.
- First tried a rounded Card-coloured band inside the wrapper, but it didn't reach the edges of the screen and the Card colour was too heavy next to the dashboard cards, so it competed with the content instead of framing it.
- Final version: full-width bands in a new --colour-band token, mixed from 20% Card into Page with color-mix(). It's derived from existing tokens, so the palette stays at 5 colours, and it updates in dark mode automatically. A Muted border separates each band from the page.
- Made .wrapper full width and moved the 75rem limit into a shared padding-inline rule on the header, main and footer: max(var(--space-md), calc((100% - 75rem) / 2)). The bands run edge to edge while the content still lines up at 75rem, with at least md padding on small screens.
- Band works out to #EFE9E6 light and #282321 dark. Text on Band passes at 13.38:1 light and 13.72:1 dark. Brand text on Band would only be 4.28:1 in light mode (fails 4.5:1), so footer text and links use Text and stay underlined. The current-page pill stands out from the Band at 4.28:1 (passes 3:1 for UI).
- Tested in light and dark mode, at 375px with no horizontal scroll, and with keyboard focus on every nav and footer link.

### Lighter Card colour
- Dark text on the original Card (#A68E84) passed AA at 5.23:1 but was hard to read on the new dashboard content, so I lightened Card to #C4B3AC. Text on Card is now 7.96:1 (AAA), which improves every dashboard card and the Income table header at once.
- Muted and Brand text still fail on the lighter Card (3.48:1 and 2.55:1), so the rule that they never go on Card stays. The Muted edge on the Quick Actions buttons now passes 3:1 against Card (3.48:1).
- The header and footer Band is mixed from Card, so it lightened automatically to #EFE9E6 and Text on it rose to 13.38:1.
- Dark mode Card is unchanged at 9.25:1.

### Dashboard content (from my sketch and peer feedback)
The dashboard cards only had headings, so I filled each one with the content from my site map sketch:
- **Quick Actions:** four shortcut links (New Event, Log a Payment, Send Message, Plan Content). Links, not buttons, because each goes to another page. New Event and Send Message jump straight to the forms using #add-event and #send-message. Laid out with repeat(auto-fit, minmax(8rem, 1fr)) so the grid responds without a media query, and flex with height: 100% keeps every button the same height.
- **To Do List:** real checkboxes, each with a matching <label for>, so clicking the text ticks the box too. Ticked tasks are crossed out, so colour is never the only signal. accent-color uses Text because Brand fails on Card.
- **Upcoming Tasks:** the same three events as the "Your Week" table on the Calendar page, shown as calendar-style date badges (Page tiles) with the name and time beside them. Dates use <time datetime>.
- **October 2026 mini calendar:** a <table> with scope="col" weekday headings, labelled by the card heading with aria-labelledby. Starts on Monday like my sketch. Task days (28-30) have a Text circle, hidden ", task" text for screen readers, and a note under the table. The site-wide table styles are overridden only inside .mini-calendar.
- **Recent Messages:** turned into a connected-apps inbox. Each app has an icon, the client name, and an unread count pill. This answers the peer feedback about read vs unread messages, using text instead of a coloured dot. All text on the Brand card is Page (4.80:1 light, 10.54:1 dark), including the View all messages link in every state.
- **Layout:** the desktop grid now fills row by row with Recent Messages pinned to the right column (grid-column: 3; grid-row: 1 / span 2), so similar-height cards share a row and the Tab order matches the visual order. I moved the HTML rather than using CSS order for the same reason.
- This resolves the Week 13 judgment call: every dashboard card now has real content, and the Quick Actions, To Do List, Upcoming Tasks and Recent Messages cards all contain focusable links or checkboxes, so their focus-within lift is earned.
- Replaced the app letters in the Recent Messages squares with line icons from Lucide, so each app is recognisable at a glance. They draw in currentColor, so they follow dark mode, and stay aria-hidden because each heading already names the app.

### Calendar and Messages pages (peer feedback)
- **Calendar:** peer review said the Your Week table should stand out more. Moved it above the Add an Event form and wrapped both in a new .split layout: stacked on phones (table first), two equal columns from 880px. On desktop the table is position: sticky, so it stays in view while scrolling the long form.
- **Messages:** peer review suggested a read vs unread indicator. Unread messages now have a "New" badge in their heading: Page text on Brand (4.80:1 light, 10.54:1 dark), the same pairing as the current nav link. It's a word, not a coloured dot, so colour is never the only signal, and screen readers hear it as part of the heading.
- Message and post tiles now use the Band tint (the header and footer colour) plus the resting card shadow, so they stand out from the Page background. Text on Band 13.38:1, Muted on Band 5.85:1 in light mode.
- Deliberately left: a jump link to the table on the Calendar page, because moving the table to the top solved the same problem without adding another link.

### Final testing pass (Dec 11, 2026)
- **W3C Nu validator (v26.12.9):** all 6 pages 0 errors after removing 2 stray closing tags left on calendar.html from moving the table. content.html keeps the documented sandbox warning. style.css: only the 3 container query lines the validator doesn't support yet; color-mix() passes.
- **axe-core accessibility scan:** 0 violations on all 6 pages in both light and dark mode (WCAG 2.2 AA plus best practices), including colour contrast.
- **Keyboard:** skip link is the first Tab stop on every page, focus order matches the visual order (including the reordered dashboard and Calendar layouts), and every control shows the 3px Text outline. Date and time fields Tab through their month, day and year parts, which is the browser's built-in behaviour.
- **Reduced motion:** with reduce on, transitions drop to near zero and cards don't lift on hover.
- **Responsive:** checked every width from 300 to 1400px in 10px steps. Found and fixed 2 overflows: the Income table at 320px (halved cell side padding below 600px) and the Recent Messages unread pills from 600-879px (gave the wide card a 2-column grid in the container query). Now no horizontal scroll at any width.
- **Touch targets:** everything under 24px is either an inline link in a sentence (exempt) or a checkbox or radio with a clickable label.
- **200% zoom:** checked all 6 pages in Chrome at 200%. Nothing clipped or overlapped and there was no horizontal scroll; the dashboard cards and the Calendar table and form stack into one column.
- **Real phone (iPhone 13, Safari, live GitHub Pages site):** every page reachable in one tap from the nav, no horizontal scroll, text readable without zooming, Quick Actions, checkboxes and FAQ questions easy to tap, and the video plays with captions on.

#### Re-check after final changes (Dec 19, 2026)
- **W3C Nu validator (v26.12.17):** all 6 pages 0 errors after the image and nav changes. content.html keeps the documented sandbox warning. style.css: only the 3 container query lines.
- **Keyboard:** full pass on all 6 pages with the mouse put away. Skip link first, focus visible on every stop, order matches the screen.
- **Facebook Sharing Debugger:** after Scrape Again, the Calendar preview card shows the new JPEG, title and description. Only warning is fb:app_id.

## MTM1544 Final Reflection

### 1. What my peer raised
My peer liked that the colour palette was both fun and professional, and that the teal helped identify the current page. They also pointed out the consistent alignment and spacing throughout the website and appreciated having a short description under each page title. However, they felt that the navigation needed more contrast and that the header and footer needed more separation from the main content. They also suggested making the weekly calendar table stand out more, possibly with a jump link, and adding a way to distinguish between read and unread messages.

### 2. What I changed because of it
I initially tried using a rounded, Card-coloured background for the header and footer, but I found it looked too heavy and competed with the dashboard cards. Instead, I created a lighter, full-width Band tint using color-mix() and added a dividing line while keeping the content within 75rem. On the Calendar page, I moved the weekly table above the form and created a side-by-side layout at 880px, where the table stays visible while scrolling through the form. I also added a “New” badge to unread messages so that colour was not the only indicator, which matters for colourblind users and screen readers, who wouldn't get anything from a coloured dot alone. I also redesigned the dashboard's Recent Messages section to show unread message counts from connected apps. Lastly, I added the Band tint and a subtle shadow to message and post tiles to help separate them from the background.

### 3. What I deliberately didn't change, and why
I decided not to add a jump link to the Calendar page because moving the table above the form solved the same issue without adding an unnecessary step for the user. I also wanted to maintain my existing five-colour palette, so I created the Band tint from existing colours rather than introducing a new one for the navigation. I left the income summary tiles as a potential future improvement because I wanted to prioritize testing and fixing existing issues. I did not revisit the font weights and border radii from my Week 12 audit because they were outside the focus of this assignment. I also kept the dates in October to maintain consistency between the fictional data on the Home and Calendar pages and within my structured data.

### 4. Other design decisions I can defend
Although my original Card colour passed AA accessibility standards with a contrast ratio of 5.23:1, I found it harder to read once I started adding more content, so I lightened it to achieve a ratio of 7.96:1 (AAA). This taught me that passing the minimum isn't the same as being comfortable to read. I also filled in the remaining dashboard cards from my original sketch, including Quick Actions, To Do, Upcoming Tasks and the mini calendar, to make the dashboard feel more complete. I rearranged the HTML rather than using the CSS order property so that the keyboard tab order would match the visual layout. Throughout these changes, I avoided introducing new colours or font sizes and continued to reuse my existing design tokens to maintain consistency. I also replaced 12 ID styling selectors with classes and combined four page introduction IDs into one .page-intro class, making it easier to add new pages without writing additional CSS.

### 5. What testing caught
I tested my website at different screen widths between 300px and 1400px and caught two overflow issues that I had previously missed. The Income table overflowed at 320px, and the Recent Messages pills overflowed between 600px and 879px, which I fixed by halving the table's side padding below 600px and giving the wide messages card a two-column grid. The HTML validator also caught a few extra closing tags that were left behind when I rearranged the Calendar page. I tested the website on my iPhone 13 as well, rather than relying solely on the browser's responsive preview. This process showed me the importance of testing at smaller and in-between screen sizes, not just the standard mobile and desktop breakpoints.

## MTM1511 Final Reflection

### 1. What changed in the structure since the midterm
At the midterm, the site had six pages, two forms and a table, but the heading structure was inconsistent. "Daylance" was the h1 on every page, so the page topic was never the main heading. I fixed this in two passes. Home, Calendar and Income were fixed first, and Messages, Content and Result in Week 12, when my audit showed the first fix only reached half the site. Every page now has one h1 that names the page, and the site name is a paragraph. The SEO weeks gave every page a unique title and description, and added a canonical link, Open Graph tags and Event structured data to the Calendar page. I also found that result.html was an orphan, only reachable by submitting a form, which fails on GitHub Pages, so I linked it under the Calendar form. In Week 12 I deleted an unused PDF with a non-descriptive name, removed committed .DS_Store files, and fixed a favicon 404 in the Console. Week 13 added a titled, sandboxed and responsive YouTube embed, which I later swapped for one with creator-written captions, and an FAQ built with details and summary. For the final, I filled the dashboard with real structure instead of empty cards: labelled checkboxes, a mini calendar table with scope headings, and messages marked up as articles under an h3. I also compressed the Open Graph image from 911 KB to 59 KB and added a 2x avatar with srcset.

### 2. Structural peer review
My peer review focused mostly on visual design and didn't raise any problems with headings, landmarks, alt text, links or keyboard access. So for each suggestion I looked at the structural side of the change, and I re-ran the structural checks myself afterwards (validator, keyboard pass and link check, Dec 19).

| What was raised | What I changed | What I deliberately left, and why |
|---|---|---|
| The main navigation needs more contrast, since it's the anchor of the site | Added full-width header and footer bands in CSS only. The nav markup stayed identical on all 6 pages: a `<nav aria-label="Main">` inside `<header>`, with `aria-current="page"` marking where you are | Didn't restructure the nav (for example into a sidebar) or add a new colour. The landmarks were already correct, so the fix only needed to be visual |
| The Your Week table on Calendar should stand out more, maybe with a jump button | Moved the table's section above the form in the HTML, not with CSS `order`. Source order, visual order, tab order and screen reader order now all match, and the table comes first on phones | No jump link. With the table at the top it would point to something already on screen, and it would add an extra Tab stop before the main content for no benefit |
| Add a read vs. unread indicator on Messages | Added a "New" badge as real text inside each unread message's `<h3>`, so screen reader users hear it when moving through headings. The dashboard shows unread counts as text too ("2 new") | No coloured dot, because colour alone fails for colourblind users and says nothing to a screen reader. I also didn't label read messages "Read", since the missing "New" already says it and repeating a label on every tile is noise |
| Liked that every page title has a description underneath | Nothing needed changing | Kept it on every page and merged the four separate intro IDs into one `.page-intro` class, so any new page gets the same title and description pattern without new CSS |

### 3. A structural decision I'd defend
The brief suggests Home, About, Projects and Contact pages, but I built Daylance around my Week 5 site map instead: Home, Calendar, Messages, Income and Content. Daylance is a tool, not a portfolio, so the pages follow the jobs a freelancer comes to do, not the usual pages of a business website. That's also why the contact form lives on Messages as "Send a Message", because that's where a freelancer goes to reach a client, and why result.html stays out of the nav, since it's a confirmation, not a destination. If I were asked about this in a portfolio review, I'd say the information architecture should match the user's tasks, and every nav label here is a task a freelancer does each week.