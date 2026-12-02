# Issue List — Nov 24 Sprint (End of Term 1 Demos)

Sprint plan: [Nov 24 Sprint Plan](Nov%2024%20Sprint%20Plan.md)

Each issue below is ready to copy into GitHub in the listed repo. Once posted, replace the number here with the GitHub link.

## Overview

| # | Issue | Repo | Owner | Size | Blocked by | Week |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | End-to-end demo (tracking issue) | docs | Caleb | — | — | 1–2 |
| 1 | Merge engine branches and set default branch | engine | Caleb | S | — | 1 |
| 2 | Pick collector approach and merge to main | collector | Caleb | S | — | 1 |
| 3 | Define the replay JSON format | docs | Caleb | M | — | 1 |
| 4 | Export a recording as replay JSON | engine | Caleb | L | 1, 3 | 1 |
| 5 | Bot benchmark: Monte Carlo vs. random | engine | Ryan | M | 1 | 2 |
| 6 | *(Stretch)* Opening placement ranking | engine | Caleb | L | 1 | 2 |
| 7 | Load a replay file by drag and drop | web | Emmett | M | 3 | 1 |
| 8 | Timeline scrubs through real game events | web | Emmett | L | 7 | 2 |
| 9 | Error states for bad or partial files | web | Noah | S | 4, 7 | 2 |
| 10 | Merge website framework to main | web | Emmett | S | — | 1 |
| 11 | Record 2+ Colonist games each | docs | Everyone | S | 2 | 1 |
| 12 | Update the functional spec for what's built | docs | Ryan | S | 4, 7 | 2 |
| 13 | Demo script and slides | docs | Ryan | M | — | 2 |
| 14 | Terminology sheet and Q&A practice | docs | Ryan | S | — | 2 |
| 15 | Backup recording of the demo | docs | Noah | S | 8 | 2 |

Size: S = under a day, M = 1–2 days, L = 3+ days.

---

## #0 — End-to-end demo (tracking issue)
**Repo:** docs · **Owner:** Caleb · **Labels:** `tracking`

Parent issue for the end-of-term demo. A real Colonist recording goes through the engine and is shown on the website.

**Sub-issues:** #3, #4, #7, #8, #9

**Done when:**
- [ ] A game recorded this sprint loads on the website from `main` and can be scrubbed from start to finish

---

## #1 — Merge engine branches and set default branch
**Repo:** engine · **Owner:** Caleb · **Labels:** `chore`

`catan-rules` and `engine-core` aren't merged into `engine-harness` (the current default). Merge them into one `main` and make it the default branch.

**Done when:**
- [ ] One default branch has the rules, belief tracker, replay, viewer, trades and bots
- [ ] Tests pass on it
- [ ] Stale branches deleted

---

## #2 — Pick collector approach and merge to main
**Repo:** collector · **Owner:** Caleb · **Labels:** `chore`, `decision`

Decide between the debugger-capture approach (v0.4.0, `experiment/debugger-capture`) and the page-hook approach (`main`). Merge the one we keep.

**Done when:**
- [ ] Decision and reasoning written in the collector README
- [ ] Chosen approach on `main`, tagged as a release
- [ ] Install steps tested by someone other than Caleb

---

## #3 — Define the replay JSON format
**Repo:** docs · **Owner:** Caleb · **Labels:** `spec`

The file the engine exports and the website reads. This is the contract between them.

**Should cover:**
- Board: hexes, numbers, ports, coordinate system (match `web/src/utils/coordinates.ts`)
- Players and seats
- Ordered event list: rolls, builds, robber, trades, dev cards, discards
- Public state per turn: VP, card counts, longest road / largest army
- Hidden information: what's masked (FR-05)
- Version field

**Done when:**
- [ ] Format documented in `docs`
- [ ] One example file checked in, which web can use until #4 is done
- [ ] Reviewed by Emmett or Noah

---

## #4 — Export a recording as replay JSON
**Repo:** engine · **Owner:** Caleb · **Labels:** `feature` · **Blocked by:** #1, #3

Command that takes a Collector recording, replays it through the engine, and writes replay JSON in the #3 format (FR-02, FR-03).

**Done when:**
- [ ] `export` command (or similar) documented in the engine README
- [ ] Validation errors for missing turns, illegal moves or corrupt files, reported in the output
- [ ] Tested on at least 3 real recordings from #11
- [ ] Known-good recordings added as test fixtures

---

## #5 — Bot benchmark: Monte Carlo vs. random
**Repo:** engine · **Owner:** Ryan · **Labels:** `feature`, `bots` · **Blocked by:** #1

Run `flat_mc` against the random bot over a fixed set of seeded games using `bench.py` (FR-06 "done when").

**Done when:**
- [ ] Win rates over N seeded games (N agreed with Caleb)
- [ ] No illegal moves or timeouts
- [ ] Results table and one chart for the slides (#13)
- [ ] How to rerun it documented

---

## #6 — *(Stretch)* Opening placement ranking
**Repo:** engine · **Owner:** Caleb · **Labels:** `feature`, `stretch` · **Blocked by:** #1

For a given board, rank legal opening settlement spots by expected production, resource balance and port value (FR-07, simplified).

**Done when:**
- [ ] Top-N ranked spots for any board
- [ ] Included in the replay JSON or as a separate output the website can show
- [ ] Only start once #4 is done

---

## #7 — Load a replay file by drag and drop
**Repo:** web · **Owner:** Emmett · **Labels:** `feature` · **Blocked by:** #3

Replace `sampleMatch.ts` with a file the user drops in (UI-02).

**Done when:**
- [ ] Drag and drop and a file picker both work
- [ ] Board renders from the file
- [ ] Works with the #3 example file, then with real #4 output
- [ ] Tests for parsing

---

## #8 — Timeline scrubs through real game events
**Repo:** web · **Owner:** Emmett · **Labels:** `feature` · **Blocked by:** #7

The timeline dock steps through the file's events, and the board and game info update to match (UI-03).

**Done when:**
- [ ] Scrubbing and arrow keys move turn by turn
- [ ] Dice rolls, builds, robber and trades shown
- [ ] Public card counts and VP shown per player
- [ ] Works on a full real game without errors

---

## #9 — Error states for bad or partial files
**Repo:** web · **Owner:** Noah · **Labels:** `feature` · **Blocked by:** #4, #7

**Done when:**
- [ ] Wrong file type or bad JSON shows a clear message
- [ ] Validation warnings from the engine (missing turns, etc.) are shown to the user
- [ ] A partial game still loads the turns that are valid

---

## #10 — Merge website framework to main
**Repo:** web · **Owner:** Emmett · **Labels:** `chore`

`feature/website-framework` has the board view, timeline, CI and tests, but `main` only has the initial commit.

**Done when:**
- [ ] Merged to `main` with CI passing
- [ ] README setup steps tested by someone else
- [ ] New work branches off `main`

---

## #11 — Record 2+ Colonist games each
**Repo:** docs · **Owner:** Everyone (Caleb tracks) · **Labels:** `data` · **Blocked by:** #2

We need real recordings for testing #4 and for the demo.

**Done when:**
- [ ] At least 8 recorded 4-player games
- [ ] Stored in the agreed shared location
- [ ] One "demo game" picked that replays cleanly

---

## #12 — Update the functional spec for what's built
**Repo:** docs · **Owner:** Ryan · **Labels:** `docs` · **Blocked by:** #4, #7

**Done when:**
- [ ] FR-01, FR-02, FR-03, FR-06, UI-02, UI-03 marked built / partial
- [ ] I-5 (Phase 1 scope) resolved and recorded
- [ ] Replay format (#3) linked from the spec

---

## #13 — Demo script and slides
**Repo:** docs · **Owner:** Ryan · **Labels:** `presentation`

**Done when:**
- [ ] Slides: system overview, what we built, end-to-end demo, bot results (#5), next steps (Phase 2)
- [ ] Written demo script with who presents each part
- [ ] Rehearsed at least once as a full team

---

## #14 — Terminology sheet and Q&A practice
**Repo:** docs · **Owner:** Ryan · **Labels:** `presentation`

From the retro: know our terms and be ready to field questions.

**Done when:**
- [ ] One-page sheet of key terms (pulled from spec section 1.4)
- [ ] List of likely questions with agreed answers
- [ ] One practice Q&A session

---

## #15 — Backup recording of the demo
**Repo:** docs · **Owner:** Noah · **Labels:** `presentation` · **Blocked by:** #8

**Done when:**
- [ ] Screen recording of the full end-to-end demo from `main`
- [ ] Saved where the presenter can play it offline
