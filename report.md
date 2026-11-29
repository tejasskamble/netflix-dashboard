# Netflix viewing history — dashboard data pack

Snapshot generated: 2026-11-15 (IST). Account: narwade.uu@gmail.com,
profile: Ulhas. Source: Netflix's own "Download all" viewing-history
CSV for the Ulhas profile (2,236 rows, 28 Nov 2018 – 14 Nov 2026).
Data files in this folder: `netflix_summary.json` (all aggregates) and
`viewing_table.json` (every entry, newest first, with title, date and
kind). Dates in the CSV are MM/DD/YY.

## Key numbers (use these exactly)

- Total watches: 2,236 entries over 623 active days
- Movies: 974 watches, 962 distinct movies
- TV episodes: 1,262 episodes across 174 distinct shows
- First watch: 28 Nov 2018 · Most recent: 14 Nov 2026 (English Vinglish, Dhurandhar)
- Average: 3.6 entries per active day
- Last 30 days: 112 entries · Last 7 days: 14 entries
- 9 entries have a blank title in Netflix's own export (titles Netflix
  no longer shows) — say that plainly, do not invent titles for them.

## Watches by year (movies / TV)

- 2018: 31 (8 movies, 23 TV)
- 2019: 14 (7 movies, 7 TV)
- 2020: 51 (41 movies, 10 TV)
- 2021: 105 (32 movies, 73 TV)
- 2022: 12 (6 movies, 6 TV)
- 2023: 357 (89 movies, 268 TV)
- 2024: 165 (123 movies, 42 TV)
- 2025: 576 (308 movies, 268 TV)
- 2026: 925 (360 movies, 565 TV) — 2026 runs only to 14 Nov

## Watches by weekday (remarkably even)

- Monday 320, Tuesday 345, Wednesday 321, Thursday 307, Friday 313,
  Saturday 326, Sunday 304 — no weekend spike; he watches all week.

## Busiest months

- 2025-09: 169 · 2026-03: 165 · 2026-02: 160 · 2023-11: 147 · 2023-12: 122

## Busiest single days

- 2025-09-12: 26 entries · 2023-11-13: 22 · 2025-09-10: 19 ·
  2025-09-09: 18 · 2018-12-04: 17

## Most-watched shows (episodes watched)

1. Two and a Half Men — 224
2. Vikings — 89
3. Better Call Saul — 59
4. Money Heist — 48
5. The Last Kingdom — 46
6. The Great Indian Kapil Show — 45
7. The Lincoln Lawyer — 40
8. The Tudors — 38
9. The Night Agent — 30
10. Explained — 28
11. Vikings: Valhalla — 24
12. The Protector — 23
13. Alice in Borderland — 22
14. Squid Game — 22
15. The Boss Baby: Back in Business — 21

Full top-15 list is in netflix_summary.json under `top_shows`.

## Most rewatched movies

Almost every movie was watched once. The only repeats: one blank-title
entry (9 times, see the note above), Musafir Cafe: Arrival (2),
Kingdom (2), The Mummy (2), The Killer (2).

## Recent activity (most recent watches)

- 14 Nov 2026: English Vinglish (movie), Dhurandhar (movie), The Great
  Indian Kapil Show S5 (TV)
- 13 Nov 2026: The Great Indian Kapil Show S5 (TV)
- 9 Nov 2026: Young Sheldon S1 (TV), Dexter S1 (TV), Jurassic World
  Rebirth (movie)
- 8 Nov 2026: Heist, Sigma, Don, The Paradise, Doctor (Tamil) (all movies)

Full recent list is in netflix_summary.json under `recent_activity`.

## Movies vs TV — how the split was made

Netflix's export has no movie/show flag, so titles were classified from
their text: a title containing "Season N", "Episode N", "Part N",
"Chapter N", "Volume N" or "Limited Series" counts as a TV episode;
everything else counts as a movie. State this method on the dashboard
so the split is honest — a few titles could sit on either side of it.

## Dashboard build instructions (senior data analyst style)

Build a visually appealing, Power BI-style dashboard page for this data,
with a clean analyst layout — KPI tiles on top, charts in a grid, tables
below, and a full explorer at the end:

1. Dark header bar titled "Netflix Dashboard — Ulhas" with the account
   (narwade.uu@gmail.com), the profile (Ulhas), and the snapshot date
   (15 Nov 2026) plus the history span (28 Nov 2018 – 14 Nov 2026).
2. A row of KPI tiles: Total watches 2,236 · Movies 974 (962 distinct) ·
   TV episodes 1,262 · Shows 174 · Active days 623 · Last 30 days 112.
3. Donut chart: movies vs TV episodes (974 vs 1,262).
4. Stacked column chart: watches by year, split into movies and TV
   (use the by-year numbers above).
5. Line/area chart: watches by month from Nov 2018 to Nov 2026 (full
   monthly series is in netflix_summary.json under `by_month`), so the
   2023 and 2025–2026 surges are visible.
6. Horizontal bar chart: top 15 most-watched shows (Two and a Half Men
   224 down to The Boss Baby 21).
7. Bar chart: watches by weekday (Mon 320, Tue 345, Wed 321, Thu 307,
   Fri 313, Sat 326, Sun 304) with the note that viewing is spread
   evenly across the week.
8. Tables: Most-watched shows (top 15), Busiest months (top 10),
   Busiest days (top 10), Recent activity (latest 20 watches).
9. A dedicated "Movies" section: the distinct-movies count (962), the
   rewatch note (nearly every movie watched once), and a searchable list
   of all distinct movies.
10. A full "All viewing history" explorer: every entry from
    viewing_table.json in a searchable, sortable table with a text search
    box and a filter for kind (Movie / TV), paginated (25 rows per page),
    newest first.
11. An insights panel with these takeaways, in plain words:
    - Viewing exploded in 2026: 925 watches by mid-November, more than
      2023, 2024 and 2025 combined until then — and 2025 (576) was
      already the biggest full year before it.
    - He is a series completist: Two and a Half Men alone is 224
      episodes, and Vikings (89) plus Vikings: Valhalla (24) is 113.
    - Movies are mostly one-and-done: 962 distinct movies for 974
      watches, with almost no repeats.
    - No weekend spike — viewing is spread almost evenly across all
      seven days (304–345 a day).
    - The recent run is Indian cinema and comedy: Dhurandhar, English
      Vinglish and the Kapil Show in the last few days.
    - 9 history entries have blank titles in Netflix's own export.

Use the exact numbers from this report and netflix_summary.json. Do not
invent any figures, titles or genres. Netflix's export carries no genre
or runtime data, so do not present any genre breakdown.
