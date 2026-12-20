# Home Office: first build (Weekend 1)

A career simulator where the work is real. You start in a 1-bedroom apartment with a day job, $1,000 and an old laptop.
Client emails arrive, you accept jobs, then click the computer and fix real SuiteQL queries against NetSuite-shaped
practice data. Pay lands on net 30, bills come due on the 1st, and the money buys a better desk, chair and laptop,
with the house and farm on the wall as goals.

Built Dec 19, 2026 from the reviewed design (Doc "Home Office: career simulator design" and the spec files in
`learning-game/`). This is the first build only: Weekend 1 as the Doc scopes it.

## How to open it on Windows

**Easiest, nothing to install:** download `dist-single/index.html` (one 26 MB file with everything inside: the game,
the SQL engine and the ten practice databases, two for each client) and double-click it. It opens in Edge or Chrome and works offline.
Your career saves in that browser automatically. Use the ☰ menu > *Export save file* now and then to keep a copy, and
*Import save file* to load it on another computer or browser.

**On the web:** https://durellmarshall.github.io/home-office-game/ (GitHub Pages, from the repository
DurellMarshall/home-office-game; anyone with the link can open it, and it holds no personal data). This is the copy
that was play-tested in a real browser on Dec 19.

**Also in your claude.ai account:** a private page at https://claude.ai/artifact/VDzEe9TYPPTdo8a4yTRW6z with the
same fixed build. The browser here can't open claude.ai pages, so that copy itself hasn't been played; if it
misbehaves, use the web address or the file above.

**For changing the game (needs Node.js 20 or newer):** in this folder run

```
npm install
npm run dev
```

then open http://localhost:5173. `npm run build:single` rebuilds the one-file version into `dist-single/`;
`npm run build` makes a normal static site in `dist/`. `npm test` runs every test (751).

## What's in it

- **Home:** the apartment (now a 3D room, see below; the first build's isometric SVG art is still in the menu as the flat drawing), light that follows the game clock (morning, afternoon, evening,
  night), a wall calendar, and the house and farm goal pictures with progress bars. Click the desk or the computer to
  zoom in (0.4 s), Esc or *Room* to zoom out.
- **The computer:** Mail, Work, Bank, Shop, Learning and Calendar on a small desktop with a dock and toasts. Music and
  25 sound effects made with the browser's audio (see milestone 1 below), with volumes and a mute switch.
- **Work:** the SuiteQL console (editor with autocomplete, Ctrl+Enter to run, results grid, lessons under the
  results), a Records Catalog panel (record types and fields), the job's ladder step (Trace, Pick, Patch, Fill or
  Solo), Try Solo, the three help levels with their costs, and Deliver. Every answer is checked by code on the
  client's data and on a hidden second database.
- **The jobs:** the 10 Weekend 1 jobs (30 in all now, see milestone 2) from Ridgeline Outfitters (Dana) and Harbor Supply Co (Luis), with variants, the
  inbox rules (3 on day one, 2 more per delivery, at most 4 waiting, 1 more at End day if fewer than 2), repeat
  requests after the 10, follow-ups 3 and 10 days after a miss, and the skip rule for jobs that would be empty.
- **Money and time:** $1,000 start, your take-home pay every other Friday from Jan 8, $2,408 of bills on the 1st
  from Feb 1, side pay on net 30 with 25% into a tax jar, savings transfers, overdue bills with the three choices
  and the $35 late fee, the weekly quota of 3 jobs (+1 reputation), reputation, deadlines, and the calendar that
  moves only when you finish work or press End day (10 to 30 side hours a week, 22 by default).
- **Shop:** the 9 looks (plus 21 room items added later, see the 3D section) at real prices (folding table to a $2,199 laptop); you can only buy what your cash covers;
  selling back pays half.
- **Learning:** skill map with each skill's level, interview cards you can rewrite, the mistake log, Practice mode
  (no money, no clock) and the SuiteQL differences list.
- **Saving:** in the browser (IndexedDB, with a fallback), plus export and import as one JSON file.

## Six SuiteQL behaviours to confirm in your real NetSuite account

The game follows Oracle's rules here. One read-only query each settles it (any SuiteQL tool your role allows, such as
the SuiteQL Query Tool). If your account disagrees, that one rule and its test change.

| Question | The game assumes | Query to try | Research (Dec 19) |
|---|---|---|---|
| Can a select alias be used in WHERE? | No | `SELECT id AS x FROM customer WHERE x > 0` should error | Oracle rule; not tested in NetSuite itself |
| Is '' the same as NULL? | Yes | `SELECT COUNT(*) FROM customer WHERE email = ''` returns 0 | Oracle rule; not tested in NetSuite itself |
| Is LIKE case-sensitive? | Yes | `SELECT COUNT(*) FROM customer WHERE companyname LIKE 'a%'` | Oracle rule; not tested in NetSuite itself |
| Is `FROM customer AS c` accepted? | Yes | `SELECT c.id FROM customer AS c WHERE ROWNUM <= 1` | Tim Dietrich's queries use it |
| Is FETCH FIRST accepted? | Yes now (runs like TOP n) | `SELECT id FROM customer FETCH FIRST 1 ROWS ONLY` | Practitioners report it works; changed from "No" |
| Does `\|\|` treat NULL as empty text? | Yes | `SELECT 'a' \|\| NULL FROM customer WHERE ROWNUM <= 1` returns a | Oracle rule; not tested in NetSuite itself |

## Changes from the spec, from the Dec 19 research

Sources are in `../research-build-dec-19.md` and `../research-sources-dec-19.md`. Each change keeps every answer correct
(the pack validator re-ran all 10 jobs after them).

1. **Status values:** `t.status = 'CustInvc:A'` (Oracle's own generated SuiteQL uses this form) now works as well as
   `t.status = 'A'`, in `=`, `<>`, `IN` and `NOT IN`. Job 007's help mentions it.
2. **FETCH FIRST n ROWS ONLY** runs like TOP n instead of being refused.
3. **WITH clauses and DATE '...' literals** are refused with the fix, because Oracle's SuiteQL guide says neither is
   allowed.
4. **accountingperiod** has quarter and year rows and `isquarter`, `isyear`, `isposting` and `parent` columns, as in
   NetSuite, so job 003 filters `isquarter = 'F' AND isyear = 'F'`.
5. **Purchase order statuses** A, C, D and E were added to BUILTIN.DF.
6. **Names quoted in capitals** (`"TRANSACTION"`, `t."ID"`), as Oracle generates them, run; a lower-case quoted name
   (`c."email"`) is refused because Oracle treats it as case-sensitive.
7. **Not changed yet** (none of the Weekend 1 jobs use them): subsidiary on transactionline, currency and terms as
   ids, TOP inside UNION branches, BUILTIN.CF, employee.lastlogindate.

The build-checklist's round 6 items are in too: MINUS runs as EXCEPT; `COUNT(*) OVER (...)` and `SUM(x) OVER
(PARTITION BY ...)` need no GROUP BY; and ten SQLite-only forms are refused with a written lesson (alias in JOIN ON,
`SELECT *, c.id`, DISTINCT with ORDER BY on an unselected column, `c."email"`, `IS 'F'`, GLOB, `= FALSE`, VALUES,
rowid, sqlite_master). The game's own tables (future data, saves) are hidden from the console.

## Fun pass, milestone 1 (Dec 19, night)
Marshall: "i do not want to play it until its fun and engaging like a game i would buy and play for hours." This pass builds the
Fable fun review (`learning-game/fable-fun-review-1-dec-19.md`) in rank order. Milestone 1 is items 1 to 6 and 15:

- **Money lands with a moment.** A bank slip slides in, the amount counts up with coin ticks, the 25% tax jar fills, and a House
  fund bar moves toward its next step ($500, $1,000, $2,500 ... $49,974) with a chime. It runs about 3.5 seconds; a click skips it.
  A delivered job gets its own short moment first: the ACCEPTED stamp, stars flying to reputation, and skill pips filling.
- **Early money (a deliberate change to the design).** The first job ever delivered is paid on the spot as a new-client deposit,
  and Ridgeline pays within 7 days for jobs delivered before January 18, 2027. Everything else stays net 30. Offer emails, the
  accepted email and the Work screen say which terms apply.
- **Cold open instead of the setup form.** A new career starts on a black screen with a phone buzz; Jordan texts that Dana at
  Ridgeline needs a NetSuite person tonight. Two chips answer pay and hours, then the lights come up. Jordan's texts then walk
  job one (open Dana's email, accept, answer in Work) and step aside after the first payment.
- **Sound.** A generative lo-fi music loop whose tempo and filter follow the time of day, and 25 synthesized effects (keys,
  query whoosh, row ticks, stamp, coins, cash register, tax jar, chime, bill thunk, door knock, phone buzz, day-end sting and
  more). Menu has separate Music and Effects volumes; the speaker button mutes both. Nothing is recorded; see CREDITS.md.
- **Living room.** Mug steam, a swaying plant, a clock second hand, a car crossing the lot, a screen flicker, the light
  cross-fading between times of day, and a person at the desk with headphones: typing while a job is open, idle otherwise,
  stretching at End day.
- **End of day.** End day now shows a wrap-up (jobs done, billed, landed, reputation, skills that moved) and up to three teasers
  for what's coming (the next client payment, a deadline, rent and bills with "you're $X short" or "covered", a follow-up being
  written, the next paycheck). Next day moves the clock; Keep working closes the card.
- **Cuts.** The setup form and its tax-engine note are gone; "In this first version" is gone from the Shop; interview cards no
  longer show job ids; the SuiteQL differences and the six-behaviour table moved from Learning to menu > About.
- Checker, hidden checks and help costs are unchanged. Real prices are unchanged. Older saves load (new settings fill in).

## Fun pass, milestone 2 (Dec 19, night): clients, surprises, streaks
- **Five clients, each a character.** Dana (Ridgeline) and Luis (Harbor) from the start, then Sam at Pinecrest Coffee Roasters
  (haggles: offers 20% under your rate; "Ask for your full rate" works if Sam likes you or your reputation is 35+), Jess at
  Northwind Fitness Supply (often sends "one more thing" after a delivery) and Robin at Gulfline Marine Parts (pays about 12 days
  late and emails to say sorry on the promised day). Each has a portrait, a mood (happy, neutral, worried) and a voice. The new
  Clients app shows mood, what they're like and your history together. New clients arrive through a referral after a clean streak
  of 3, or on their own by Jan 6, 9 and 12. Each new client has their own practice database (tools/seed.py, same planted problems).
- **Clients remember.** A client's next email opens with a line about your last job together, by name ("Your 'Top 5 customers
  for May 2026' was spot on..."), and accepted emails count the jobs you've done for them.
- **Surprises.** A note in the mail about every 3 days (Jordan, NetSuite tips, the landlord, your day-job manager, Mom); rush jobs
  with a knock at the door (double pay, due the next night, gone if nobody takes them); a production fire (2.5x pay, due 9 AM);
  referrals after a clean streak; and two misses in 30 days makes a client walk away for 3 weeks, then ask to try again.
- **Streaks and weekly goals.** A clean streak (right first time, no help) multiplies the tip by 1.1 per job up to 1.5, shown in
  the top bar. Each week has 3 goals (finish 3 jobs plus two drawn from: clean jobs, billing a target, two clients, a Solo
  delivery, an early delivery, a streak of 3), +1 reputation each and +2 more for all three (lowered from +2 and +3 after fun review 2).
- **20 new jobs** (011 to 030), so the pack has 30 across 5 clients: dead stock, custom fields, credit limits, role permissions,
  window functions, inactive employees with roles, open periods, reorder lists, new accounts, sales by rep, unshipped orders,
  duplicate vendors, average invoice by subsidiary, payments and their invoices, A/P aging, journal balances, LEFT JOIN access
  audits and more. Every one passes the pack validator on both databases on 5 dates. New skills: LEFT JOIN, window functions
  (ROW_NUMBER), roles and permissions, setup records.
- The single-file page is now about 25 MB (ten databases).

## The 3D home and the shop (Dec 19, night)

You asked for the whole game in 3D. The room you play in is now a real 3D scene (three.js through react-three-fiber). The computer's work screens are the same 2D apps as before, opened on top of the room.

- **The apartment:** desk corner with you at the laptop (typing, idling, stretching at End day), window with a street and a car going by, couch, rug, coffee table, bookshelf, kitchen, clock on game time, calendar, the house and farm pictures that fill in as you save. Drag to turn the room a little, scroll to zoom. Click the desk to sit closer, click the laptop to work.
- **Light by time of day:** morning, afternoon, evening and night each have their own sun, sky and lamp light.
- **House and farm:** the goal card has **Go see it**, which drives you out to the house or the farm in 3D (sheep, goats, ducks on the pond, barn, crops). They're rewards you look at until you can afford them, as in the design.
- **Shop items in 3D:** every desk, chair and laptop look changes the 3D model. 21 more items for the apartment each show up where they belong (coffee maker on the counter, second monitor on the desk, record player on the bookshelf, string lights along the ceiling, and so on). Pick one in the shop and it turns in a 3D preview before you buy.
- **Real prices:** each new item's price was read on the store's own product page on Dec 19, 2026 (Target, Best Buy, IKEA, Home Depot). Where a sale was showing, the game uses the regular price. Walmart was out of reach from here, so nothing uses Walmart prices; 9 items I couldn't confirm were left out rather than guessed.
- **Perks (never touch checking or help costs):** coffee maker, +1 side-work hour a week; second monitor, your last run's results stay on screen under the new one; record player, warmer music with a vinyl crackle; mechanical keyboard, clackier typing.
- **Flat drawing:** the menu has "Use the flat drawing" if you ever want the old picture back. The flat drawing shows the desk, chair and laptop, not the new items.
- **On computers without WebGL** the game draws the same 3D scene with a slower vector renderer (no shadows, about 4 redraws a second). That's how I play-tested it, because my test browser has no WebGL. On your Windows PC with Chrome or Edge it should use WebGL, with shadows and full speed, but I couldn't see that version myself.

## Fun pass, milestone 3 (Dec 19, night): skill tree, titles, chapters, retainers

- **Skill tree:** Learning opens on a map of all 18 skills in four columns (Basics, Next steps, Joins and groups, Advanced and admin). Each node fills by help level. A locked node says what opens it ("Patch on SELECT and WHERE, now Pick") and which clients' jobs it opens. The first ten jobs are always offered; later jobs wait until their skills are open.
- **Titles:** Side Hustler, then Freelancer (4 jobs passed), Consultant (12 jobs passed and reputation 40), Retainer Partner (20 jobs passed, a signed retainer and reputation 60; the 20 jobs were added after the Dec 20 play-test, see below). A new title reprints your business card on screen. The HUD shows your title, and its card shows how far you are toward the next one.
- **Reputation tiers:** New in town, Reliable (25, clients refer you), Trusted (40, retainer offers), Go-to (60), In demand (80). The HUD bar shows how far to the next tier.
- **Chapters:** three chapters (Side money, then the next two), each with a short goal list. Finishing one plays a two-panel scene and shows the next goal.
- **Retainers:** a happy client (mood 70+, 3+ jobs, reputation 40+) can offer $600 a month for up to 6 hours of on-call work. Sign it in Mail, or say not now and sign later. It pays on the 1st and sends an on-call job on Mondays. This is the retainer business you said you want to sell, in small.
- **Fixes:** older saves were missing skills added later, which made Learning go blank; saves now fill them in. Each computer app now has a guard that shows the error and a way back, instead of a blank page.

## Fun pass, milestone 4 (Dec 20, early morning): data stories and fixes

- **What you found:** every one of the 30 jobs now ends with the client saying what your result showed, read from the real answer ("Zion Zimmer has 314 of our 400 customers... that's not a sales team, that's one person"). It shows on the Accepted card and at the top of the client's mail. The line is a template filled from the result, so it's true on every variant, date and save; if a fact can't be read, the line is left out rather than shown wrong.
- **Pointer help** now marks only the clause it means (the WHERE lines, the select list or the GROUP BY), not the whole editor.
- **Job emails 009 and 010** no longer give away the answer to their first step.
- **Mood face:** when a client's mood moves (for example after you ask for your full rate), the change flashes beside the face, and a short note says how they took it.

## Fun review 2 (Dec 20)

A second Fable review read the build, the play-test notes and the screenshots against the first review's 12-box
acceptance test. It found two blockers: jobs repeated too early, and the game paced too fast (reputation 76 and a
retainer within the first hour, while still in chapter 1). Changes:

- **No early repeats.** "One more thing" requests and retainer Monday jobs now come from that client's unseen jobs
  first. In a test playing from a new save, the first 25 deliveries are 25 different jobs; repeats start only when the
  unseen jobs left are still locked on the skill tree.
- **Slower reputation.** Right first time is +2 (was +3), each weekly goal +1 (was +2), all three +2 (was +3), the
  weekly quota +1 (was +2). Twelve clean jobs now end short of Go-to.
- **The retainer waits for chapter 2.** No client offers one in chapter 1 (earn your first $1,000 and become a
  Freelancer first).
- **Inbox count.** The top bar shows job offers waiting, and opening Mail marks Accepted and payment emails (already
  shown as moments) and closed offers as read.

## Fresh-save play-test (Dec 20, about 50 minutes on the live page)

I started a new career on the GitHub Pages copy and played it like a player would, against the fun review's acceptance test.
Covered: the cold open, 12 jobs passed for Dana, Luis, Sam and Jess (Pick, Patch, Trace and Solo, a rush job, one wrong delivery
sent back and fixed), Dana's $600 retainer, the second monitor and a chair from the shop showing up in the 3D room, weekend
days, a Monday, a Nudge, all three weekly goals, the Freelancer title and the next title after it. Screenshots are in
`/mnt/project-files/screenshots/` in the project folder (Dec 20).

What the play found, all fixed, each with a test:

- The Work header showed the base fee on a rush job; it now shows the agreed fee and "(rush)" or "(production fire)".
- Work that ran past your evening hours moved to the next day with no summary; you now get that day's wrap-up card first.
- Sam introduced himself again on a repeat job; a client's hello now comes only on their first email.
- Old job emails kept their Job tag after you finished them; they now say In progress or fade out once done.
- "Ridgeline Outfitters's" is now "Ridgeline Outfitters'".
- The skill-unlocked toast promised new mail that never came; it now says which clients' jobs can use the skill.
- The reputation tiers promised Consultant at 60; the hints now match the real title rules.
- A client's memory line nested double quotes inside quotes; it now uses single quotes.
- A rush job repeated a job from 6 days earlier. A rush or production fire now picks a job you haven't seen that only uses
  skills you've passed, and otherwise never a version you saw in the last 7 days.
- The chapter 1 money goal read "$85 so far" while hundreds were billed; it now says what has landed and what is billed and on its way.
- **A change to the design:** reputation climbed to 76 in 12 jobs, so the title went from Freelancer straight to Retainer
  Partner in under an hour. Retainer Partner now also needs 20 jobs passed, so Consultant comes first and the top title
  stays a longer goal.

Left as they are (small): the catalog's Hide choice isn't remembered between jobs, and Jordan's tip toast can stay up a while.
Not checked: the full-speed WebGL version of the 3D room (my test browser draws it with the slower renderer), and the flat
drawing still doesn't show the newer shop items.

## Tests (751 across 19 files, all passing on Dec 20)

The table lists the first eight files. The later ones cover the fun pass: clients and surprises, the engine changes, the 3D home, the shop items, and the skill tree, titles, chapters and retainers (including their screens).

| File | What it checks | Count |
|---|---|---|
| tests/parity.test.ts | The TypeScript SQL engine gives exactly the prototype's answers: the 378 queries behind the prototype's 321 checks, replayed on the same databases (tools/export_checks.py records them) | 322 |
| tests/validator.test.ts | Pack validator: all 10 jobs, every variant, datasets A and B, on Jan 4, Feb 1, Feb 2, Apr 1 and Jul 1, 2027: reference passes, every Pick distractor fails, every listed Patch and Fill answer passes, the client's starter query fails, no empty or short variant, no TOP 5 tie; jobs 001, 002, 005 and 008 give a different answer on each repeat | 52 |
| tests/seed.test.ts | The practice data: counts, every planted problem, history ends Jan 3, growth with the clock, periods, balanced postings | 52 |
| tests/dialect-game.test.ts | The research changes and round 6 items 7, 8 and 10 | 22 |
| tests/game.test.ts | Calendar, pay, help, revisions, paychecks, bills, overdue and late fee, quota, shop, goals, deadlines, repeats, the empty-day skip | 19 |
| tests/ui.test.tsx | Play-through on the real screens (rendered in a test browser, jsdom): room, zoom, Mail, accept, Trace, Pick, Patch, Run, Deliver, help, Try Solo, revision, all 10 jobs delivered, Bank, Calendar, Shop, Learning, Practice, End day, Esc | 15 |
| tests/build.test.ts | The one-file build loads nothing from outside, has no raw zero bytes, and its four databases open | 3 |
| tests/built-page.test.ts | The built page opened the way a browser reads it: New career, Start, the computer, 3 job emails on day one, no errors | 1 |

## Not in this build

Weekend 2 (saved search builder, 5 more jobs), AI clients, the tax engine, car and kitchen upgrades, exam and
interview mode, and the full exam objective matrix. The house and farm are places you visit as rewards, not places
you live or farm in.

## Browser play-test (Dec 19, on the GitHub Pages copy)

Played in a real cloud browser: title, setup, apartment, goal card, desk zoom, Mail, accepting a job, Trace and Pick
right and wrong, Nudge, a wrong Patch sent back for revision then accepted at 85%, Try Solo first-try passes with the
$25 tip, Bank and savings, buying a desk, End day, two paychecks, Feb 1 bills ($2,408), the Feb 3 invoice payment with
25% to the tax jar, Learning and Calendar, and Continue from a save. Bugs found and fixed:

1. Every query with a quoted value failed in the browser build (the minifier wrote zero bytes that a browser turns
   into U+FFFD), so only 2 of 3 jobs arrived on day one. Fixed at build time; two new build tests catch it.
2. Clicking a goal picture did nothing. It now opens a goal card.
3. Messages raised outside a game action (the date after End day) never showed.
4. A hard black focus box appeared around the desk after a click.
5. The room could slide sideways when zoomed in.
6. The laptop kept its yellow hover glow after coming back to the room.
7. The dock's calendar icon always showed 4.
8. Long queries didn't wrap in the editor, and BUILTIN.DF on an unsupported field gave an unclear error.
9. After a delivery the button still said "Deliver the revision", and an old error stayed under the Accepted stamp.

Also renamed the Learning columns to *Help level* and *Progress*, so a skill passed once on Try Solo no longer reads as
"Solo" next to a Trace/Pick help level. Screenshots: `/mnt/project-files/screenshots/page-2026-12-19T19-*.png`.

### Second pass: every job played live (Dec 19, evening)

All 10 jobs have now been played in the browser on the live copy. For jobs 002, 004, 006, 007, 008, 009 and 010 each
got a wrong answer, the right answer and at least one help level (Nudge, Pointer or Show me), and the pay matched the
rules every time ($63.75, $100, $112.50, $135, $150, $114.75, $37.50, $90). Repeats played live: 002 (no-email list with
terms), 007, 010 pages 5 and 6, and the 008 follow-up with "Unassigned". Bugs found and fixed, each with a test:

10. An offer opened days later still showed the dates and counts from the day it arrived. Offers and open jobs now
    refresh their dates each new day and keep the same sample record.
11. The right Pick answer was always the first option. Options are now shuffled per job.
12. A wrong Pick didn't show its query. It now goes into the editor and runs, with "That one gives different results"
    or, if it can't run, "That one doesn't work" and the reason.
13. An error from a wrong Pick stayed on screen after the right pick.
14. Client emails showed amounts like $112.5. They now show $112.50.
15. Job 010's Nudge said "ROWNUM > 50" on every page. It now names the page asked for (page 5 says ROWNUM > 200).
16. A wrong Trace said "Run part of the query in the console"; the screen calls it the editor.
17. The job you just finished could be dealt straight back the same day. A job already dealt today now goes to the
    back of the line.

Not changed (small, left for Marshall to decide): the 009 and 010 emails give away the Trace answer; Pointer outlines the
whole editor with a "Look at: ..." label; the weakest job (010) keeps coming back on later days, which is how repeats
are meant to pick; the 006 repeat didn't come up live (its 3 versions pass the offline checks on both datasets).

## Files

- `src/engine/`: dialect.ts (SuiteQL on SQLite), checker.ts, game.ts (rules), calendar.ts, grow.ts, pack.ts, world.ts
- `src/pack/netsuite-admin/`: pack.json, skills.yaml, clients.yaml, tickets/netsuite-sql-001 to 010.yaml
- `src/ui/`: App, Computer, apps (Mail, Work, Bank, Shop, Learning, Calendar), SQL editor, results grid, Records
  Catalog, home art (HomeScene, ItemIcon), styles
- `data/`: the four practice databases (gzip) and schema.sql; `tools/seed.py` rebuilds them (`npm run seed`)
- `art-previews/`: PNG renders of the apartment at each time of day and look, and the 9 shop icons (`npm run art`)

Fictional clients and data. NetSuite is a trademark of Oracle; the game isn't affiliated with Oracle and uses no Oracle
logos or branding. Fonts: Nunito (SIL Open Font License).

## Boomi training game (in `boomi/`)

A separate, standalone practice game for learning Boomi integration, hosted on the same site at
https://durellmarshall.github.io/home-office-game/boomi/ . It is one self-contained file (`boomi/index.html`),
so it does not touch the Home Office game. Screens are drawn for the game and all data is invented; it is not made by
or affiliated with Boomi. Progress saves in the browser.
