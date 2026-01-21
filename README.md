# Taipei Startup Map + Warm Intro Graph (MVP)

This is a **dependency-free** proof-of-concept that demonstrates:

- A small dataset of **companies (Taipei offices)** + **people (founders/investors/operators)**.
- A relationship graph with edges like **worked_with**, **worked_at**, **founded**, **invested_in**.
- A **warm-intro path finder** (1+ degrees of separation) that answers:
  - “How does Karl know Max?”
  - “How does Karl know Christina?”
  - “How does Karl get to Company C?” (via people + companies)
- A “map” stub that plots offices on a simple coordinate plane (easy to swap for Mapbox/Google later).

## Run

Open `index.html` in a browser.

If you want a local server (recommended):

```bash
cd taipei-startup-graph-mvp
python3 -m http.server 5173
```

Then visit `http://localhost:5173`.

## What to edit first

- **Data**: `data.js`
- **Graph & path finding**: `graph.js`
- **UI**: `app.js`, `styles.css`

## Notes on the model

Entities:
- `Person`
- `Company` (has `office` location data)

Relationships (edges):
- `FOUNDED` (Person → Company)
- `INVESTED_IN` (Person → Company)
- `WORKED_AT` (Person → Company) (optional `from`, `to`)
- `WORKED_WITH` (Person ↔ Person) (optional `atCompanyId`)

Paths are computed with a **breadth-first search** (BFS) across a simple adjacency list, then rendered as a readable explanation.
# taipei-startup-map
