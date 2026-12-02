# Circadian Shift

A jet-lag planner. Input: flights + usual sleep hours. Output: a day-by-day
schedule of light, darkness, sleep, melatonin and caffeine that walks the
body clock onto destination time, exported to `.ics` and as a color-coded
picture.

Single static page, no backend, no dependencies, no build step beyond
`build.py`. Trip state lives in `localStorage`.

## Layout

- `app-body.html` — **the source of truth.** Everything lives here: styles,
  markup, engine. It is published as an artifact body (no `<html>`/`<head>`
  wrapper) and is also the input to the build script.
- `build.py` — wraps `app-body.html` into a standalone `index.html` with a
  head, charset, manifest link and service-worker registration. Run after
  every edit to `app-body.html`.
- `index.html` — **generated. Never edit directly.**
- `sw.js`, `manifest.webmanifest`, `icon*` — PWA shell for GitHub Pages.

Script sections in `app-body.html` are numbered in comments: 1 airports,
2 timezone math, 3 the engine (`buildPlan`), 4 current-state lookup,
5 state/storage, 6 render, 7 ICS, 7b the plan picture, 8 trip form, 9 wiring.

## The science, in short

Everything is anchored to **CBTmin**, the core body temperature minimum,
taken as habitual wake minus 3 h (per the Trip page's cited source and
its underlying PRC studies — not the commonly-quoted "minus 2 h" rule of
thumb). The light phase response curve pivots there:

| Light lands | Effect | Use when flying |
|---|---|---|
| after CBTmin | **advance** (clock earlier) | east |
| before CBTmin | **delay** (clock later) | west |

Melatonin's curve runs ~12 h out of phase with light's, so evening melatonin
advances. It is scheduled for eastward trips only; westward would need morning
melatonin, which just makes you sleepy when you need to be awake. Dose is
0.5 mg, taken 10 h before CBTmin. This is a primary-source number, not a
citation once removed: Revell, Burgess, Gazda, Smith, Fogg & Eastman,
"Advancing human circadian rhythms with afternoon melatonin and morning
intermittent bright light" (*J Clin Endocrinol Metab* 2006;91(1):54-9) gave
0.5 mg "5 h before baseline bedtime," advanced 1 h/day with the rest of the
schedule exactly like `cbt` is — which for a normal night's sleep is
`cbt-10*HOUR`, the same figure Burgess's book chapter cites this study for.

That 2006 trial is also where the dose choice comes from: 0.5 mg and 3.0 mg
produced statistically indistinguishable phase advances (2.5 h vs 2.6 h,
p=0.79) when each was given at its own correct time (3.0 mg was dosed 7 h
before bedtime, not 5 — Burgess, Revell, Molina & Eastman, "Human phase
response curves to three days of daily melatonin: 0.5 mg versus 3.0 mg,"
*J Clin Endocrinol Metab* 2010;95(7):3325-31, independently confirmed that
higher doses need *earlier*, not later/closer-to-bed, timing). But the
3.0 mg group in the 2006 trial "had slightly longer sleep latencies... and
correspondingly poorer sleep efficiencies," which is why its authors
recommended the lower dose: same phase-shifting benefit, worse sleep, no
reason to take more. This caveat lives in the Trip page's tips list (not
repeated per melatonin event) since it's exactly the kind of assumption a
user would otherwise carry over incorrectly if they took a different dose.

Rates: well-regulated (this app's only pace) advance 1.5 h/day, delay
2.0 h/day; unregulated advance 1.0 h/day, delay 1.5 h/day — Burgess's own
numbers (2011, Ch. 16), not the 2.5 h/day delay this file used to carry.
Advances are capped at 1.5 deliberately — past that the schedule outruns
the clock and morning light starts landing *before* CBTmin, where it
delays instead.

## Rules that are not obvious

- **No livability floor.** How early the user is willing to wake before
  departure is their call, not the page's — there used to be a `cfg.floor`
  cap on this and it was removed deliberately. The only cap left is the
  calendar: extra prep days buy smaller nightly steps, not a bigger total
  shift.
- **Prep nights use a flat 1 h/day — never the safety ceiling.** This is
  the one place the engine follows a cited source's actual numbers rather
  than an inference: Burgess, "Using Bright Light and Melatonin to Reduce
  Jet Lag" (2011, *Behavioral Treatments for Sleep Disorders*, Ch. 16 —
  the source already named on the Trip page), states plainly that an
  eastward traveler should "shift your habitual bed and wake times 1 hour
  earlier per day" and a westward one "1 hour later per day," and her
  Figure 16.2 example uses a **3-day** preflight shift. `prep` is 3, not
  4. `prepRate` is a flat `1` in both directions, not derived from `rate`
  — three earlier designs (a ramp, a flat rate at 2/3 of the safety
  ceiling, and a night-one-is-baseline variant) were tried and walked
  back for being unmoored from the literature, not just for looking too
  aggressive. Eastman et al., "Advancing circadian rhythms before
  eastward flight" (*Sleep* 2005;28(1):33-44) is the study behind the
  book chapter's number: it directly compared 1 h/day against 2 h/day and
  found the faster pace bought only a slightly bigger phase advance while
  misaligning sleep, concluding 2 h/day "is not better... because it was
  too fast." `rate` (1.5 h/day advance, 2 h/day delay) is the *outer
  safety limit* for later nights, never the prep-night target.
  `prepCum(n) = prepRate * n` is a flat per-night increment from night one
  — no ramp, no baseline night. `maxPre` is `prepCum(prep)`, capped by
  `total`; the remainder falls to the flight and the nights after landing.
- **Home time zone is derived, not asked for.** `homeTz` in `buildPlan` is
  `legs[0].fromTz` — wherever the earliest-departing leg leaves from —
  computed after `legs` is sorted by departure time. There is no home-zone
  field in the Trip form any more; the departure airport already answers
  the question, and asking twice invited the two to disagree.
- **Sleep the flight, but only if it lands you in the morning.** A long leg
  arriving 03:00–12:00 local is slept end to end (take-off + 20 min to landing
  − 2 h) and yields most of the shift. A westbound leg landing in the evening
  must NOT be slept; it gets one in-flight sleep block over the body's
  night instead (labelled that, not "nap" — at up to 4.5 h it's long
  enough that "nap" undersold it).
- **Westbound is not a mirror of eastbound.** The landing night aims straight
  at the destination's own bedtime; sleep pressure from a stretched travel day
  carries it. Evening light stops 90 min before bed (later light delays sleep
  onset). The stretch after that used to get its own "Wind down" event
  (`hyg: true`, excluded from the PRC assertions below for exactly this
  reason) — removed rather than relabelled, on direct feedback that an
  event with no science behind it, named and colored like the ones that
  do have science behind them, read as more significant than it was. The
  advance-direction "Block light" slot is unaffected: that one *is* phase
  work, so it stays. `darkLead` (the lead time before bed that event
  spans) is advance-only now too.
- **The landing night's jump is capped at 4 h, not asserted in full.**
  Aiming straight at `landBed` used to mean that first post-arrival night
  could claim the entire remaining total in one step — on PHX→NRT (total
  8 h), three prep nights (3 h) were followed by a single night jumping
  straight to 8, calling the trip "fully shifted" the day after landing.
  Flagged directly: that is four times the 2 h/day delay rate this file
  treats as the outer safety ceiling everywhere else, and isn't a believable
  claim about the body's actual clock, only about the sleep schedule.
  Fixed on explicit request — cap the jump, and recover the difference by
  starting prep earlier instead, so more of the shift has genuinely
  happened, a night at a time, by the night before departure. `LAND_JUMP_CAP`
  (4 h) bounds the landing night's own step; `EXTRA_PREP_CAP` (2 nights)
  bounds how far prep can reach back to make that cap achievable — "one or
  two days earlier," not unbounded, since `prep` beyond the cited source's
  3 nights is itself already a departure from the literature. The extra
  days are only added when needed: `buildPlan` previews the landing
  night's raw (uncapped) target before deciding `preDays` — that target is
  invariant to `preDays` itself, since every extra prep night just pushes
  the anchor a day earlier and the matching cycle lands on the same
  calendar slot either way — then adds just enough nights (up to the cap)
  to keep the jump at or under 4 h. A short trip whose landing jump is
  already under 4 h (e.g. PHX→SYD, 2.33 h) gets no extra nights at all.
  Only touches the `landBed` mechanism (westbound landing on a non-morning
  arrival); the eastbound flight-sleep jump (`flightShift`) has the same
  shape of problem but was explicitly left out of this change's scope, and
  a route where the flight itself lands in the morning (`destMorning`
  below) uses that mechanism instead and skips this one entirely. On
  PHX→NRT this now reaches shift 1, 2, 3, 4 over four prep nights (`prep`
  extended from 3 to 4), then 8 on the landing night — a 4 h jump, at the
  cap, instead of 5.
- **A westbound flight slept end to end is still a delay day.** The
  post-wake "Block light" window and the pre-bedtime "Stay in the
  light"/"Bright light" windows are computed from two different anchors
  (wake, and the *next* night's bedtime) that are normally many hours
  apart — except on the flight-sleep cycle of a westbound trip landing in
  the morning, where they can end up close enough to collide. "Block
  light" is capped at the start of the afternoon window for exactly this
  reason; it has no real calibrated example to check against (the one
  westbound route in `calibration.md` lands in the evening and never
  takes this branch).
- **Light windows run a full 4 h past CBTmin, both directions.** Burgess:
  seek light "for at least the 4 hours after your Tmin" to advance, avoid
  light "for at least the 4 hours after your Tmin" to delay (a different
  clause from the one that governs seeking light before Tmin to delay).
  The advance branch's "Bright light" event spans `wake` to `wake+4*HOUR`
  (anchored to wake rather than cbt because the first 3 of those 4 hours
  fall before waking, where you can't act on them anyway; `wake = cbt+3h`
  makes this equivalent to `cbt` to `cbt+7h`, i.e. the mandated window plus
  3 more hours once you're actually up). The delay branch's post-wake
  "Block light" event, by contrast, must be anchored to `cbt` itself
  (`darkTo = cbt+4*HOUR`, not `darkFrom+4*HOUR`): most of that window also
  falls before waking (it's `cbt` to `cbt+4h = wake+1h`), but there is no
  wake-anchored restatement for this side the way there is for advance's
  morning light, so extending it to a fresh `wake+4h` — as this file did
  until it was caught and fixed — overshot the actual rule by 3 hours.
  The delay branch's own evening "Bright light" window (`nextBed-5.5h` to
  `nextBed-1.5h`) was already the right 4 h and needed no change.
- **Departure morning is set by the flight.** `DEF_LEAD = 5` h before take-off
  (time at the airport plus getting there and getting ready — not sleeping
  that close to a flight is a practicality rule, not a phase-science one).
  Guaranteed invariant: never asleep inside that window. If the user is up
  before CBTmin, light is blocked until CBTmin passes — switching the lights on
  at 02:00 is in the *delay* zone and undoes days of work.
- **The 2 h "go to bed early" allowance for a forced-wake night applies to
  both directions, not just advance.** It used to be advance-only
  (`earliestBed=dir==="advance"?C.bed-2*HOUR:C.bed`), on the theory that
  moving bed earlier while delaying would undo that night's shift. It
  doesn't: the evening "Bright light" window is a fixed span *relative to*
  `nextBed` (`nextBed-5.5h` to `nextBed-1.5h`), so moving bed earlier
  moves the window's clock time, not its length or its position relative
  to that night's own Tmin. Confirmed by running the full invariant suite
  against the change, not just by that reasoning. The asymmetry meant a
  delay-direction night forced short by an early flight (a real case: a
  westward-resolving trip — e.g. one that wraps, like PHX→NRT — with an
  8am-ish departure) could be compressed all the way down to the 2 h
  floor below, while an advance-direction trip in the identical bind
  would stop around 4 h. Confirmed by a real user flagging the resulting
  "2 h of sleep, then 11.5 h awake" schedule as implausible to actually
  follow, not just uncomfortable to read about.
- **Long way round.** For large eastward gaps, delaying can arrive sooner since
  delays shift ~2x faster. Checked automatically.
- **Once settled**, instructions stop after one consolidation night.

## Design intent

Decisions the owner made explicitly. Treat these as settled unless he reopens
them; several were arrived at by reversing an earlier choice.

- **The intro is the owner's voice, not boilerplate.** The Trip page opens
  with why he built this (an academic travelling on a tight schedule, no
  luxury of arriving days early), when he actually uses it (outbound, not
  the return leg — home is easier to re-entrain in), and three plain-language
  notes on how to use it (it's the consistency that works, not sleeping
  through "block light," and the calendar is the real mechanism, the picture
  just a glance). It closes with a one-line privacy note and, at the very
  bottom of the page, the actual sources the rules are drawn from
  (Eastman & Burgess, Rush University). This replaced an earlier, much
  thinner pitch line that was cut for being filler — the difference is
  substance, not just length.
- **The page is a generator, not a travel companion.** You build the plan once
  before the trip, export it, and close the tab. During the trip you live off
  calendar alerts. A web page cannot wake you at 04:00, and one you must
  remember to open is no use at 04:00 either. The live "now" line (`renderNow`,
  `stateAt`, the per-second `setInterval`) that used to sit at the top of Plan
  as a convenience is gone entirely now — not even a convenience earns a
  place if the page's whole premise is that you won't have it open. The
  day-by-day list still dims past events and marks the live one
  (`.ev.past`/`.ev.live`) for the times you do happen to have it open, which
  is enough of a nod to "now" without a whole line of the page and a running
  timer maintaining it.
- **Minimal, to a fault — but the owner's document style, not an app's.**
  Black on white, hairline rules, no cards, no shadows, no rounded corners.
  Prose was cut hard, twice now; prefer deleting a sentence to adding one.
  Type now deliberately matches the owner's own site (perreaultc.github.io),
  not just its font: body text at 16px/1.58 in `#222`, and section
  headings styled like that site's `h2` — sentence case, semibold, a
  `border-bottom` rule, no small tracked-out uppercase labels. The font
  stack is `Arial,Helvetica,sans-serif` for both `--mono` and `--sans`, no
  webfont loaded. That reverses an earlier choice (IBM Plex Mono via
  Google Fonts at ~13.5px, all-caps tracked labels for headings, "an
  emacs-using computer scientist's little open-source project"); the
  downloadable picture still needs *a* monospace font for its character
  grid, so its canvas text asks for `ui-monospace, monospace` — whatever
  the system provides, not a specific loaded one.
- **One page, not three.** Plan and Export used to be separate tabs; Export
  is gone and its cards now render inside Plan, in this order: the demo
  banner, **Strategy**, **Calendar export**, the picture, then the
  day-by-day list. Pressing Build lands there directly. Nav is just
  `trip` / `plan` now. The "One more step" nudge card that used to point at
  the separate Export tab is gone too — with the calendar-export card
  always inline, a second card asking the reader to go export their
  calendar read as two competing prompts for the same action.
- **No separate legend.** It used to be its own card, below everything
  else, translating color dots back into event names. The picture now
  draws its own legend directly into the image (see "Solid color bars,
  not ASCII" below), so a second, separate legend for the same colors
  was explaining something already explained.
- **Times and a heading, not a paragraph, per event — except the flight.**
  The day-by-day list used to carry a description under every event
  heading ("Get outside. Indoors, a 10,000 lux box."). Dropped from the
  on-screen row for everything except `k==="flight"` — the heading plus
  start/end times already say what to do for a light or sleep window, but
  "PHX -> NRT" plus a time range doesn't say whether to sleep through it
  or stay awake, which is the single most-needed instruction on the page.
  Confirmed by real user confusion, not a guess: a 14h50m westbound leg
  read as an unexplained gap in the schedule until the flight event's own
  `e.d` (duration, timezone-switch reminder, stay-awake-or-you'll-sleep-
  through-most-of-this) was surfaced on screen for that one kind. `e.d` is
  still untouched in the data model for every kind and still the `.ics`
  alarm body (`buildIcs`).
  "Stay awake through this leg" was itself wrong on a long-haul leg that
  also gets the in-flight sleep block below (8h+, not slept through):
  the flight said stay awake while a sibling event said sleep for 4.5 h
  in the middle of the same window, a direct contradiction confirmed by
  a real user reading it that way. `napLeg` (set when that sleep block is
  actually added) now picks "One sleep block is scheduled during this
  leg; otherwise stay awake." instead, only for the leg that earns it.
- **Every event that can cross a flight checks, and says so.** "Bright
  light" and "Block light" both call `overlapsFlight(start,end)` and add
  an "On board: ..." note when it's true; "Stay in the light" (`k:"light2"`,
  both directions) used to hardcode `note:null` instead, so the one event
  most likely to straddle boarding-to-after-landing on a long-haul leg was
  also the one that silently didn't say so. Same check now, matching its
  sibling events.
- **No "don't do this" events.** A `k:"mel"` point used to fire once on
  the first westbound night, headed "Melatonin: skip it." It was removed
  after direct feedback that an "action" telling you not to act reads as
  confusing, not informative — the absence of any melatonin entry on a
  westbound trip already says "nothing to do here" on its own, same as
  every other day that doesn't get a caffeine or nap event. Bonus fix:
  this event's heading started with "Melatonin," so it was quietly
  tripping `planRows`' mel-point detection (`e.h.indexOf("Melatonin")`)
  and making the picture's legend show a "Melatonin" swatch on westbound
  trips that never actually dose any.
- **Every heading is the instruction, not a label for one.** Prompted by
  the same feedback as above, generalized: a reader shouldn't have to
  infer the action from a noun phrase next to a time range. Renamed —
  `"Bright light"` to `"Get bright light"` (and the legend entry to
  match); `"Melatonin 0.5 mg"` to `"Take melatonin (0.5 mg)"`, which also
  let `planRows`' mel-point check drop back to a plain `e.k==="mel"` now
  that there's only one `mel` variant left to match; `"No night before
  this one"` (a statement) to `"Bank sleep before this flight"` (what to
  actually do); `"Fully shifted"` (a status) to `"Fully shifted, hold
  this schedule"`, keeping the milestone and adding the instruction
  rather than replacing one with the other, matching the comma-joined
  shape `"In-flight sleep, then stay awake"` already used. Left alone:
  `"Sleep"`, `"Block light"`, `"Stop caffeine"`, `"Keep the lights low"`,
  `"Stay in the light"` — already imperative verbs, nothing to fix. The
  flight heading itself (the route code) stays a label on purpose; the
  instruction for that event lives in its own on-screen `e.d` text (see
  "except the flight" above), not in the heading.
- **No settings that do not earn their place.** A standard/aggressive toggle,
  melatonin dose and timing dropdowns, a prep-days slider, an "earliest
  you'll wake" livability floor, and (most recently) an explicit home-time-zone
  field were all built and then removed. What survives: sleep hours, the
  flights. Everything else is fixed in `FIXED` / `DEF_LEAD`, or, for home
  time zone, derived from the flights themselves. Explanatory prose that
  didn't earn its place either: the iOS install note, the medical
  disclaimer, the "starts 4 days before departure" filler, and the live
  "X h before you fly ... Y nights to finish after you land" preview under
  the sleep-hours fields are all gone too. The front-page pitch line was
  also cut, then reinstated with real substance — the owner's own
  reasons for building this (see "The intro is the owner's voice, not
  boilerplate" below) — rather than restored as filler. The disclaimer's
  removal is the owner's own call, not a safety-review conclusion, so
  restore it without hesitation if this ever leaves personal use.
- **Solid color bars, not ASCII.** This reverses the original "Pure ASCII
  output" choice: the picture used to render the literal character grid
  (`planAscii`, one `S`/`*`/`#`/`~`/`m` per hour) as monospace text, which
  meant memorizing a legend to read a glance-able overview. `planAscii` and
  the character grid are gone entirely — no copyable text version exists any
  more, on-screen or otherwise. `planRows` (in `renderPlanImage`) now walks
  the same events but keeps each window's *exact* fractional start/end hour
  (`f0`/`f1`, not a character index) and draws it as a filled rectangle;
  `planColors` reads the actual `--c-*` custom properties the Plan page's
  own event rail uses (hardcoded fallback for the headless test harness,
  which has no real CSSOM), so the picture and the on-screen list can never
  show different colors for the same thing. Melatonin is a point marker
  (a dot) rather than a character. Every hour still gets a tick and a
  rotated label on the ruler — a photo has no phone-width limit to
  respect — and the canvas text is plain `Arial,Helvetica,sans-serif` now
  too, since nothing in a bar chart needs a monospace grid the way
  character art did. The calendar download stays the one styled as the
  primary action; the picture is the take-away, not the mechanism.
- **Flight is a thin stripe, not two triangles.** Take-off and landing
  used to be separate point markers (a rightward and a downward triangle)
  on the `points` layer. Confirmed unclear on direct feedback — a sideways
  triangle isn't a recognized symbol for "departs," and the two markers
  didn't show the flight's actual duration, just its endpoints. `"flight"`
  is now one more kind in `planRows`' bar-collecting loop (same clip-to-
  row-bounds logic as light/dark/sleep), drawn as a thin `FLIGHTH=8`px
  stripe across the top of the row instead of a full-height bar, so it
  overlays without hiding whatever light/dark/sleep is scheduled under it.
  The stripe's own edges already mark the exact take-off and landing
  instants, which is what the triangles were trying and failing to do
  more awkwardly. `--c-flight` also went from `#767676` to `#3a3a3a` —
  the original mid-gray nearly disappeared as a thin stripe against both
  the white page and the lighter bar colors; confirmed hard to see on
  direct feedback, not just a guess.
- **A flight (or anything else) that crosses the home/dest zone switch
  got drawn twice, once per row, not split once.** Two adjacent rows in
  different zones each compute their own midnight-to-midnight window via
  `dayBounds` independently, and those windows can genuinely overlap in
  absolute time — a Phoenix calendar day and the Tokyo calendar day that
  starts partway through it (in UTC) can share many hours, since the two
  zones' midnights don't line up. Any event spanning that shared stretch
  (a long connecting flight, confirmed on a real PHX-LAX-HND itinerary)
  got drawn in full on *both* rows instead of being clipped once at a
  shared boundary. Fixed at the real seam: `plan.switchTs` is the exact
  instant every event's own `zoneAt()` already switches home/dest on, so
  wherever two adjacent rows' `tz` differ, the earlier row's `b` and the
  later row's `a` both snap to `switchTs` instead of their independently-
  computed midnights. Same-zone row boundaries (every other transition)
  were never the problem and are untouched. This broke the row's own date
  label in turn: it reads `r.a+12*HOUR` assuming `a` is always a clean
  midnight, which stopped holding the moment `a` could be an afternoon
  `switchTs` instead — adding 12h to an already-afternoon start overshot
  into the next calendar day, surfacing as two consecutive rows both
  labelled e.g. "Sun 6". Fixed by keeping `labelA` as the original,
  unclamped midnight specifically for the label computation, separate
  from the `a`/`b` the bar-clipping logic actually uses.
- **A continuation arrow at a row edge when a flight bar is still
  mid-flight there.** `planRows` tags a flight bar's `contL`/`contR` when
  its real start/end fell outside the row (clipped, i.e. still going),
  and `renderPlanImage` draws a small triangle past that edge instead of
  a flat cut end — a flat edge at the right side of a row reads as
  "stopped here," and a flight stopping at every page's midnight isn't
  what's happening. Only drawn for `flight`; every other bar kind already
  reads fine wrapping past midnight the way an overnight sleep block
  intuitively does, and arrows on all of them would be noise, not signal.
- **Rows run noon to noon now, not midnight to midnight.** A normal
  night's sleep (22:00-06:00, say) used to be split in half at the row
  boundary -- a sliver on the bed-night's row from bedtime to midnight, a
  second sliver on the next row from midnight to wake -- which read as a
  gap or a missing night on direct feedback: a real itinerary's Wednesday
  sleep looked cut off at the row's edge with nothing to explain why.
  `dayBounds` now returns `[noon, noon+24h)` instead of `[midnight,
  midnight+24h)`; the window containing a timestamp is named for
  whichever calendar day its own noon falls on (a timestamp before that
  day's noon belongs to the *previous* day's noon-to-noon window
  instead). A full night's sleep never straddles noon, so it now sits
  wholly inside one row. The `switchTs` clamp described above (two
  adjacent different-tz rows meeting at the exact zone-switch instant,
  not their own independently-computed boundary) is unchanged in
  principle, just operating on noon-aligned windows instead of
  midnight-aligned ones. Two consequences, both caught by direct
  comparison against the itinerary that exposed the original gap, not
  assumed:
  - `planRows`' row-grouping key used to be the plain (midnight-based)
    `dayKey`, which now disagrees with the (noon-based) window
    `dayBounds` computes -- two events on either side of a midnight that
    both belong to the *same* noon-to-noon window could get grouped under
    different `dayKey`s, producing two rows with identical bounds and
    content, confirmed on this same itinerary before the fix. Fixed by
    deriving the grouping key directly from each event's own `dayBounds`
    result (`e.tz+"|"+a`) instead of a separately-computed date string, so
    the key and the window can never disagree.
  - The hour ruler's tick labels, which used to read 0-23 left to right
    matching a midnight-anchored row exactly, now read `(h+12)%24` --
    12...23, 0...11 -- since position 0 in a noon-anchored row is noon,
    not midnight.
  A side effect, not a goal: the old midnight scheme could produce a
  degenerate row roughly an hour wide when a zone switch landed just
  after that row's own midnight (a Phoenix-tagged day that was almost
  entirely in Tokyo time by the time anyone was awake), stretched to fill
  the same 24-unit ruler width as a real 24-hour row -- visually implying
  a whole day out of a single hour. That row no longer exists under the
  noon scheme: the same events land inside the previous day's row
  instead, where they chronologically belong.
- **A labeled dashed guideline marks midnight at the center of every
  row.** Once rows run noon to noon, the date a reader actually looks
  for -- midnight, where one calendar day becomes the next -- sits in the
  middle of each row instead of at its edge. The ruler's own "0" tick
  already marks the spot, but one digit among 24 is easy to miss,
  confirmed on direct feedback asking for "a clear marker." A one-time
  "midnight" label above the ruler plus a dashed vertical guideline
  (`renderPlanImage`, drawn after every row so it sits on top of the
  bars, spanning from the top of the first row to the bottom of the last)
  makes the center read as a boundary at a glance instead of just another
  tick.
- **Every row names both calendar days it spans, not just the one it's
  keyed on.** A noon-to-noon row is labelled for the day its own noon
  falls in — the left half, before the midnight guideline — but the right
  half, after that line, is already the next calendar day, which wasn't
  obvious from one bold label sitting at the row's left edge. Confirmed
  genuinely ambiguous on direct feedback: "with midnight in the middle,
  it's not clear which side of the midnight line the day in that row
  corresponds to." `planRows` now also computes `label2` (`labelA+24*HOUR`,
  same weekday+date formatting as `label`), and `renderPlanImage` draws it
  smaller and muted directly under the main label — e.g. "Fri 30" in bold,
  "→ Sat 31" in gray underneath — so every row answers the question
  without needing a second guideline or a key.
- **A chart color per kind that's actually easy to tell apart, picked by
  hue, not just by looking different in isolation.** The old set (Light
  `#a8690c`, Block light `#4a3f8f`, Sleep `#1f5a80`) put Block light and
  Sleep only 45° apart in hue, both fairly desaturated and dark —
  confirmed read as "both just blue-ish" on direct feedback, not a
  guess. Chosen for hue separation first: Light (amber, ~37°), Block
  light (violet, ~271°, also more saturated so it doesn't fall back
  toward blue), Sleep (blue, ~201°), Melatonin (rose, ~337°), Flight
  (neutral gray). A second pass darkened every one of these for contrast
  against the white page, again on direct feedback rather than a guess:
  Light `#8a5c0f`, Block light `#5c2b94`, Sleep `#0f4c73`, Melatonin
  `#8f2d52`, Flight unchanged at `#3a3a3a` (already dark enough).
- **That background-contrast pass made the colors harder to tell apart
  from *each other*, which is a separate axis WCAG actually names
  (1.4.11, non-text contrast) and the one direct feedback called out next:
  "contrast between colors, not just between colors and background."
  The bug: darkening every color to read well against white pulled all
  five into a narrow relative-luminance band (0.024-0.131 on the 0-1
  WCAG scale), so contrast *between* them collapsed even though their
  hues were still 45 deg+ apart -- Block light vs Sleep was computed at
  1.03:1 and Light vs Melatonin at 1.36:1, both essentially
  indistinguishable by lightness alone (hue was doing all the work, which
  fails exactly the viewers -- low vision, some color-vision deficiency,
  grayscale printing -- this kind of check exists for). Fix: stop
  optimizing luminance against white as the only target and instead give
  each color its own deliberately different luminance *tier*, spread
  across the usable range, on top of the existing hue separation --
  lightness becomes a second independent channel instead of a side effect
  of "make it dark enough." Current values, by luminance low to high:
  Flight `#242424` (L=0.018), Sleep `#104071` (L=0.050), Block light
  `#7c38c1` (L=0.110), Melatonin `#d04478` (L=0.189), Light `#bc830f`
  (L=0.270), Light2 `#e7a523` (L=0.440, a lighter tint of Light by
  design -- see "Get bright light"/"Stay in the light" below). Pairwise
  contrast is still mathematically capped for 5-6 simultaneously-legible
  colors on white (demanding literal 3:1 between every pair is impossible
  past 3-4 colors without exceeding white itself), but the worst pair is
  now 1.34:1 (down from several pairs near 1.0) and most pairs clear
  2:1-7:1; Light still clears 3:1 against white (2.98:1) on its own.
  Adjacent-luminance pairs were also placed at maximally different hues
  (e.g. Sleep/blue next to Block light/violet, not next to Melatonin/rose)
  so the hue cue and the luminance cue don't go weak on the same pair at
  once.
- **Light is a true sun-yellow now, not an amber/ochre.** Direct request:
  "make the color of light more sun-yellow." The previous `#bc830f`
  (H≈40°, S≈85%) was constrained to a specific luminance *tier* (L=0.270,
  see above) for pairwise contrast, and the same hue at that luminance
  reads as brown/amber, not yellow — pure yellow only looks like itself at
  much higher lightness than that tier allows, which is the real tension
  here: a convincingly "sunny" yellow and a dark-enough-for-contrast yellow
  pull in opposite directions. Tried holding the luminance tier fixed and
  only shifting hue to ~50° first (`#a78c04`) — this kept every contrast
  number identical but rendered as olive/khaki, not sun-yellow, so it
  missed the actual request even though it satisfied the math. Settled on
  `#d9a404` (H≈45°, S≈96%, L=0.413) instead, letting luminance rise to get
  genuine warmth and brightness: contrast against white drops from 3.28:1
  to 2.27:1 (no longer clearing the 3:1 non-text WCAG target the previous
  palette pass hit), but contrast against every *other* bar color actually
  improves (e.g. vs Melatonin 1.34:1 -> 1.94:1, vs Block light 2.00:1 ->
  2.90:1), since Light is now the lightest, not a mid-tier color. This is
  a deliberate trade of background-contrast for both genuine sun-yellow
  hue and better separation from its neighbors, not an oversight — if
  the white-background contrast matters more later, that is the number to
  revisit. `--c-light2` moved the same direction, same hue/saturation, at
  a correspondingly lighter tint: `#fbd150` (was `#e7a523`).
- **In-flight sleep has no color of its own at all now — it's just
  Sleep.** It used to be a third, lighter blue (`--c-nap`) paired with
  Sleep's hue, which seemed like a reasonable "same activity, shorter
  variant" pairing at the time, same logic as `light`/`light2`. Confirmed
  wrong on direct feedback: unlike `light`/`light2` (two different
  instructions, distinguished by text, that happen to share a color in
  the chart only), in-flight sleep and sleep aren't being asked to share
  anything they weren't already — they're the same instruction. `--c-nap`
  is gone; `COLOR.nap` (the list's rail color) and the picture's bar-fill
  both point straight at `--c-sleep` / `COL.sleep`, and the picture has
  no separate "In-flight sleep" legend entry to go with it.
- **"Get bright light" and "Stay in the light" share one color and one
  legend entry in the picture, not two.** They stay two different
  instructions in the day-by-day list, with different text explaining the
  difference (the core 4 h window vs. the longer, softer tail) — but
  that distinction doesn't survive translation to a glance-able chart
  with no text, and having it cost a second, similarly-colored swatch
  was flagged as "too many colors" on direct feedback. They're adjacent,
  contiguous windows (`light2` always ends exactly where `light` begins,
  or vice versa), so merging their chart color draws them as one
  continuous bar rather than introducing a visible seam. The underlying
  event data and the Plan page's own two-tone list are unchanged — only
  `renderPlanImage`'s bar-fill and `legendItems` collapse the two.
- **The picture's title is just the route.** It used to be
  `"PHX -> LHR   advance 8 h at 1.5 h/day"` with a date-range subtitle below
  it (`fmtDate` of the first and last row). Both are gone: the direction,
  total, and rate are already the Strategy card's job in prose, and the
  picture repeating them as a second, terser restatement wasn't adding
  information, just a second place to keep in sync. `L0.from+" to "+LN.to`
  is the whole title now; `fmtDate` was deleted as dead code once nothing
  else called it.
- **The legend only lists what's actually drawn.** `legendItems` used to be
  a fixed list regardless of the plan; a westbound trip with no melatonin,
  or an eastbound one with no in-flight sleep block, still got a swatch
  for it. It's now filtered against a `usedKinds` set built from that
  plan's own `bars` and `points`, so "In-flight sleep" only appears on the
  westbound trips that actually get one, and "Melatonin" only on the
  eastbound ones that do.
- **Plan has two named sections, not an implicit split.** "Overview" (the
  `imgCard`) and "Full breakdown" (`planList`) are real `<h2>`s now,
  matching Strategy and Calendar export instead of the picture and the
  day-by-day list just starting with no heading of their own.
- **Sleep is grouped under the day you went to bed, even past midnight.**
  A delay-direction prep night pushes bed *later* each night, so it can
  cross midnight (e.g. bed at 00:00) while every other event that
  evening is still correctly dated the day before. Grouping purely by
  `e.start`'s own calendar date (the general `dayKey` rule) then filed
  that night's sleep under the *following* day, which reads as "Wednesday
  night's sleep is missing" — confirmed by a real user looking for it
  under Wednesday and not finding it, on an itinerary where this actually
  happened. Fixed by keying `k==="sleep"` events on `e.start-12*HOUR`
  instead of `e.start` for this one grouping (in `renderPlan` only): a
  bedtime anywhere from midnight to noon now files under the previous
  day, while a daytime bedtime (sleeping a flight, a settled consolidation
  night) is nowhere near that boundary and is unaffected.
- **Hand-typed dates.** Native `datetime-local` / `time` pickers were removed
  as fiddly. Fields are plain text with forgiving parsers (`parseTime`,
  `parseWhen`) and canonical reformatting on blur.
- **`main` scrolls full width; only the text column is narrow.** `#app`
  used to cap the whole app at `max-width:640px`, which made `main` (the
  actual `overflow-y:auto` scroll container — `main.scrollTop=0` on tab
  switch depends on that) only 640px wide too. On any window wider than
  that, the empty margins either side were plain `body`, which doesn't
  scroll at all, so a visitor had to land the cursor inside that narrow
  column for the wheel or trackpad to do anything — confirmed confusing,
  not just theoretically so. `nav` and a new inner `.wrap` (around the
  `.pane` sections) each carry their own `max-width:640px;margin:0 auto`
  now instead; `main` itself spans the full viewport, so scrolling works
  anywhere on the page and only the reading column stays centered.
- Owner's own hours, used as defaults: **22:00 / 06:00**, Phoenix.

## Calibration

**Stale throughout.** The pre-flight formula and the CBTmin anchor have
both changed since these numbers were measured (see "Rules that are not
obvious" and "The science" above: `prep`, `prepRate`, and CBTmin =
wake − 3 h rather than − 2 h all moved), so even the flight night's exact
match no longer applies — CBTmin shifting by an hour shifts every
absolute time in the comparison. Needs a fresh comparison run before any
"validated" claim is reinstated.

Originally validated against real plans from a commercial jet-lag app for
PHX↔LHR, on that app's own inputs (23:00–07:00): the flight night matched
exactly and every other night was within 15 min; both plans ended on the
same calendar day in both directions. Full tables in `README.md`; the raw
screenshot transcriptions and the derivation are in `calibration.md`.

## Testing

```sh
npm test          # node --test, no dependencies
python3 build.py  # regenerate index.html
```

`test/harness.js` is a hand-rolled DOM stub. It deliberately returns `null`
for ids absent from the markup, because a permissive stub previously hid a
crash. It cannot render, lay out, or fire real events.

## Known gaps

1. ~~The page has never been visually verified.~~ Verified 2026-09-27: served
   locally and checked in a real browser at desktop and 375px widths. Layout,
   fonts, the trip/plan/export panes, and the canvas PNG export all render
   correctly. `npm test` (74 tests) also passes clean.
2. `.ics` alarms (`VALARM`) are honoured by Apple Calendar but inconsistently
   by Google Calendar, which may substitute its own default reminder.
3. The airport table holds ~330 codes; anything else falls back to a manual
   timezone picker.
4. Keep the file pure ASCII (`\uXXXX` escapes in JS, entities in markup) — a
   literal `→` previously rendered as mojibake.
