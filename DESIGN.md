# bypaurakh.com design

Version 1.0, 30 Dec 2026. Design pass only. Nothing in this file has been built or rendered yet.

**Visual thesis:** a maker's bench with four objects on it. The page is quiet and pale, each app sits on a flat slab of its own
material, and one marigold full stop ends every price.

**Content plan**
- Hero: who makes these, and the whole deal in one sentence.
- Support: one honest note that nothing is on the App Store yet.
- Detail: four app cards. Each answers, in order: can I get it, what is it, what does it do, what does it cost.
- Close: who made it, and Privacy. There is no call to action, because there is nothing to download yet.

**Interaction thesis:** the hero's full stop lands once, on load. On a wide screen the hero stays put while the cards scroll past.
Links answer a press at once. Nothing else moves.

---

## Direction lock

| Dimension | Decision |
|---|---|
| 1. Who and where | Someone on an iPhone who followed a link from a post, a video or a friend. They are tired of subscriptions and expect a catch. They will give this about ten seconds. |
| 2. Aesthetic direction | **Material slabs.** Flat colour, large plain type, no shadows. Each card is made of the app it describes: camera black, warm paper, green blotter. |
| 3. Design signature | **The full stop.** `$4.99 once.` ends in a marigold stop. A subscription is a sentence that never ends. This one does. |
| 4. Hard constraints | Static HTML and one CSS file. No framework, no JavaScript, no webfont, no external request. Text contrast at least 4.5:1. Works at 320 px and at 200% zoom. Light and dark follow the system. |
| 5. Signature micro-interaction | **The stop lands.** The full stop after "yours forever" drops 0.5em into place, once, 360 ms. Details in section 4. |

### The visitor's ten seconds, and what the design does about it

| They think | The design answers |
|---|---|
| "What is this?" | "Apps by Paurakh" is the largest thing on the page. |
| "What's the catch?" | The deal is the next sentence. The free amount and the full price are on every card, not behind a tap. |
| "Which one is for me?" | Each card names the job in plain words (Invoice maker) before it explains anything. |
| "Can I get it?" | Status sits at the top right of the card, where iPhone users already look for the Get button. |
| "Where is the button?" | The note above the cards says why there isn't one. Nothing on a card looks tappable. |

### Taken from the sibling apps

Truepaper, Billmark and Bothcut already share a house style: San Francisco, ink on a tinted neutral, flat surfaces, sentence case,
short copy, no gradients, glass or shadows. The hub keeps all of it. Card colours below are the apps' own tokens. StrideStory has
no design file or icon in the workspace, so it gets a neutral slab until it has colours of its own.

---

## 1. Visual theme and atmosphere

Calm, exact and a little dry. The page does very little so the four slabs can be different from each other. Space is generous around
the hero and tight inside a card. Colour always belongs to something: a slab belongs to its app, and marigold belongs to the full stop.

No app here has public screenshots yet, so the real app icons carry the imagery. Do not draw substitutes.

---

## 2. Colour palette and roles

### Page

| Token | Role | Light | Dark |
|---|---|---|---|
| `--ground` | Page background, `theme-color` | `#F1F2F0` | `#0D0E0F` |
| `--ink` | Primary text, links, focus ring | `#17191A` | `#F0F2F1` |
| `--soft` | Secondary text | `#545A5C` | `#A7ADAE` |
| `--rule` | Footer hairline, decorative only | `#D3D7D4` | `#2A2D2F` |
| `--stop` | The full stop, and nothing else | `#BF4F00` | `#FF9838` |

### Slabs

Each card sets `--card`, `--ink`, `--soft`, `--tag` and `--stop` for itself. Components read only those names.

| Card | Token | Light | Dark | Source |
|---|---|---|---|---|
| Bothcut | `--card` | `#000000` | `#1C1E21` | `body`, `raised` |
| | `--ink` | `#F4F5F2` | `#F4F5F2` | `chalk` |
| | `--soft` | `#B4B8BC` | `#B4B8BC` | `chalkSoft` |
| | `--tag` | `#1C1E21` | `#2C2F33` | `raised`, one step up |
| | `--stop` | `#FF9838` | `#FF9838` | Bright value in both, because the slab is always dark |
| Truepaper | `--card` | `#E8E2D4` | `#2B2824` | `well` |
| | `--ink` | `#1C1A16` | `#F1ECE1` | `ink` |
| | `--soft` | `#5C564A` | `#B8B1A2` | `inkSoft`, dark value lifted |
| | `--tag` | `#FDFBF6` | `#3A362F` | `leaf`, `rule` |
| | `--stop` | `#BF4F00` | `#FF9838` | Page |
| Billmark | `--card` | `#C6D2C8` | `#26322C` | `desk`, `well` |
| | `--ink` | `#16211C` | `#EAF0EB` | `ink` |
| | `--soft` | `#43514A` | `#A9B7AE` | `inkSoft`, adjusted for contrast |
| | `--tag` | `#FCFDFB` | `#38463F` | `slip`, `rule` |
| | `--stop` | `#BF4F00` | `#FF9838` | Page |
| StrideStory | `--card` | `#FCFDFC` | `#212426` | Neutral, provisional |
| | `--ink` | `#17191A` | `#F0F2F1` | Page |
| | `--soft` | `#545A5C` | `#A7ADAE` | Page |
| | `--tag` | `#E9EBE9` | `#313538` | Neutral, provisional |
| | `--stop` | `#BF4F00` | `#FF9838` | Page |

### Calculated contrast

| Surface | `ink` on card, light / dark | `soft` on card | `ink` on tag | `soft` on tag | `stop` on card |
|---|---|---|---|---|---|
| Page | 15.7 / 17.2 | 6.3 / 8.5 | n/a | n/a | 4.3 / 9.0 |
| Bothcut | 19.2 / 15.3 | 10.5 / 8.4 | 15.3 / 12.3 | 8.4 / 6.7 | 9.8 / 7.8 |
| Truepaper | 13.5 / 12.5 | 5.6 / 6.9 | 16.8 / 10.2 | 7.0 / 5.6 | 3.8 / 6.9 |
| Billmark | 10.6 / 11.5 | 5.4 / 6.4 | 16.2 / 8.6 | 8.2 / 4.8 | 3.1 / 6.2 |
| StrideStory | 17.3 / 13.9 | 6.9 / 6.9 | 14.7 / 11.0 | 5.9 / 5.4 | 4.8 / 7.3 |

`--stop` passes 3:1 for large text only. It may never colour a word, a link or anything below 24 px.

**Why marigold:** Bothcut owns red, yellow and blue, Billmark owns green and violet, Truepaper owns marker yellow and blue-black.
Marigold is free, and it stays legible on all four slabs.

---

## 3. Typography

System fonts only:

```css
font-family: system-ui, -apple-system, "Segoe UI Variable Display", "Segoe UI", Roboto, "Helvetica Neue", sans-serif;
```

On an iPhone this is San Francisco, the face the apps themselves use. A webfont would cost a request and make the site look less
like the products. The character comes from scale and the full stop, not from an unusual typeface.

| Role | Size / line | Weight | Tracking | Used for |
|---|---|---|---|---|
| `display` | `clamp(3.5rem, 2.75rem + 3vw, 5rem)` / 1.0 | 700 | -0.03em | Hero name |
| `lead` | 1.5rem / 1.3 | 600 | -0.015em | The deal |
| `price` | 2.5rem / 1.1 | 700 | -0.025em | `$4.99 once.` |
| `name` | 1.75rem / 1.2 | 700 | -0.02em | App name, Privacy headings |
| `body` | 1.0625rem / 1.5 | 400 | 0 | Descriptions, note, footer |
| `tag` | 0.875rem / 1.3 | 600, second line 400 | 0 | Status |

- Prices use `font-variant-numeric: tabular-nums`.
- Sizes are in `rem` so the visitor's text setting is respected. No fixed height surrounds text.
- Sentence case everywhere. App names keep their own capitals.
- Body text is at most 60ch wide. Let text wrap naturally, with no manual breaks.
- Set `-webkit-text-size-adjust: 100%` and antialiased smoothing once, on the root.

---

## 4. Components

### Hero

`h1` in `display`, then the deal in `lead`, then "No subscriptions, no ads." in `body` and `--soft`. Left aligned. No top bar, no logo,
no button. On a phone the name breaks naturally into "Apps by" and "Paurakh". That is intended.

### The full stop

A real text character in a span, so it is read, copied and printed as normal punctuation:

```html
yours <span class="keep">forever<span class="stop">.</span></span>
```

- `.keep` is `white-space: nowrap`. Without it, an animated inline-block stop can wrap onto a line by itself.
- `.stop` is `color: var(--stop)`. Only the hero's stop is also `display: inline-block`.
- It appears in five places: the hero, and the four prices. Ordinary sentences end in ordinary ink.

**The landing (signature micro-interaction)**

| Property | Value |
|---|---|
| Trigger | Page load, hero only, once. The four prices never animate. |
| From | `opacity: 0; transform: translateY(-0.5em)` |
| To | `opacity: 1; transform: none` |
| Timing | 360 ms, `cubic-bezier(0.16, 1, 0.3, 1)`, delay 240 ms, fill mode `backwards` |
| Reduced motion | No animation. The stop is simply there. |

It runs longer than the usual 100 to 250 ms because it is not feedback and nobody is waiting on it. The words are readable from the first
frame. The resting state is the visible one, so if the animation never runs, nothing is missing. No bounce.

### App card

```
┌──────────────────────────────────────┐
│ ┌──────┐            ◐ In TestFlight  │   icon 72, tag top right
│ │ icon │              Coming soon    │
│ └──────┘                             │
│                                      │   20
│ Truepaper                            │   name
│ Document scanner                     │   body, soft
│                                      │   12
│ Scan paper to clean PDFs on          │   body, ink
│ your iPhone.                         │
│                                      │   28
│ 3 free scans, then                   │   body, soft
│ $4.99 once.                          │   price, marigold stop
└──────────────────────────────────────┘
```

- An `article` in `--card`, radius 28, padding 24 (32 from 960 px). No border and no shadow.
- In the source, the `h2` name comes first, then kind, description, price, status. The icon and tag are placed above with CSS grid, so
  a screen reader hears the name first.
- **One state only.** Cards are not links. No hover lift, pointer cursor, chevron, "Learn more" or focus stop.
- Keep the four cards the same size in structure. The slab colour and icon make them different, not special layouts.
- When an app launches, its card gains one real link. Design that then, not now.

### App icon

72 x 72, radius 16, with `outline: 1px solid` inset by 1 px: `rgb(0 0 0 / 0.12)` on light slabs, `rgb(255 255 255 / 0.16)` on dark slabs
and on Bothcut always. The outline is required: Billmark's icon background is the same green as its slab, and Bothcut's is the same black.
`alt=""`, because the name is right beside it. Set `width` and `height` so nothing shifts.

| App | Source, exported to 216 x 216 PNG |
|---|---|
| Bothcut | `bothcut/Bothcut/Assets.xcassets/AppIcon.appiconset/Icon-1024.png` |
| Truepaper | `truepaper/ios/Runner/Assets.xcassets/AppIcon.appiconset/Icon-1024.png` |
| Billmark | `billmark/ios/Runner/Assets.xcassets/AppIcon.appiconset/Icon-1024.png` |
| StrideStory | None found. Until Paurakh supplies it: a 72 tile in `--tag` with a plain "S", 2rem, weight 700, `--soft`, `aria-hidden`. |

### Status badge

A quiet tag that states a fact. It must not look like a button.

- `--tag` fill, radius 10, padding 6 by 10, no outline. Text is `tag`.
- Line one, weight 600, `--ink`: the state. Line two, weight 400, `--soft`: only when there is more to say.
- A 9 px ring in `--ink` sits before line one, centred on that line. It is the full stop, not yet landed:

| State | Ring | Words | Use now |
|---|---|---|---|
| Coming soon | Empty, 1.5 px stroke | "Coming soon" | Billmark, StrideStory |
| In testing | Left half filled | "In TestFlight", then "Coming soon" | Bothcut, Truepaper |
| Released | Solid `--stop` disc | "On the App Store" | None. Do not build it yet. |

- The ring is decorative and drawn in CSS. The words carry the meaning.
- The two lines stack at every width, so the tag fits at 320 px and never truncates. Add a visually hidden comma between them, so it
  is read as "In TestFlight, Coming soon".
- No green, no pulsing dot, no "Join the beta", because there is no public link to join.

### Links

Three on the hub: paurakh.com.np, Privacy, and the skip link.

| State | Treatment |
|---|---|
| Default | `--ink`, underlined, 1 px thick, offset 0.2em |
| Hover, only under `@media (hover: hover)` | Underline 2 px, instant |
| Pressed | Opacity 0.6, 100 ms on `opacity` only |
| Focus visible | 2 px `--ink` outline, offset 4, radius 4 |

Each target is at least 44 px high through padding.

### Footer

A `--rule` hairline, then "Made by Paurakh Sharma Humagain", with the name linked to `https://paurakh.com.np`. Then "Privacy", linked to
`/privacy`. Then "Prices are in US dollars." in `--soft`. One left-aligned group, no columns, no icons, no copyright line.

---

## 5. Layout

| Kind | Values |
|---|---|
| Space | 4, 8, 12, 16, 20, 28, 40, 64, 96 |
| Radius | 4 focus, 10 tag, 16 icon, 28 card |
| Page gutter | 20 for text, 12 for cards on a phone. 40 for both from 960 px. |
| Card gap | 12, then 16 from 960 px |
| Maximum width | 1120 |

**Phone:** hero, note, four cards in one column, footer. Cards sit closer to the screen edge than text does, so a slab feels like an
object rather than a paragraph with a background. The top of the Bothcut card should be visible on first load at 390 x 844.

**Wide, from 960 px:** two columns, 5fr and 7fr, gap 64. The hero and note stay in the left column with `position: sticky; top: 64px`.
The cards scroll in the right column. The deal therefore stays beside every price, and there is no grid of four equal boxes.
Apply sticky only when the window is also at least 640 px high. The footer spans both columns below.

Order is fixed: Bothcut, Truepaper, Billmark, StrideStory.

### Words: hub

Use these strings exactly. Items marked + are additions to the brief, for Paurakh to approve.

| Place | Words |
|---|---|
| Title | Apps by Paurakh |
| Meta description | Well-designed apps, one payment, yours forever. No subscriptions, no ads. |
| `h1` | Apps by Paurakh |
| Lead | Well-designed apps, one payment, yours forever. |
| Under the lead | No subscriptions, no ads. |
| Note + | None of these are on the App Store yet. "In TestFlight" means an app is being tested before release. |
| Bothcut – Dual Camera Recorder | Portrait + landscape, one take / One take, portrait and landscape at once. A take you can never lose. / 5 free takes, then / $4.99 once. |
| Truepaper | Document scanner / Scan paper to clean PDFs on your iPhone. / 3 free scans, then / $4.99 once. |
| Billmark | Invoice maker / The invoice itself is the editor. Everything stays on your device. / First 3 invoices free, then / $4.99 once. |
| StrideStory | Turn your runs into Instagram stories. / Free, with a one-time unlock / $4.99 once. |
| Footer | Made by Paurakh Sharma Humagain / Privacy / Prices are in US dollars. + |

StrideStory has no kind line, because its description already is one. The free line and the price are one paragraph, so they read as a
sentence. For StrideStory add a visually hidden comma after "unlock".

Remove the note's first sentence on the day the first app is released.

### Words: /privacy

Same page background, one column, 60ch, no cards, no marigold, no motion. First line is a link back: "Apps by Paurakh", to `/`.

> # Privacy
>
> This website collects nothing about you.
>
> ## What that means
>
> There are no analytics, no cookies, no ads, no forms and no accounts. Every file on the page comes from bypaurakh.com.
>
> ## Who delivers the page
>
> The site is hosted by Cloudflare. Like any web host, it receives technical details such as your IP address in order to send you the
> page. Paurakh does not use them to identify or follow you.
>
> ## What this covers
>
> This page is about bypaurakh.com only. It does not cover the apps, or other sites linked from here.
>
> Made by Paurakh Sharma Humagain

The Cloudflare paragraph is deliberate. "Collects nothing" alone would leave out the one company that does see a request. Do not add app
privacy claims here, and do not use this page as an app's App Store privacy URL.

---

## 6. Depth and elevation

There are three levels, made only from colour steps: `--ground`, then `--card`, then `--tag`. No shadow, blur, gradient or card border.
The icon outline is the only line drawn around an object.

In light mode the StrideStory slab is only 1.1:1 against the page, and Truepaper 1.15:1. That is acceptable because the slab edge is not
needed to understand anything: every word also reads clearly on its own.

---

## 7. Do and do not

**Do**
1. Keep `--stop` for the full stop. If it is marigold, a price or a promise has just ended.
2. Say the free amount and the full price together, every time.
3. Take a new app's slab colour from that app's own tokens.
4. Leave out what is not known. A missing date is honest, a vague one is not.
5. Check every string for U+2014 before publishing. There should be none.

**Do not**
1. Add an App Store badge, download button, waitlist form, date, rating or screenshot before it is real.
2. Link to an app subdomain before it responds.
3. Make a card look or behave as if it can be tapped.
4. Compare with named competitors or show crossed-out subscription prices. The full stop already makes the point.
5. Animate cards on scroll, or make all five stops land.
6. Add Polo OBD, Wallkept or any ministry app.

---

## 8. Responsive behaviour and quality

| Width | Behaviour |
|---|---|
| 320 to 599 | One column. Text gutter 20, card gutter 12. |
| 600 to 959 | One column, at most 600 wide, centred as a block. Text stays left aligned. |
| 960 and up | Two columns with the sticky hero |

- Both `theme-color` values, one per colour scheme. `color-scheme: light dark`. No theme switch: the phone already has one.
- `viewport-fit=cover`, with `env(safe-area-inset-*)` added to the gutters for landscape phones.
- Skip link to the cards. One `h1`, four `h2`. Landmarks: `main`, `footer`.
- Under `forced-colors`, cards get a 1 px border and the stop uses the system text colour.
- Favicon: a marigold disc on a transparent square, SVG. It is the full stop.
- Budget: HTML and CSS under 15 KB together, icons under 40 KB together, zero JavaScript, zero third-party requests.

### Build notes

- Files: `index.html`, `privacy.html` (Cloudflare Pages serves it at `/privacy`), `styles.css`, `favicon.svg`, `icons/`.
- One stylesheet with custom properties. No build step, preprocessor or utility framework: two pages do not justify one.
- In Cloudflare, keep Web Analytics off, along with any feature that injects a script or sets a cookie. If one is turned on, the privacy
  page becomes untrue.
- Without a `404.html`, Cloudflare Pages shows the hub for any unknown address. That is acceptable for v1.

### Check before release

Render at 320, 375, 390, 768, 960 and 1280 wide, in light and dark, at 200% zoom and with reduced motion. Confirm that the stop never wraps
alone, the tag never collides with the icon, the sticky column is never cut off, and no request leaves the domain.

---

## 9. Prompt guide

**Quick colours, light / dark:** ground `#F1F2F0` / `#0D0E0F`, ink `#17191A` / `#F0F2F1`, soft `#545A5C` / `#A7ADAE`, stop `#BF4F00` /
`#FF9838`, Bothcut `#000000` / `#1C1E21`, Truepaper `#E8E2D4` / `#2B2824`, Billmark `#C6D2C8` / `#26322C`, StrideStory `#FCFDFC` / `#212426`.

1. "Build the hero on `#F1F2F0` (dark `#0D0E0F`): `h1` 'Apps by Paurakh' in system-ui, `clamp(3.5rem, 2.75rem + 3vw, 5rem)`, line-height
   1.0, weight 700, tracking -0.03em, `#17191A` (dark `#F0F2F1`). 16 px below, 'Well-designed apps, one payment, yours forever.' at 1.5rem/1.3,
   weight 600, tracking -0.015em, its full stop in `#BF4F00` (dark `#FF9838`). 8 px below, 'No subscriptions, no ads.' at 1.0625rem/1.5 in
   `#545A5C` (dark `#A7ADAE`). Left aligned, no buttons."
2. "Build the Truepaper card: background `#E8E2D4` (dark `#2B2824`), radius 28, padding 24, no border or shadow. Icon 72 square, radius 16, top
   left. Name 1.75rem/1.2, weight 700, tracking -0.02em, `#1C1A16` (dark `#F1ECE1`). Kind and '3 free scans, then' at 1.0625rem/1.5 in `#5C564A`
   (dark `#B8B1A2`). '$4.99 once.' at 2.5rem/1.1, weight 700, tracking -0.025em, stop in `#BF4F00` (dark `#FF9838`). Not a link, no hover."
3. "Build the In TestFlight tag on the Bothcut card: background `#1C1E21` (dark `#2C2F33`), radius 10, padding 6 by 10. 'In TestFlight' at
   0.875rem/1.3, weight 600, `#F4F5F2`, after a 9 px ring with a 1.5 px stroke and its left half filled. 'Coming soon' beneath, weight 400,
   `#B4B8BC`, aligned to the words, not the ring."
4. "Animate only the hero's full stop: inline-block inside a nowrap span, from opacity 0 and translateY(-0.5em) to rest, 360 ms,
   `cubic-bezier(0.16, 1, 0.3, 1)`, delay 240 ms, fill backwards, once. Inside `prefers-reduced-motion: no-preference` only."

---

## Open for Paurakh

1. **StrideStory icon and colours.** None were found in the workspace. The neutral slab and "S" tile are placeholders.
2. **"A take you can never lose"** is kept as briefed. It is an absolute promise, so confirm it is one you want to stand behind publicly.
3. **Two added lines:** the note under the hero, and "Prices are in US dollars."
