# Onigiri User Guide

Onigiri tracks calories, nutrients, sodium, and water on iPhone, iPad,
and Apple Watch. Everything you log is stored in **Apple Health** on
your device — no account, no servers, nothing to lose other than weight.

**Contents:**
[Getting started](#getting-started) ·
[Today](#the-today-screen) ·
[Logging food](#logging-food) ·
[Screenshots, pages & menus](#nutrition-from-a-screenshot-page-or-menu) ·
[Water](#water) ·
[Foods & Meals](#the-foods-library) ·
[Goal](#the-goal-tab) ·
[Calendar & streaks](#calendar-and-streaks) ·
[Apple Watch](#apple-watch) ·
[Widgets](#widgets-and-complications) ·
[Siri](#siri-and-shortcuts) ·
[Reminders](#reminders) ·
[Settings](#settings-reference) ·
[Backups](#backups-and-your-data) ·
[iPad](#ipad) ·
[FAQ](#faq)

---

## Getting started

On first launch Onigiri walks you through:

1. **Health access** — Onigiri reads your energy burn, weight, and
   nutrition history, and writes the food, sodium, and water you log. It
   also reads (never writes) your height, date of birth, and biological
   sex, used only to estimate your resting burn — the baseline of every
   day's calorie budget. Grant
   everything for the full experience; you can change it later in the
   Health app (Profile → Apps → Onigiri).
2. **A weight goal** (optional) — a target weight and date. You can set
   or change this any time on the Goal tab, or skip it entirely.
3. **Water settings** — your serving size and daily goal.

Each day's budget comes from that day's own burn — see
[How your daily budget works](#how-your-daily-budget-works). The Goal
tab's projection assumes a 2,000 kcal/day burn until Apple Health has
activity history, then uses your real 14-day average.

## The Today screen

Today is home: your calorie balance for the day, at a glance.

- **The headline** is either your ± kcal balance (burned minus eaten) or
  a countdown of **kcal left** toward your daily budget — pick in
  Settings → Appearance. It turns amber when you're within a snack of
  the budget, and reads **kcal over** once you've gone past it.
- **Progress gauges** (Settings → Appearance) wrap the headline in a
  ring showing how much of the day's budget you've eaten.
- **Burned / Eaten** appear as cards below or flanking the headline
  (Settings → Appearance → Burn and intake).
- The **tracked-metric row** shows two metrics of your choice — sodium
  and water by default; any nutrient with a custom target and icon via
  Settings → Metrics.
- The **Daily goal card** shows the deficit so far vs. target (or budget
  left, in maintain mode) with your reward badge filling as you go.
- **Details ›** under the headline opens the full nutrient breakdown
  for the day — macros, minerals, vitamins, and every logged entry. It
  opens with the day's arithmetic in full: budget, logged, remaining,
  active and resting burn, and **Net**, which reads like the sodium row
  — `1,200 / 500 kcal deficit` is the deficit that counts so far against
  what you needed, green once you're past it. Past days show the same rows, built from
  the budget that day actually had.

**Browsing days:** swipe left/right anywhere, use the ‹ › arrows in the
top bar, or tap the calendar button beside them to jump to any date from
a month grid. Tapping the **Today** tab while you are already on it
brings you back to today.
Logging while browsing a past day logs *to that day* — backfilling
yesterday's forgotten dinner takes two taps.

**The log** lists the day's entries grouped by meal (Breakfast, Lunch,
Dinner, Snack, Water). Tap a group to expand it, swipe an entry right
to edit, left to delete — deletes offer a one-tap **Undo**. Entries
that came from a saved meal carry a small 🍽️ mark, and editing one
shows a **Contains** list — each food in the meal with its share of
the calories, scaling live as you change the serving count. **Tap a
line in that list to open the food itself**, to check or correct its
numbers. Lines whose food is no longer in your library — renamed,
or deleted since — simply aren't tappable; the breakdown still shows
what was logged. (Meals logged before the mark existed show neither —
the breakdown is recorded at logging time.)

Editing a food from there changes the **food in your library**, not
the entry you already logged. That's deliberate: history stays what
it was. To change the entry, swipe it to edit.

**Logged something you never saved to your library?** Swipe the entry
to edit it. If it doesn't match anything you've saved, the edit sheet
offers **Save to Library** (keeps this entry as it is) and **Save to
Library & Log Today** (also logs a fresh entry for today; the original
stays exactly where it was).

**Logged it on the wrong day?** The edit sheet's **Time** row has two
chips — the date and the time of day. Tap either and the picker opens
in a sheet of its own, with **Cancel** and **Done**: nothing moves until
you tap Done, and a future time is pulled back to now.

## Logging food

Tap the **+** button (bottom corner) to open the Log sheet.

- **Favorites / Foods / Meals** scopes list your library, with your
  favorites and recent items first. Tap an item, adjust the portion
  (quarter-step ± or type any quantity), and log.
- **Search** (top of the sheet) finds foods and meals already in
  your library.
- Two doors stay pinned at the **bottom** of the sheet — the camera
  button and the describe field — on all three scopes. The same two
  sit at the bottom of a blank **Add Food** form.
- **Describe food or meal**, beside the camera button, appears whenever
  AI or online lookups are on. Type what you ate in plain language
  ("two eggs and a slice of buttered toast") and Onigiri shows an AI
  estimate, matching results from the online food database, or both.
  Tap an AI estimate to open the full food form with every value
  editable; tap an online result to log it and save it for next time.
  See [AI features](#ai-features).
- **Scan Barcode, Label, Menu, or Food** — the camera button beside it
  (a full labeled row when both AI and online lookups are off). Point
  it at a barcode for a database lookup, or tap the shutter and Onigiri
  works out what it is looking at:
  - a **nutrition-facts label** — the numbers are read off the label
    itself, on-device. Great for foods no database knows.
  - a **menu** with printed calories — a board over the counter, a card
    on the table — becomes a searchable list you order from. See
    [Screenshots, pages & menus](#nutrition-from-a-screenshot-page-or-menu).
  - a picture that merely **names** a food with no panel on it: a
    bakery-case card, a shelf sign, the front of a package.
  - with AI on, **the food itself** — a plate, a bowl, a salad. Onigiri
    names the dish, lists the typical components it assumed, and
    estimates the nutrition.

  Anything **estimated** stops on a **Check the Estimate** screen before
  it fills anything in, where a note in your own words can correct it —
  see [Refining an estimate](#refining-an-estimate). If a photo names
  more than one item, Onigiri asks which you meant rather than guessing.
  Nothing is logged until you say so. (With AI off, a sign still fills
  in the name and serving it can read, leaving the calories to you.)
- Inside the scanner, **Choose Photo** reads a saved image the same way,
  and **Choose Menu Document** opens a restaurant's nutrition PDF from
  Files.

**Online databases** (off by default; Settings → Online Database):
with online lookups off, the library **Search** field is all you get
and the scanner reads labels on-device. Turned on, barcode scans and
the describe field's database results use
[Open Food Facts](https://world.openfoodfacts.org),
[USDA FoodData Central](https://fdc.nal.usda.gov), or both — FDC needs a
free api.data.gov key, stored in your device's Keychain.

## Nutrition from a screenshot, page, or menu

Restaurants usually publish nutrition on their own site and nowhere
else — so the numbers exist, but only in a browser. Rather than
switching back and forth and retyping every field, hand it to Onigiri.

### The share sheet

The main route, and the one that needs no screenshot at all:

1. In Safari (or Files, or Photos), tap **Share**.
2. Choose **Onigiri**.

That works for a nutrition **page**, a nutrition **PDF**, a **link** to
either, and a plain **image**. Onigiri reads what you handed it and the
app never has to open.

Onigiri reads only what you hand it — it doesn't watch your browsing,
your clipboard, or your photo library. Share a **link** and it will
fetch that one address so there's something to read; a page, PDF, or
image shared directly is read on your device with no request at all.

A page that hides its figures behind a tap is worth turning into a PDF
first: **Share → Options → PDF** in Safari.

Don't see Onigiri in the share sheet? Scroll to the end of the row and
tap **Edit Actions** to pin it.

### One item, or a list

- **One food** — a product page that states its nutrition in a sentence
  — goes straight to a confirm step: what will be logged, which meal it
  belongs to, and how many. In the app a single food opens the full food
  form instead, where every field is editable.
- **Several foods** — a menu section, a comparison table, a whole
  restaurant guide — opens a **searchable list**. Pick an item and the
  confirm step gives two actions: **Log** writes it to Health (and, with
  the **Save to Food Library** toggle on, keeps it in your library too),
  while **Save** keeps it in the library only — a menu is read once, and
  not everything on it is necessarily being eaten right now. Either way
  you land back on the list with a mark beside what you picked (a
  checkmark for logged, a bookmark for saved-only) and a note of what's
  gone in so far. **Back** returns to the list without touching
  anything; order the rest of the table without re-sharing anything,
  and tap **Done** when you're finished.

Saving to your library is optional in the app — off by default, since
saving is the option, not the price of logging. Shared from outside the
app (the share extension) it always saves, since there's no second
visit to catch it.

If the document doesn't name its restaurant — and printed guides often
don't — Onigiri asks. What you enter trails each item, so "Greek
Chicken" saves as "Greek Chicken (CAVA)".

### Other ways in

- **Visual Intelligence** (iOS 26 and later, on iPhones that have it) —
  point Camera Control at a food, a label or a menu, or take a
  screenshot, and pick Onigiri's **Identify from Photo**. Onigiri opens
  and reads that picture exactly as its own camera button would: a
  label fills the form, a menu becomes a list, a plate gets an estimate
  you can check.
- **A saved screenshot** — open the scanner and use **Choose Photo**.
- **A menu PDF on your device** — **Choose Menu Document**, inside the
  scanner.
- **A photographed menu board** — just take the picture; printed
  calories are read off it directly.

### A few things worth knowing

- **The reading is on-device first.** Apple's text recognition reads the
  image or document, and the nutrition parser takes what it can. If AI
  is on it fills the blanks a web table leaves — including the **name**,
  which a photographed label never carries. Values printed on the page
  always win over anything the AI suggests.
- **A menu with no calories printed on it** (most independents) is a
  question for AI: with it on, Onigiri lists what the menu offers with
  an estimate beside each dish, marked ✨. With it off, a menu without
  printed figures can't be read.
- **Impossible figures are dropped, and suspect ones are marked.** Page
  furniture — a price, a copyright year — sitting under a nutrition
  heading used to be readable as sodium. The confirm step lists
  everything that will be written to Health, not just the calories, so
  nothing lands unseen.
- **Nothing is logged automatically.** Every route ends at a confirm
  step or the food form.
- **Works with AI off**, just less completely: printed tables still read
  on-device; estimates are the part that needs a model.

> Earlier versions had a **Paste Nutrition Screenshot** row. It's gone —
> the share sheet covers copying from Safari end to end, without the
> screenshot, the clipboard, or the permission prompt.

## AI features

Onigiri's AI is **entirely optional and off by default** — nothing
AI-related runs until you turn on the switch (offered once during
onboarding, always in Settings → AI), and the app works fully
without it. Online lookups are a separate switch with the same
stance: everything network-touching ships off.

What AI does, when it's on:

- **Estimates from a description** — the **Describe food or meal**
  field (Log sheet, Add Food form) shows an **"Estimate with …"** row:
  type what you ate in plain language, tap, review the estimate
  (calories, sodium, and the macros: fat, carbs, protein, fiber, sugar)
  in the full food form, and save or log.
- **Describe a whole meal** — in the meal builder, the same search
  field takes a description: "chicken burrito bowl with rice, beans,
  and guacamole". Tap the estimate row and Onigiri breaks it into
  parts, each with its own portion and nutrition, and matches them
  against foods you already have. See
  [Meals from a description](#meals-from-a-description).
- **Meal names** — building a meal suggests a short name from its
  foods.
- **Label reading** — labels are read by Apple's on-device text
  recognition first; the AI only fills values the local reader
  missed, from the label's own text.
- **Screenshot and page reading** — a shared or picked screenshot of a
  published nutrition page gets the same treatment, plus the food's
  name, which the label parser has no way to know. Read from the
  page, never estimated. See
  [Screenshots, pages & menus](#nutrition-from-a-screenshot-page-or-menu).
- **Identify Food** — photograph a plate and the AI names the dish
  and estimates a typical serving, component by component.
- **Reading a sign** — a bakery card, a shelf sign, the front of a
  package: the AI reads the name off the picture and estimates from
  it, which no image classifier can do.
- **Listing a menu** — a menu with no calories printed on it (most
  independents) is read as a list of what's offered, with an estimate
  beside each dish so the list is something you can choose from.
- **Refining an estimate** — every estimate above can be corrected in
  your own words before it fills anything in. See
  [Refining an estimate](#refining-an-estimate).

Every estimate is clearly captioned ("AI estimate from … — review
before saving.") and nothing is saved or logged without your review.
Foods and meals created with AI keep a small ✨ next to their name —
in the Food Library and on the day's log — so the provenance stays
visible after saving.

**Engines** (Settings → AI → Engine):

- **Apple Intelligence** (default) — runs on the iPhone itself, on
  supported models. No data is sent to third parties — everything
  remains on the device.
- **Anthropic** or **OpenAI** — bring your own API key; the model
  name is editable. Keys live in the device Keychain, never in
  backups or exports, and are sent only to their own provider.
- **Local AI** — any OpenAI-compatible server you run (Ollama,
  LM Studio — Gemma, Qwen, or any model), by URL, with an optional
  token and a "model accepts photos" switch for photo identification.

Whatever the engine, the on-device first stages always run locally:
label and menu text recognition, the food-photo screening, and barcode
scans (which never use AI at all). With a remote provider, only the
text you typed, the note you wrote to refine an estimate, the label or
menu transcript, or the photo goes out — under your key, to that
provider alone. Details in the
[Privacy Policy](Privacy-Policy).

### Refining an estimate

An estimate is a guess about a typical serving, and the person holding
the phone knows things the photo doesn't. So anything Onigiri
**estimates** — a dish identified from a photo, a food named by a sign
— stops on a **Check the Estimate** screen before it goes anywhere:

- the name, the calories and sodium, and the components the estimate was
  built from, itemised;
- an **Add context** field: *"no dressing"*, *"I only ate half"*,
  *"it's tofu, not chicken"*, *"add half an avocado"*;
- **Refine**, which re-asks with your note, and **Use**, which hands the
  estimate on to the food form (or the confirm step) exactly as before.

This matters more than it looks. With Apple Intelligence, the model
never actually sees your photo — Apple's on-device vision names the
dish, and the language model works out a *typical* serving of it. So
the salad comes back dressed, whole, and average, and your note is the
only thing that can say otherwise.

Two rules make it safe to use freely:

- **A refine that doesn't take costs you nothing.** If the model
  declines, or answers with something implausible, the estimate you
  already had stays on screen and Onigiri says the refine didn't land.
  It never blanks and makes you photograph your food again.
- **The first estimate is always one tap away.** Once a note has landed,
  **Use the first estimate** puts the original back.

Notes are used once and thrown away — nothing is remembered between
photos, and no note is stored with the food you save. You can refine
more than once; each note builds on the estimate in front of you, and
the ones that landed are listed under the ✨ caption.

The same thing appears wherever an **"Estimate with …"** row shows (the
describe field, the meal builder): once an estimate is showing, a note
field under it takes *"and add avocado"* without retyping the
description.

Printed figures are never "refined" — a nutrition label, a published
table, or a menu's own calories are reported as printed. Correcting a
misread is what the food form is for.

## Water

Water lives on Today: the hydration row shows progress toward your
daily goal, and one tap on it logs a serving. More ways to log a
serving:

- **Long-press the + button** (enable in Settings → Water)
- The **water widget** on your Lock Screen
- The **Control Center button**
- The **watch app's Log water button**

Serving size and daily goal are in Settings → Water.

Prefer milliliters? Settings → Units switches water to mL — and weight
to kilograms, sodium to grams of salt. Automatic follows your region,
and only the display changes: logged data never converts. See
[Units](#settings-reference).

## The Foods library

The Foods tab is your personal food database.

- **Favorites / Foods / Meals** scopes, searchable by name (foods and
  meals already in your library), sorted by ranked (favorites first,
  then recency), recent, or name.
- **+** opens a chooser: **Add Food** — type the numbers, scan a
  barcode, label, menu, or (with AI) a photo of the food itself, or
  describe it to pull an AI estimate and/or online database results —
  or **Add Meal**, to build one from scratch. The scan and describe
  doors appear only on a **blank** food form; a form already filled in
  from a scan shows where its numbers came from instead. Onigiri spots
  duplicate foods by barcode and offers to update the existing entry
  instead of creating a twin.
- **Star a food** to pin it to Favorites — on the phone and the watch.
- **Meals** bundle foods with quantities ("Chicken & rice" = 1 chicken
  breast + 2 rice bowls). Logging a meal logs every component in one
  tap. Meals can be favorites too. Wherever meals and foods share a
  list, meals wear a small 🍽️ mark (pick 🍱 or any emoji under
  Settings → Appearance → Meal mark).

Everything in the library syncs to the watch automatically.

### Meals from a description

Building a meal by hand means picking each food. With AI on, the meal
builder's search field takes a **description** instead — it's the same
one field, so "chicken burrito bowl with rice, beans, and guacamole"
works where you'd otherwise type "rice" to filter.

Tap **"Estimate this meal with …"** and the meal arrives in parts:

- Each part gets its own row with a portion, calories, and a quantity
  you can adjust or swipe away — nothing is fixed.
- Parts you **already have** are matched to your saved food and marked
  *in your library*; those keep your saved numbers rather than the
  estimate's.
- Parts you don't have are marked ✨ **new**, and the footer says how
  many foods saving will add.
- The meal gets a suggested name, which you can replace. (Typed a name
  first? Yours is kept.)

**Nothing is written until you tap Save.** Cancel and your library is
exactly as it was — no half-built meal, no stray foods. Saving adds the
new foods (each marked ✨) and builds the meal from all of them.

As with every estimate: the numbers are the model's best guess at a
typical portion, shown for you to correct before saving.

## The Goal tab

Two modes:

- **Lose Weight** — set a target weight and date. Onigiri computes the
  **daily deficit** needed and your **Daily budget** (average burn minus
  deficit). The chart shows your weigh-ins (from a smart scale or manual
  Health entries), their 7-day average, and — once a downward trend
  exists — the date you'll hit your target at the current pace.
  A **Last 30 days** row compares what your logged deficits predicted
  against what the scale actually did.
- **Maintain** — eat what you burn. The budget is your expected daily
  burn; any deficit earns the day's badge.

**Goal answers two questions and only two:** what your goal allows per
day, and how that was worked out. Nothing on this screen moves during
the day — the day in progress belongs to Today.

Aggressive plans (over 1,000 kcal/day deficit or under 1,500 kcal/day
budget) get flagged — the fix is a later target date, not eating less.

### Two budgets, and why they differ

Goal shows **one** number, and it is an average:

> **Daily budget** ≈ 2,000 kcal/day
>
> *This is what an average day allows. Today's own budget follows the
> energy you actually burn, so Today can read higher or lower.*

That sentence is the whole point. Today's figure is built from the
energy **this** day has actually burned, so at lunchtime the two can sit
hundreds of calories apart without either being wrong. Goal describes a
kind of day; Today describes this one.

### How your daily budget works

Your **budget** is what you can eat that day and still be on plan:

    budget = the day's own burn − the deficit you need

Meeting the goal is simply finishing at or under it.

The burn has two halves, and they behave differently on purpose:

- **Resting burn is credited up front** — the whole day's worth, from
  midnight. It's the predictable part and it happens whether or not you
  move, so it's in your budget at breakfast rather than trickling in
  hour by hour. Onigiri uses whatever Apple Health has recorded, floored
  by an estimate from your height, weight, age, and biological sex, so a
  morning never reads as though you'd burned nothing yet.
- **Active burn is earned** — exactly what your watch recorded, never
  filled in and never estimated. No watch, no active credit, and a
  smaller budget for the day. That's deliberate: wearing it is what
  earns the extra room.

So today's budget starts near your resting burn and grows as you move.
Today is where you watch that happen; in maintain mode its card is
labelled **Today's budget** for exactly that reason.

The resting estimate needs your height and date of birth in Apple
Health. Without them Onigiri says so rather than guessing, and uses only
the resting energy Health has already recorded.

### How your budget is calculated

The disclosure of the same name on Goal shows the **recipe**, not just
the ingredients — every figure you'd need to check the arithmetic
yourself:

- **To lose** and **Days left** — the two inputs, and the caption under
  them does the sum in your own live numbers.
- **Deficit needed** — what those two ask of each day.
- **Resting budget** — your resting burn less the whole deficit. This is
  the guaranteed floor: resting happens whether or not you move, so
  that much is in hand at breakfast on any day. (Absent when the deficit
  swallows it — which is itself worth seeing.)
- **Average daily burn**, and beneath it **Average burn, from data** —
  what the scale says you actually burn, worked out from your logged
  intake and your real weight change. A cross-check, deliberately placed
  next to the thing it checks. It needs a few weeks of tracked days
  before it says anything, and it only ever *reports*: Onigiri never
  quietly moves your budget onto it, because it can't tell
  under-logging from water weight.
- **Resting burn, full day** — the estimate from your height, weight,
  age, and sex. It is not a component of the two burn averages above it
  (those are Health's measured figures); it's kept because it *floors*
  each day's resting credit, which is the only explanation for "Burned
  today" reading far above what Health shows so far.

None of these move during the day.

**Which target a past day is judged by.** The deficit target is
recorded each day as it happens, so a day is graded against the goal it
was actually living under — losing weight, or editing your goal, moves
today's target and not yesterday's. The burn itself is always re-read
from Apple Health, so a past day reflects what that day really did.

Weight comes from Apple Health when available; enter it manually
otherwise. A weigh-in recorded anywhere else — a smart scale, the
Health app, another tracker — shows up here as it arrives, with the
chart and the projection redrawn; you don't need to leave the tab or
reopen the app. Removing a goal never touches your logs.

## Calendar and streaks

The Calendar tab is the month at a glance:

- Days that met their goal earn your **reward badge** (the onigiri —
  or pick a trophy or any emoji in Settings → Appearance).
- The header counts badges this month and your **current streak**.
  Tap **Details** for month stats: days tracked, goal-met rate, total
  deficit, and the scale change over the month.
- Days are judged by the goal that was in force *on that day* — moving
  your goalposts today doesn't rewrite history.
- Days below a calorie threshold (Settings → Metrics → untracked
  threshold) count as untracked rather than failed — a forgotten
  logging day breaks the streak, but doesn't pretend you fasted.
- Tap any day for its full nutrition breakdown; tap **View day** to
  open it on Today for editing.

## Apple Watch

The watch app stands alone — it reads and writes the same Apple Health
data, and your food library syncs from the phone.

- **Home**: your balance (or kcal-left) headline, the day's gauge, and
  a one-tap **Log water** button.
- **Log**: favorites first, then recents — tap to log a food or meal.
  Tap an entry in the day list to adjust its calories with the crown or
  ± buttons, or remove it — a removal can be undone for a few seconds by
  tapping the confirmation that appears.
- **Metrics**: sodium, water, and your custom tracked metrics.
- **Complications**: calorie balance, water, streak, and a summary —
  for every watch face family, including corner and inline.

Logs sync between phone and watch through Apple Health itself —
typically within seconds in both directions.

## Widgets and complications

**Home Screen / Lock Screen (iPhone & iPad):**

- **Today** (small/medium/large) — the balance ring, burned/eaten,
  your tracked metrics, and a Log button that deep-links into the Log
  sheet. In **extra large** — on iPad, and on iPhone with iOS 27,
  which also adds a tall portrait shape — the spare room shows how
  the day's burn splits into Active and Resting, and what you have
  logged today.
- **Gauge** — the day's progress ring, small and glanceable.
- **Month Stats** — goal-met days and streak; tapping opens the
  Calendar.
- **Water** and **Streak** — lock-screen accessories.
- **Control Center** — a log-water button.

Widgets refresh within seconds of a log — including logs made on the
watch or in other Health apps.

## Siri and Shortcuts

Log and check your day by voice — no setup needed, the phrases work
once the app has been opened after install. The first time you use one,
Siri may ask to **turn on Onigiri's shortcuts** — tap Turn On.

**Logging:**

- **"Log water in Onigiri"** (or "log a glass of water in Onigiri") —
  logs your standard serving.
- **"Log _meal name_ in Onigiri"** — any saved meal, by name: "Log
  chicken and rice in Onigiri."
- **"Log _food name_ in Onigiri"** — any favorite or recent food:
  "Log protein shake in Onigiri."
- The generic forms work too — "Log a meal in Onigiri" makes Siri ask
  which one.

**Asking about your day:**

- **"How many calories do I have left in Onigiri?"** — Siri speaks
  your remaining budget ("You have 320 calories left today") or how
  far over you are, with a summary card.
- **"How much water have I had in Onigiri?"** — your progress toward
  the day's water goal.
- **"How much sodium have I had in Onigiri?"** — today's sodium
  against your limit, and whether you're over.
- **"How much _protein / carbs / fat / saturated fat / fiber / sugar /
  cholesterol / caffeine_ have I had in Onigiri?"** — any macro, by
  name. If the nutrient is one of your Today tracked metrics, Siri
  answers against its target ("You're at 32 of 120 grams of protein");
  otherwise you get the plain total.

**Describe a food** (iPhones with Apple Intelligence):

- **"Describe a food in Onigiri"** — Siri asks *"What did you eat?"*;
  answer in plain language ("half a cup of rice and a fried egg"),
  Siri reads back the estimate, and **nothing is logged until you
  confirm**. Hands-free logging for foods that aren't in your library.

**On Apple Watch**, the same logging and ask-back phrases work from
raise-to-speak — no phone needed.

Names don't have to be exact — "the chicken rice" finds "Chicken &
rice." New and renamed foods and meals become sayable automatically.

The same shortcuts appear in **Spotlight** (type "log water"), the
**Shortcuts app** — where the Log Water action also takes an ounces
amount for automations ("at 10 PM, log 20 ounces"; the parameter is
always ounces, whatever display unit you've picked) — and can be
assigned to the **Action button**. Apart from Describe a food, none of
this requires Apple Intelligence — it works on any iPhone that runs
Onigiri.

## Reminders

Settings → Reminders, three independent nudges, all computed from your
actual day:

- **Meals** — a nudge if you haven't logged by mealtime.
- **No water logged** — checks at 11 AM, 3 PM, and 7 PM, and only on a
  day you have logged no water at all. One glass and the rest of the day
  stays quiet.
- **Streak** — an 8 PM warning when nothing is logged yet and a streak
  is on the line.

Reminders that no longer apply simply don't fire, and none of them
quotes a figure. A notification's words are written hours before it
arrives and are delivered exactly as written, so any number it carried
could be wrong by the time you read it — which is why the water check-in
asks about your day rather than counting it. Tapping a reminder lands
you in the right place to act on it. Every nudge's time is yours to
change under its toggle.

## Settings reference

Settings opens as a sheet of rows — each pushes its own screen, and the
row itself tells you the state at a glance ("Off", "2 on", the provider
name, your units). Changes apply as you make them; **Done** keeps
everything, **Cancel** offers to put every change from the session back
the way it was.

- **Appearance** — headline style (kcal balance / kcal left), energy
  stats layout (cards / beside balance), progress gauges, the food
  icon, the water icon, the meal mark (plate, bento, or any emoji),
  the reward badge (onigiri, trophy, or any emoji), and **Theme**. A
  **Daily Goal card** switch hides Today's goal card — the whole door
  to Goal, not just its numbers — if you would rather not see it.
  - **Theme** is System, Light, or Dark. System (the default) follows
    iOS, so the app turns dark when your phone does. Light and Dark
    pin the app regardless of the phone's setting.
  - Three things it doesn't reach, by design: **widgets** always
    follow iOS (a widget draws in the system's appearance and an app
    can't override that), the **Apple Watch** app is always dark
    (watchOS has no light appearance), and the **launch screen**
    follows iOS, so pinning Light on a dark phone shows one dark
    frame before the app appears.
- **Reminders** — see above. The row says **On** or **Off**. If
  notifications are switched off for Onigiri system-wide, the
  Reminders screen itself says so and offers a button straight to
  iOS Settings.
- **Online Database** — the online-lookups switch (off by default),
  and the text-search source: Open Food Facts, USDA FoodData Central
  (bring your own free key), or both.
- **AI** — the master switch for every AI feature, and the engine:
  Apple Intelligence (on-device, default), Anthropic, OpenAI, or a
  Local AI server. See [AI features](#ai-features). The row says "not
  set up" until the chosen engine can actually run.
- **Units** — how weight, water, and sodium display: pounds or
  kilograms, fluid ounces or milliliters, sodium (mg) or salt (g —
  the European label convention, salt = sodium × 2.5). Each defaults
  to **Automatic**, which follows your region. Display and entry only:
  logged data, Apple Health, and backups never convert.
- **Metrics** — the two Today-row slots: sodium and water by default,
  or any nutrient with a goal or limit, custom target, and icon. The
  sodium limit (it colors sodium across the app) and the untracked-day
  threshold live here too.
- **Water** — serving size, daily goal, and hold-the-+-button logging.
  (The water icon is chosen with the other icons, under Appearance.)
- **Data** — export/import your library as JSON, automatic backups.
- **Reset** — library, goals, settings, or everything. Apple Health
  data is never touched by any reset.

## Backups and your data

- **Logs** live in Apple Health — Onigiri's resets and even deleting
  the app never remove them. Health data is yours, exportable from the
  Health app itself.
- **The library** (foods, meals, goal, water settings) is backed up
  automatically to the app's Documents folder — visible in the Files
  app, five most recent kept. Settings → Data can export/import the
  same JSON anywhere, and imports are additive (nothing is overwritten
  or lost).

## iPad

On iPad, Onigiri uses the width: Today lays the summary beside the log,
and the tab bar can become a sidebar. All four orientations and every
multitasking mode (Split View, Slide Over, Stage Manager) are
supported.

## FAQ

**Why does my budget say 2,000 kcal?**
Apple Health doesn't have activity history yet (new device, or energy
sources not granted). The budget uses your real 14-day average once it
exists.

**Why can't I log?**
If Health write access is denied, every log fails — Today shows a hint
when this happens. Fix it in the Health app: Profile → Apps → Onigiri.

**Onigiri says my food library was reset.**
If the library's file can't be opened at all — a rare disk fault —
Onigiri sets the damaged file aside and starts a fresh, empty library
rather than refusing to launch. Your logs are untouched: they live in
Apple Health. If you have a backup, restore it from Settings → Data →
Import.

**A barcode isn't found.**
Open Food Facts is community-built; niche products may be missing.
Photograph the nutrition label instead (or, with Apple Intelligence,
the food itself) — or add the food by hand and scan the barcode into
it, and it'll match forever after.

**Photographing food does nothing.**
That needs Apple Intelligence — on in iOS Settings → Apple Intelligence
& Siri (supported iPhones only, model finished downloading) and picked
as Onigiri's engine (Settings → AI). Without it, barcode, label, and
menu scanning work exactly as before.

**Onigiri isn't in my share sheet.**
Scroll to the end of the app row and tap **Edit Actions** to pin it. It
offers itself for pages, PDFs, links, and images; hand it something it
can't read and it says so rather than pretending.

**I refined an estimate and nothing changed.**
The model declined, or its answer failed Onigiri's plausibility check —
either way the estimate you had is kept rather than replaced with
nothing, and the screen says the refine didn't land. Try a plainer note,
or just edit the numbers on the form.

**Why does Goal say 2,000 and Today say 1,500?**
They answer different questions. Goal is what an *average* day allows;
Today follows the energy this day has actually burned, which starts near
your resting burn and grows as you move. See
[Two budgets, and why they differ](#two-budgets-and-why-they-differ).

**Do I need an account?** No. There's nothing to sign up for, and no
way for anyone — including the developer — to see your data.

**Is this medical advice?** No. Budgets and projections are
informational estimates computed from your own numbers. Consult a
professional before making significant dietary changes.

---

[Privacy Policy](https://ecliptik.github.io/onigiri/privacy/) · [Source](https://github.com/ecliptik/onigiri) · [Home](https://ecliptik.github.io/onigiri/)
