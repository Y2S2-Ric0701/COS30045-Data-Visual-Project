# Changes on `rick-UI-minor-fix`: phone layout fixes and data source correction

This file lists what changed in this round, why, and where the code is. The main goal was to make
the site work on a small phone screen (tested at 454 × 784). It also fixes the BITRE data source,
which pointed to a dataset the site does not use.

Everything was checked in headless Chrome at 454 × 784 on all six pages: no text runs past a chart
or off the screen, nothing scrolls sideways, and no script errors appear.

---

## 1. "The story in one chart" on phones (Overview page)

**Problem:** On phones the chart is pinned at the top and the question cards scroll past it. The
cards scrolled *over* the chart, so they covered the bars while you were reading them. Touch
scrolling also ran freely past the questions; there was no stop at each one as there is with a
mouse wheel on desktop.

**Changes**
- **Cards slide under the chart, not over it.** On phones the chart is drawn in front of the cards.
  Each card is read in the space below the chart, then slides behind it. A strip in the page's
  background colour fills the gap between the nav bar and the chart, so cards don't show through
  it. (`src/css/story.css`, the `max-width: 860px` block)
- **Shorter chart on phones**, so there is room to read below it: bar rows went from 30px to 25px.
  On short screens (height 820px or less), the source line under the chart is hidden and the card
  text is slightly smaller (15.5px). (`src/js/scrolly.js`, `src/css/story.css`)
- **One swipe = one question, like desktop.** While the chart is pinned, a swipe moves exactly one
  question and the new card glides to the middle of the space below the chart. A fast flick into
  the section stops on Q1 (or, coming back up, on Q5). Above Q1 and below Q5 the page scrolls
  normally. (`watchTouch()` in `src/js/scrolly.js`)
- **Cards are centred.** On phones a card rests in the middle of the space below the chart. On
  desktop it rests in the middle of the screen, as before. The question also changes at that same
  point. Before, phones used a fixed line 74% of the way down the screen. (`midY()` in
  `src/js/scrolly.js`)
- The wheel and touch code now share the same helpers (`midY`, `offsets`, `glideTo`, `holds`), and
  the wheel also works in a narrow desktop window.

## 2. Charts on phones

Most of these are in the shared `RankedBarChart` (`src/js/vis-story-charts.js`), so they apply to
every figure that uses it: 1.2, 1.3, 2.3, 3.x, 4.x and 5.x.

- **Fig 1.2: reference labels went off the screen.** "All patients together: 65% men" ran past the
  right edge. On phones, a reference label that would run off the edge now flips to the other side
  of its dashed line. If it would then overlap another label, it moves up a row, and its dashed line
  extends up to meet it. The chart's top margin grows to make room.
- **Fig 2.3: rows looked squashed.** Each name sat right on top of its bar. Phone rows are now taller
  (56px → 62px), with a clear gap between the name and the bar.
- **Fig 2.3: names crossed the zero line.** "Ute or van occupants" and "Other or not recorded" ran
  through the solid zero line. On phones, the chart now measures the longest name and moves the
  zero line to its right. It does this by widening the negative side of the same scale (the axis
  now runs −40% to +60%), not by using a separate scale for each side. So bar lengths still compare
  fairly on both sides of zero. Desktop is unchanged.
- **Lines no longer cross text.** Bar names and values are drawn on their own layer, above the zero
  and reference lines (`labelLayer()`), and the outline around them in the card's background colour
  went from 3–3.5px to 5px (`src/css/visualisations.css`). In Fig 1.2 the 50% and 65% dashed lines
  no longer cut through "94% men" and similar values. Clicks still pass through to the bars.
- **Fig 5.1: long axis title.** "Deaths in hospital for every 1,000 patients admitted, 2011–2019"
  now wraps onto two lines. Any long axis title wraps this way (`wrapText()`), and the chart gets
  taller to fit.
- **Axis numbers at the edges.** The first and last axis numbers ("0%", "100%", "12k", "+60%", "50%")
  were cut off by a few pixels. On phones they are now pinned inside the chart (`pinEdgeTicks()`,
  also used by the paired bar chart in Q5).
- **Fig 4.x heatmap.** The last slanted column heading, "Truck/bus", was cut off. The phone right
  margin went from 6px to 20px. (`src/js/charts-characteristics.js`)

## 3. Data source correction

**Problem:** The footer and README listed BITRE's *Road Deaths Australia* annual summaries. That
is a separate police-reported deaths dataset, and no chart on the site uses it.

**Checked:** All the site's data comes from two files in `analysis/dataset/`:
`hospitalisation_injury_publication_sep2023.xlsx` and
`state-and-territory-hospitalisation-injury-publication-2023.xlsx`. Both were published by the
Department of Infrastructure (BITRE's department), as the files' metadata shows. They were built
from AIHW's National Hospital Morbidity Database, according to the data dictionary. They come from
BITRE's **Hospitalised Injury** publication, which lists all four files in `analysis/dataset/`.

**Changes**
- The BITRE entry now reads *Hospitalised Injury* (September 2023 release: national and state and
  territory series, 2011–2021, from AIHW hospital data), linking to
  <https://www.bitre.gov.au/publications/ongoing/hospitalised-injury>.
- Updated in all three places: the Overview footer (`src/index.html`), the footer built for the
  other pages (`src/js/layout.js`), and `README.md`.
- The AIHW entry is unchanged: it is still the original source of the hospital data.

## 4. Fixes from the full browser test (2026-12-03)

We tested all six pages at desktop (1440 and 1920 wide) and phone (390 and 360 wide) sizes. On
each page we stepped through 36 filter changes: every road user, each with all years, 2020–2021 and
2019, plus single years and year ranges. After each change a script checked for overlapping or
cut-off chart text, sideways scrolling, "NaN" or "undefined" in the text, and script errors. We
checked by eye that each problem was real before fixing it.

- **Old labels left on empty charts.** When the years had no death data (2020–2021), the bar charts
  cleared their bars but not their labels. The old numbers (and, on phones, the road-user names)
  floated over the "No death records" message and spilled onto the text below the chart. This
  affected Fig 5.1, Fig 5.2, Fig 4.3, Fig 3.2 and Fig 2.3. The empty chart now clears its
  label layer too. (`renderVis()` in `RankedBarChart`, `src/js/vis-story-charts.js`)
- **Axis numbers ran together on phones.** Fig 2.3's axis read "−60%−40% … +40%+60%" at 390 and 360
  wide. Pinning the end numbers inside the chart pushed them onto their neighbours. Now a middle
  number that would touch another is hidden. The end numbers always stay, so the full range is
  still shown, and the gridlines stay too. The widths are measured again once the web font has
  loaded, because the fallback font is narrower. (`pinEdgeTicks()` and `hideCrowdedTicks()`; this
  also covers the paired bar chart in Q5)
- **Tapping a line chart on a phone did nothing.** Fig 2.2 (road users) and Fig 3.3 (states) only
  reacted to the pointer moving, which a tap never does. Now:
  - one tap shows that year's values, with the guide line and dot;
  - in Fig 2.2, tapping the same line again follows it on every page (the tooltip says "tap again
    to follow this line"). Before, one tap would have changed the filter for the whole site;
  - tapping anywhere outside the chart hides the values.

  A mouse works as before: hover to read, one click to follow. (`TrendLinesChart`)
- **The year label during Play was hard to read.** In Fig 2.2 the year (e.g. "2014") sat on top of
  the three bottom lines. It now has the same background-coloured outline as the other chart labels,
  so lines don't show through the digits. (`.year-band-label` in `src/css/visualisations.css`)
- **"Live on Vercel" link removed** from the footer: the site is already hosted there, so the link
  only pointed back to itself. Removed from the Overview footer (`src/index.html`), the footer built
  for the other pages (`src/js/layout.js`), and its now-unused styles (`src/css/base.css`,
  `src/css/story.css`). The Vercel link in `README.md` stays, because people reading the code need it.
- **Footer bottom line spread across the full width.** Without the link, the © line sat alone on
  the left. On wide screens it now runs edge to edge under the divider: © on the left, the campus on
  the right, and "COS30045 Data Visualisation" in the middle on the question pages. The bullet dots
  are hidden there, because the gaps already separate the items. On phones (860px wide or less) the
  line wraps and keeps its dots, as before. (`.footer-meta` in `src/css/base.css`)
- **"The story in one chart" covered its own intro on phones, and showed a box in dark mode.** On
  the Overview, the chart card drew a solid strip above itself to hide the question cards passing
  between the nav bar and the pinned chart. The strip had two problems. It was there before the
  chart pinned, so it covered the line "Scroll on. The same eight bars…" under the heading. And in
  dark mode the page background is a gradient, so the flat strip showed up as a box above the chart.
  The strip is gone. Instead, while the chart is pinned on a phone, any part of a question card
  that rises above the chart's top edge is cut off (`watchCardClip()` in `src/js/scrolly.js`), so
  the gap shows the page background in both themes. Checked at 390 wide in light and dark mode: no
  box above the chart, the intro is fully visible, and a card scrolled into the gap stays hidden.
  Desktop is unchanged: the cut only applies at 860px wide or less.
- **Chart and question card spread evenly on phones.** The chart used to pin right under the nav,
  with the card in the middle of the space below it, so there was no gap above the chart and a big
  empty gap at the bottom. Now the chart sits lower, so the space above the chart, between the chart
  and the card, and below the card is about the same. The position is worked out in CSS from the
  screen height and the heights `src/js/scrolly.js` measures: the chart card, and the question cards'
  average and tallest heights. It is based on the average card, but never so low that the tallest
  card (Q5) gets less than 12px above and below it. The screen height used is `100svh` (with the
  address bar showing), so the chart doesn't move while the bar slides away. On phones the chart
  title now always has room for two lines. Q5's title wraps, and before this the chart grew at Q5
  and covered the top of its card. Measured at 390 × 844: gaps of 44px above the chart, 52–78px
  around Q1–Q4, and 12px around Q5's long card. At 430 × 932: 85px, 75–102px, and 48px.
- **Long question cards on short phones.** On a short screen (360 × 640, or an iPhone SE in
  Safari), some cards are taller than the space below the pinned chart. Before, the card was
  centred anyway, so its first line hid under the chart and its link was cut off at the bottom.
  Now a card that doesn't fit gets two stops instead of one. The first swipe shows its top, just
  under the chart. The next swipe shows the rest, ending just above the bottom of the screen. Then
  the next question comes. A card that fits still has one stop in the middle, as before.
  (`offsets()` in `src/js/scrolly.js`, which the swipe and wheel code step through)
  Checked with simulated swipes: at 360 × 640, Q3 and Q5 now have two stops each, and Q1, Q2 and Q4
  one. At 375 × 553 every card has two stops. At 390 × 844 and 430 × 932 every card fits, so the
  stops are the same as before.

**Checked after the fixes** (headless Chrome, all six pages at 1440, 390 and 360 wide, 70 checks):
no chart text overlaps or is cut off for any filter, no script errors, the footer has no Vercel
link, one mouse click still follows a line on desktop, and on phones one tap reads the values and a
second tap follows the line. The fix for the old labels was also checked in a normal Chrome window.

**Checked and fine (no change):** map click and tap to zoom, the filter bar (road user, year slider,
Play, Reset, copy link), "View as table" on every figure, the light/dark switch (it keeps your place
on the page), every link and image. The labels in the Overview's scrolling chart overlap for a moment
while the bars re-sort, then settle cleanly. That is the animation, not a bug.

---

## Still to check

- **A real phone, especially an iPhone.** The swipe stops were tested with simulated touch events
  in Chrome. iOS Safari handles momentum scrolling differently.
- **The BITRE link.** It was confirmed through search results, but the BITRE site timed out when
  we tried to open it, so click it once before submitting.
- **Fig 1.2 on phones.** The two reference labels are stacked close together. If that looks busy,
  the phone version could say "All patients: 65% men".
- **Line-chart taps on a real phone.** The tap-to-read and tap-again-to-follow behaviour in Fig 2.2
  and Fig 3.3 was tested with simulated touch in Chrome. Try it once on an iPhone and an Android phone.
- **Short phones on a real device.** The two-stop cards were tested with simulated swipes. Try
  the Overview once on a small phone (iPhone SE or similar) to check it feels right.
- **Phones turned sideways.** In landscape the screen is shorter than the pinned chart, so the
  story section doesn't work well. This was already the case and was not changed here.
- **Missing `favicon.ico`.** Every page asks for it and gets a "not found" error in the console. It is
  harmless, but adding a small icon would stop the error.
