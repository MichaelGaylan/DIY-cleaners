# DIY Cleaners — Build list

## 🔴 Needs you
- [ ] MAKE-032 · Report emails show "Bootleggers Kitchen" as sender · Infra · S · added 2026-11-27 — the app already sends from_name "DIY Cleaners" (since 1.4.0), so Web3Forms is overriding it with the account name. In the Web3Forms dashboard (app.web3forms.com), open the DIY Cleaners access key/form settings and change its name or From Name to "DIY Cleaners"; if there is no per-form option, change the account name in Account settings, or contact Web3Forms support

## 🔵 Build list
- [ ] MAKE-036 · Add your own recipes: create, edit and save personal recipes on the device (seen in DIYFormula, Homemade) · Feature · M · added 2026-12-09
- [ ] MAKE-037 · Share a recipe as text, link or PDF, not just print (seen in DIYFormula) · Feature · S · added 2026-12-09
- [ ] MAKE-038 · Shopping list: tick missing ingredients and get one combined list (seen in EWG Healthy Living lists) · Feature · M · added 2026-12-09
- [ ] MAKE-039 · Batch size scaler: half, double or a custom bottle size, amounts recalculated (seen in Dilution Toolbox, Soaper) · Feature · M · added 2026-12-09
- [ ] MAKE-040 · Essential oil dilution helper: drops for a bottle size and strength, with pet and kid cautions (seen in Dilution Toolbox, Essential Oil Blending Tool) · Feature · M · added 2026-12-09
- [ ] MAKE-041 · Cleaning routine and reminders: rooms or tasks due, linked to the recipe to use, with streaks (seen in Tody, Sweepy, Spark Cleaning, Plastnofy) · Feature · L · added 2026-12-09
- [ ] MAKE-042 · "Make again" reminders: "made on" date per batch and a nudge when its use-by window ends (not seen in competitors) · Feature · M · added 2026-12-09
- [ ] MAKE-043 · Impact tracker: plastic bottles and chemicals avoided, next to money saved (seen in Plastnofy) · Feature · M · added 2026-12-09
- [ ] MAKE-044 · Ratings and notes on recipes, e.g. "worked great on grout" (common in recipe apps) · Feature · S · added 2026-12-09
- [ ] MAKE-045 · Search by store product: type a store-bought product (e.g. "glass cleaner", "Windex") and see the DIY recipes that replace it, using each recipe's "replaces" field; lighter alternative to barcode scanning · Feature · S · added 2026-12-09

## 🟡 Hold

## 🟣 Done
### 1.7.2 · build 2026.12.08-4
- [x] MAKE-035 · Scroll-down cue to the safety Accept: before the warning is accepted, a bouncing-arrow "Scroll down to read and accept" pill (Spanish: "Baja para leer y aceptar") floats above the tab bar on the Safety page; tap it to jump to the Accept card; it fades out once Accept is on screen and is gone after accepting; respects reduced motion. Also (1.7.1) the locked tab bar stays solid with readable icons instead of fading to 35%, Safety tab at full strength, other tabs softened to 62%; checked on all 8 themes, with and without a background scene, English and Spanish, iPhone 13 and SE (screens: design/release-1.7.1/ and design/release-1.7.2/ in project files) · UI · S · added 2026-12-08

### 1.7.1 · build 2026.12.08-3
- (MAKE-035, first part: solid tab bar while locked; see 1.7.2)

### 1.7.0 · build 2026.12.08-2
- [x] MAKE-034 · Buy me a coffee: coffee-cup "Buy me a coffee" row at the top of Settings and a donate button in About; gentle reminders taking turns (a soft card drifting slowly across the Recipes page, and a wiggling cup after "I made this"), each with ✕ and "Don't ask again"; none in the first 3 days or first 5 opens, then one ask per 14 days in total, none for 90 days after a donate tap; Square link (square.link/u/vi8tpknC) opens in a new tab; English and Spanish, Help topic added; counters on the device only · UI · M · added 2026-12-08

### 1.6.0 · build 2026.12.08-1
- [x] MAKE-033 · Background scenes: 24 original soft illustrated backgrounds (Nature: Meadow grass, Rose silk, Desert, Mountains, Snowy pines, Chapel in the hills, Ocean view, Lavender fields, Leaf shadow, Palm & peach; Sports: Basketball, Football, Golf green, Soccer, Hockey; Motorsports: Drag strip, Motocross, Open-wheel race car, Checkered flags; Animals: Deer at dawn, Horse in the field, Fox in the snow, Songbird, Butterfly) shown lightly transparent behind the app, Transparency slider (30–95%, default 65%), Remove for a plain background; picker in Settings with tabbed categories that pop open and fold back once a scene is picked, sample cards slide down from under the tabs; Spanish names and Help; saved on the device (screens: design/release-1.6.0/ in project files) · UI · M · added 2026-12-08

### 1.5.0 · build 2026.11.27-2
- [x] MAKE-031 · Spanish: whole app translated (UI, all 269 recipes in data/recipes.es.json, safety warnings, never-mix chart, bleach dilutions, safety gate and ammonia popups, Help, About, What's new); English / Español picker in Settings and on the first-open safety popup, saved on the device, default English; accent-insensitive search; reports still arrive with the English recipe name plus the reader's language · i18n · L · added 2026-11-27

### 1.4.3 · build 2026.11.27-1
- [x] MAKE-030 · Bottom tab bar easier to see: bigger icons (38px) and labels, full-contrast text, solid bar so list content no longer shows through, more bottom padding so the last card clears the bar · UI · S · added 2026-11-27

### 1.4.2 · build 2026.11.25-1
- [x] MAKE-029 · New app icon, Option A "Glow drop" (glowing VYBEON droplet with a white leaf and sparkle on navy) for Home Screen and favicon; options sheet in design/app-icon/ · UI · S · added 2026-11-25

### 1.4.1 · build 2026.11.18-4
- [x] MAKE-028 · Dedicated DIY Cleaners Web3Forms key swapped in (was reusing VYBEON Make's) · Build · S · added 2026-11-18

### 1.4.0 · build 2026.11.18-3
- [x] MAKE-027 · Report a problem sends in-app via Web3Forms straight to the VYBEON inbox (success:true before "Sent", Copy report text + clipboard fallback, subject prefix "Cleaners —", problem type kept after it); inbox address removed from the app and repo · Feature · M · added 2026-11-18

### 1.3.2 · build 2026.11.18-2
- [x] MAKE-026 · Report email subject line is exactly "Cleaners" · UI · S · added 2026-11-18

### 1.3.1 · build 2026.11.18-1
- [x] MAKE-025 · "Report a problem" sends a pre-filled email to the VYBEON team (mailto) instead of a GitHub issue · UI · S · added 2026-11-18

### 1.3.0 · build 2026.11.17-4
- [x] MAKE-018 · "Put DIY Cleaners on your Home Screen" banner (DIY Cleaners name and app icon, not VYBEON Make): no app store needed; iPhone: Share, then Add to Home Screen; Android: ⋮, then Install app; dismissible with ✕, hidden once installed (reference: design/home-screen-banner-reference.png) · UI · S · added 2026-11-17
- [x] MAKE-019 · Hero header under the title bar: "Make it yourself" with "Everyday products, with ingredients you can say out loud." (reference: design/hero-header-reference.png) · UI · S · added 2026-11-17
- [x] MAKE-020 · Print button at the bottom of each recipe, or wherever it fits best (today's Print label button sits mid-page, under the recipe card) · UI · S · added 2026-11-17
- [x] MAKE-021 · Costs and savings: give every pantry ingredient a typical US cost, show each recipe's cost per batch next to the store-bought product it replaces, plus a "Saved by making it yourself" running total card (tap "I made this" to count a batch) (reference: design/savings-card-reference.png) · Feature · L · added 2026-11-17
- [x] MAKE-022 · Scramble (minify/obfuscate) the published app code so the live site is unreadable, while the source in GitHub stays readable · Build · M · added 2026-11-17
- [x] MAKE-023 · Keep a private decoder map (readable source + mapping) only in the GitHub repo, excluded from the live site · Build · S · added 2026-11-17
- [x] MAKE-024 · Copyright notice in the app (About and footer) and in the source code · Content · S · added 2026-11-17

### 1.2.0 · build 2026.11.17-3
- [x] MAKE-008 · Create a proper app icon (Home Screen and favicon) in VYBEON style · UI · S · added 2026-11-17
- [x] MAKE-009 · Color theme switcher using the 7 VYBEON ONE swatches (source: design/vybeon-theme-swatches.pdf): Blush #D8DEDA #F7E4DA #F5CAD3 #E7AEB5 #957F86; Midnight #111520 #212C45 #465B75 #788AA8 #EBE7D8; Mocha #E8DED6 #E1CCB4 #D7B795 #A7886C #7A573D #93674A; Coastal #F0A9A0 #F8F0DF #C5EEE4 #B6D7DE #5D636F; Rosewood #F3DBC0 #F0A9AE #C96A7C #963F5F #3F1020; Forest #D9D6D0 #A5B08C #62805C #405842 #384C42; Linen #ECEDE9 #D5CCC3 #F2E9E0 #DFD4CA #D1BCAE · UI · M · added 2026-11-17
- [x] MAKE-010 · Link for reporting problems (from a recipe and the ☰ menu) · UI · S · added 2026-11-17
- [x] MAKE-011 · Liquid glass buttons: a bubble stretches across and springs into place where it applies (nav tabs, category picks) · UI · M · added 2026-11-17
- [x] MAKE-012 · Replace Kitchen, Pets and Bugs category icons with picks K2 fork and knife, P1 paw print, B2 beetle; glow tile on dark swatches, light chip on light swatches (glyphs and tile rules: design/category-icons.py, preview: design/category-icon-options.html) · UI · S · added 2026-11-17
- [x] MAKE-013 · Safety gate on first open: one-time popup ("mixing chemicals can be life threatening") with OK that opens Safety; Safety ends with Accept / Decline; the app stays locked until Accept, and Decline loops back to the warning · Safety · M · added 2026-11-17
- [x] MAKE-014 · What can I make? groups the makeable recipes by category, with a recipe count on each category tile like the Recipes page · UI · S · added 2026-11-17
- [x] MAKE-015 · New title bar with round icon buttons, including a gear that opens a new Settings page (reference: title-bar-reference.png) · UI · M · added 2026-11-17
- [x] MAKE-016 · Redo all remaining app icons in the agreed MAKE-012 style (glow tile on dark swatches, light chip on light) · UI · M · added 2026-11-17
- [x] MAKE-017 · Add Ammonia to the What can I make? ingredient list; ticking it shows a warning popup (never mix with bleach: chloramine gas; ventilate; store apart) that must be acknowledged before it is added · Safety · S · added 2026-11-17

### 1.1.1 · build 2026.11.17-2
- [x] MAKE-005 · (fix) "MAIN" meant the all-recipes list: removed it, so Recipes opens on a category grid (Kitchen, Bathroom, Glass and mirrors…); the never-mix banner is back on top · UI · S · added 2026-11-16

### 1.1.0 · build 2026.11.17-1
- [x] MAKE-007 · Merge the 250 recipes from the VYBEON Clean PDF with the 44-recipe library: 269 total, 24 duplicates combined, 1 left out (DIY hand sanitizer, FDA advises against), #139 relabeled Disinfect → Sanitize, never-mix check on every recipe · Content · L · added 2026-11-17
- [x] MAKE-004 · VYBEON color swatches: navy #071338, glow #22c4ff → #4b6bff → #b04dff, action blue #2fa8ff → #2463ff, glass cards, system font, rounded corners · UI · M · added 2026-11-16
- [x] MAKE-005 · First attempt: removed the never-mix banner (misread; corrected in 1.1.1) · UI · S · added 2026-11-16
- [x] MAKE-006 · ☰ menu with Help and About (version, build, recipe counts and sources, what's new) · UI · M · added 2026-11-16

### 1.0.0 · build 2026.11.16-1
- [x] MAKE-003 · Standalone DIY cleaning app: 44 recipes, 9 categories, Cleans/Sanitizes/Disinfects labels, Safety tab, What can I make?, saved recipes, print labels, offline · UI · L
- [x] MAKE-001 · DIY cleaning recipe library (Claude Doc, content for the app) · Content · L

## ⚪ Dropped
- MAKE-002 · Recipe library built into VYBEON-make v1.4.0 · UI — wrong repo, overwrote an existing app; reverted (commit df9fb8b)

---
Next free ID: MAKE-046
