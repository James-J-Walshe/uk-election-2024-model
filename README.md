# UK General Election 2024 — Party Removal Model

An interactive what-if tool for the **UK Parliamentary general election of 4 July 2024**.
Pick a party to remove from the election, choose how their votes are shared out among the
remaining parties, and watch the House of Commons recompose live — including an interactive
hex map of all 650 constituencies.

## How to use

Double-click **`index.html`** (opens in any browser, fully offline — no server needed).

1. **Remove a party** from the dropdown.
2. Choose how to **reassign their votes**:
   - **Proportional** — split across the other parties *in each seat*, in line with the votes
     they already received there (the sensible default).
   - **Even** — split equally between every other party that stood in the seat.
   - **Custom** — you set the % of the removed party's voters that switch to each party
     (applied nationwide). Anything sent to a party that didn't stand in a given seat, or left
     over below 100%, is treated as staying home. If your sliders exceed 100% they are scaled
     down proportionally so no votes are ever invented.
3. Read off the new seat totals, the seats that change hands, and the updated map. Hover a
   hexagon for detail; click any seat (on the map or in the "seats that change hands" list) for
   the full candidate-level breakdown, actual vs modelled.

The bottom of the page is the **full 650-seat database**, searchable and sortable, with
download links.

## Files

| File | What it is |
|------|-----------|
| `index.html`   | The app (all logic + styling inline). |
| `data.js`      | The election data embedded for offline use (`window.ELECTION`). |
| `database.json`| The full structured database — meta, party palette, regions, and every seat with candidate-level votes. |
| `database.csv` | Flat spreadsheet: one row per seat, a column per party (plus MP, winner, region, electorate, turnout inputs). |

## Data & accuracy

- **Source:** the Open Innovations GE2024 dataset (`github.com/open-innovations/ge-2024`),
  compiled from Democracy Club and official returning-officer declarations.
- **Cross-checked** against the House of Commons Library briefing **CBP-10009**: the seat totals
  reproduce the official result exactly — Lab 411, Con 121, LD 72, SNP 9, SF 7, Ind 6,
  Reform 5, DUP 5, Green 4, PC 4, SDLP 2, Speaker 1, Alliance 1, TUV 1, UUP 1 = **650**;
  **28,791,880** votes cast.
- Every candidate is kept separate, so seats with several strong independents (e.g. Bradford West,
  Birmingham Hall Green & Moseley) show the true winner rather than a merged "Other".

## What the model is (and isn't)

It's a **first-past-the-post recount on the actual 2024 ballots**. It moves only the removed
party's votes and assumes everyone else voted exactly as they did. It is **not** a prediction:
in a real election without that party, turnout, tactical voting and the campaign would all move
together. Treat it as a transparent calculator for "where would these votes have to go, and what
would that do to the seat count", not a forecast.
