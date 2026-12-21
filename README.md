# Quack Derby — online duck race game

Free online duck race name picker (target keywords: "duck race game", "duck race online",
"duck race name picker", "online duck race", "rigged duck race").
Paste up to 100 names, each becomes a rubber duck racing down a river (canvas, WebAudio sounds,
commentary ticker, photo finishes, podium + confetti, full screen for projectors).

Paid secret mode: **Undercurrent** (paywall model A, subscription). Lets the person running the race
secretly choose 1st (and optionally 2nd, 3rd). Nothing changes on screen.

Static site, no build step. Planned URL: https://oferaltman11-spec.github.io/duck-race/
(all internal links are relative, so it also works at a custom domain root).

## Files
- `index.html` — the race (all CSS/JS inline; Google Fonts Bricolage Grotesque + Figtree)
- `pricing/`, `privacy/`, `terms/`, `404.html`, `robots.txt`, `sitemap.xml`
- `icon.png`, `apple-touch-icon.png`, `favicon-32.png`, `og.png` (original art, generated with Pillow)
- `_qa/` — screenshots, not deployed (in `.gitignore`)

## Config (top of the main `<script>` in index.html)
```js
const SITE = 'duck';
const API = 'https://wheel-access.riggewheel.workers.dev';
const LINKS = { intro: 'TODO_STRIPE_INTRO', sub: 'TODO_STRIPE_SUB', lifetime: 'TODO_STRIPE_LIFETIME' };
```
**LINKS is also duplicated in `pricing/index.html`** (bottom script) — update both.
While a link starts with `TODO`, clicking it shows a "Checkout opens soon" toast.
Stripe success URL for all three links: `https://oferaltman11-spec.github.io/duck-race/?session_id={CHECKOUT_SESSION_ID}`.
The Worker must map site `duck` to these three prices.

Canonical/OG/JSON-LD/sitemap base URL: search-replace `https://oferaltman11-spec.github.io/duck-race`
when a custom domain is added. (robots.txt only takes effect at a domain root.)

## Access flow
- `?session_id=cs_...` → POST `{API}/verify {session_id, site}` → stores `localStorage.duck_access = {email, checked}`.
- Unlock modal (`?unlock=1`, the "Try Undercurrent" link, or the secret gesture while locked) with email form.
- Stored email is re-verified silently once per 24h; inactive → locked again; network error → stays unlocked.
- `?mockpay=1` treats this browser as paid for testing (not persisted).

## Rig the order button + panel
- "🎯 Rig the order" sits next to Start race. Free users: opens the unlock modal. Paid: opens the
  "Set finishing order" panel (tap racers in finishing order, ↑/↓ or drag to reorder, search box;
  unplaced racers finish at random). Nothing outside the open panel shows the picks.
- The button hides during the countdown/race and in full screen. Stealth (paid): Shift+S or a ~1s
  long-press on the Quack Derby logo hides it completely; saved in localStorage `duck_stealth`.

## Undercurrent triggers (only work when unlocked)
- Phone/tablet: long-press (~0.5s) a racer chip in the list, or a duck on the river (works in full screen).
- Keyboard: with focus outside the text box, type the first letters of a name. Shift-click a chip also works.
- Picks are ordered: 1st pick wins, 2nd pick comes 2nd, 3rd comes 3rd. Long-press a picked racer again to un-pick.
  Backspace (outside the text box) clears. Picks can be made during the 3-2-1 countdown and reset after each race.
- Confirmation: the corner duck logo winks (it also winks randomly as a decoy) + a 12ms vibration on Android.
- Fair and rigged races use the exact same generator: a finishing order is chosen (random, or picks first),
  finishing times are drawn per place, and every duck gets a random swim style (fast starter/closer) and
  surges, so the chosen winner sometimes leads all the way and sometimes comes from behind.

## Deploy
Push the folder contents to the `duck-race` repo root and enable GitHub Pages (main branch, root).
