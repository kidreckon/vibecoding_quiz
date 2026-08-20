# NetSuite ERP Consultant Test Bank

An interactive, self-contained practice test for the NetSuite ERP Consultant
certification. Open `index.html` in any browser — no build step, no dependencies,
no network required.

## How it works

- **74 multiple-select questions** across the eight exam blueprint areas
- Pick every answer you believe is correct, then **Check answer**
- The graded result appears **immediately**: each choice is marked as correct-and-selected,
  correct-but-missed, or incorrectly selected, with a written explanation
- A **running tally** of correct and wrong tracks across the session
- Final results give an overall percentage, a **per-subject-area breakdown**, and a
  review of every question you missed
- **Retry missed** re-drills only the questions you got wrong

Grading requires the exact set of correct answers, matching how multiple-select
certification items are scored.

## Saved progress

Finished sessions are stored in your browser's `localStorage`, so history survives
reloads and closing the tab. The setup screen then shows:

- Cumulative stats — sessions, questions answered, all-time accuracy, best run
- **All-time accuracy per subject area**, sorted weakest first
- A list of recent sessions with dates and scores
- **Draw from** — restrict a new session to *questions you've missed before* or
  *questions you haven't seen yet*
- **Resume** — an unfinished session is offered back when you return

Storage is per-browser and per-device: it is never uploaded or shared, and it does
not sync between devices. **Clear history** wipes it. If a browser blocks local
storage (private windows, hardened settings), the app says so and still scores
normally within a run.

## Session options

| Option | Choices |
| --- | --- |
| Subject areas | Any combination of the eight blueprint domains |
| Question count | 10, 20, 40, or all available |
| Shuffle choices | On by default, so answer positions aren't memorized |
| Reveal how many to select | On by default; turn off for a harder "select all that apply" |

## Coverage

| Subject area | Questions |
| --- | --- |
| Record to Report | 13 |
| Order to Cash | 11 |
| Procure to Pay | 10 |
| Design to Build | 9 |
| Analytics | 9 |
| Platform | 9 |
| Data Security | 7 |
| Data Strategy | 6 |

## Keyboard

`1`–`6` toggle answer choices · `Enter` checks the answer, then advances

## Adding questions

Questions live in the `BANK` array in `index.html`:

```js
{
  d: "R2R",                       // domain key from the DOMAINS map
  q: "Question text",
  o: ["Option A", "Option B"],    // answer choices
  a: [0],                         // indices of the correct choices
  e: "Explanation shown after grading"
}
```

## Note

These are study aids written against the published exam blueprint — they are not
actual exam items. Use them alongside the official NetSuite Study Guide and Sample Test.
