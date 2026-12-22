# /task: feel and look tasks

Read this for a task of the kind **feel** or **look** (SKILL.md step 2), before writing the plan. It changes the order of
the work: the user sees the thing first, the proof comes after. Tests can't tell whether something feels or looks right,
so they aren't run on a version the user may throw away.

## 1. Raw show (between plan and proof)
1. Build only the behaviour or the look the plan names, in its real place in the product. Ugly inside is fine.
2. Only make sure it starts and runs without errors (the `raw check` setting): no new tests, no reviewer, no report, no
   docs. Commit locally as `raw: <what>`, don't push.
3. Stop and write at most 8 lines: how to open it and what to do, the one question to answer, what is missing on purpose,
   the knobs (section 2).
4. The user answers one of three:
   - **Yes** → finish it: clean the code, then SKILL.md steps 4-7 (checks, reviewer, report, PR). The report then asks
     the user to check only what the raw show couldn't show (other devices, several users, edge cases).
   - **Numbers** → the user turns the knobs; write the values in as the defaults.
   - **Wrong approach** → drop the raw code and plan again (step 2). That is a good result: it cost little.

   Anything else they say is wrong → fix it and show the raw version again: a round (section 5), still without tests,
   report or push. After the "yes", rounds go as in SKILL.md step 8.

If the raw version already shows a problem (it can't be seen at its real size, it needs another part first), say so in
the first line. Don't finish the task and put it into the report as a surprise.

## 2. Knobs: the user sets the numbers
A number tuned through chat costs a round per try. So the user turns it while the thing runs, and Claude writes down the
result.
- Every number the user may want to change is a knob, not a hard-coded constant: a name, a start value, a range wide
  enough to be wrong at both ends, a step, a unit, and one short line in plain words on what more and less do.
- 3-7 knobs per task, named in the plan. The rest stays constant.
- A knob works at once, without a restart: read it where it's used, don't copy it at the start.
- **How they are turned:** the project's own way (the `knobs` setting). None set → use what the stack already has: the
  engine's inspector (Godot `@export_range`, Unity `[Range]`), a debug panel (lil-gui, Tweakpane, Leva), CSS variables in
  the browser's dev tools, a config file with hot reload. Nothing fits → propose a small debug-only panel in the plan.
  Never ship it to users.
- A panel, if there is one, builds itself from the marked numbers, so the next task brings its own without touching the
  panel. Worth having: a slider per knob, "as before" to compare, reset, save to a git-ignored file.
- **"Take the knobs"** (or the raw show answered with "Numbers"): read the saved file, or the numbers from chat, and write
  them in as the new defaults exactly as given; delete the file; one commit. That is not a round.

## 3. State table (feel, in the plan)
Bugs hide in states nobody listed. So list them before the code.
- **Rows** = states the thing can be in, and the moments between them. An object: free, held, lying, in water, on an edge,
  loaded. A screen: empty, loading, error, offline, very long content.
- **Columns** = what happens to it: used the normal way, twice in a row, interrupted halfway, by the other role or device,
  with a slow connection.
- Only what can really happen, at most about 8 x 6. Each cell: what should happen, in a few words, and **test**, **by hand**
  or **not now (#issue)**. No empty cells.
- Write above the table what is true in every cell unless it says otherwise (nothing passes through, nothing jumps,
  nothing typed is lost).
- In chat show only the cells you aren't sure about (at most 8), as questions. The whole table goes into the issue body.
- After the user's yes, the **test** cells become the automated tests (step 4).

## 4. Variants (look, in place of the first raw show)
1. **Reference first:** a picture, a product or a frame. None in the issue → ask. Write in 3 lines what is taken from it
   (contrast, edges, density, speed of the movement), not "like X".
2. **Three variants** that differ in the idea, not in one number by 10 %. Cheap: parameters, a temporary style, in the
   real place.
3. **One sheet**, A / B / C side by side, from the same view with the same content, and always the hardest view too: the
   smallest screen, the longest text, far away, dark mode.
4. Look at the sheet yourself first. A variant that can't be read in the hardest view is replaced, not shown.
5. If it moves, a picture isn't enough: add a debug switch between A / B / C in the running product.
6. The user picks one or mixes ("A with the edge of B"). Delete the others and finish it as after a "yes" (section 1).
   A mix is shown once more before that.
7. The finished version gets before / after pictures from the same views.

## 5. Rounds: no fixed limit, stop signals instead
A round = the user looked and said what is wrong. A feel or look task goes on as long as each round gets closer.
Knob values and plain bug fixes don't count as rounds.

**Log**, a table in the issue body, read before every round and updated after it:

| Round | What the user said | Changed (from → to) | Closer / same / worse |
|---|---|---|---|

The last column is the user's word about that round. If it isn't clear, ask.

**Any of these → write no code, send a flare:**
1. **Back and forth.** A value or a behaviour would go back to what it was, or past it (7 → 11 → 5). Make it a knob
   with the tried values inside its range; the user sets it.
2. **Not closer twice in a row.** The approach is wrong, not the numbers. Offer 2-3 other approaches; the chosen one is
   a new plan (step 2).
3. **The same complaint after its fix.** First find the cause: a measurement, or a test that fails. No second fix until
   the cause has a name.
4. **A second bug from a state that isn't in the table.** Stop fixing them one by one. Add the row or column, go
   through all its cells, then make one fix round for all of them.
5. **It grew.** More files than the plan names, or a new ability (the cart should now also carry a passenger). Send the
   list from SKILL.md "Open decisions". Its first line is always: do it here, or later as its own issue (your pick
   unless this task makes no sense without it)? The other lines are what the new part leaves open.
6. **A decision the spec doesn't have.** The same list. Only its **Your call** part stops the work; what you may decide
   yourself you decide, and the user sees it in the list.

**Flare** (signals 1-4), at most 6 lines: which signal; what was tried, with the values; 2-3 ways on and the one you'd
take; the one question to answer. If the user says "go on", go on, and don't raise the same signal for the same thing
again.

**Enough for now?** From round 3 on, end every round with this question: is it good enough to merge at this stage of the
project? Yes → merge, and what is left becomes one issue.
