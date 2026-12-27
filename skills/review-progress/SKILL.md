---
name: review-progress
description: Review the user's Nextset training logs, personal bests and progression ladders, judge each main exercise as Progress, Hold, Ease off or Adjust, and move it on when it's earned. Use when the user asks how training is going, whether they're progressing, what their bests are, how a lift has moved, whether they're ready to move up, whether they need a lighter week or deload, or says they just finished a workout ("just finished", "check in").
---

# Review progress

The user wants a read on how their training is going. Nextset logs every set, so answer from the logs, not from guesses. Nextset doesn't progress anything by itself: what moves on, and when, is your call and the athlete's.

There are two modes:

- **Review** (default): a period, usually the last 14 days, or one exercise.
- **Check-in**: the athlete just finished a workout. Follow "Check-in" at the end instead of the full review.

**If Nextset isn't connected.** If you have no Nextset tools, or a call says the user has to sign in, don't stop there, and don't write a plan as if it were saved. Tell them in two lines how to connect: in Claude, open Customize, then Connectors, choose Nextset, connect it and sign in. If it isn't listed in the phone app, do this once on the Claude website. In Claude Code, run /mcp, choose nextset and sign in. They can create their account on that screen and don't need the app first. Ask them to tell you when it's done, and ask this skill's questions in the same message so no time is lost. Then carry on with what they asked for. If they'd rather not connect, help in the chat and say that nothing was saved in Nextset.

**If the context has `appSetup`,** no phone has signed in to this account yet. Follow what it says: ask whether they already use the Nextset app before you write anything. If they're new, there is nothing logged to review, so say so and offer to plan their first workout.

## Steps

1. **Read context first.** Call `get_athlete_context` for the program, rules, ladders and their clean counts, events and their load, the athlete's goals, which items have `doseBy: athlete`, their `age` and the `season` plan. Decide the season mode (see "Season mode") before judging anything.
2. **Read the logs.** Call `get_logs` for the period (at most 31 days per call; make more calls for longer periods). Never judge from `get_exercise_stats` alone: it hides ended-early sets, skips (no log; see `skippedSets`), the drop across sets, notes, `effort` and `symptoms`. Use `get_exercise_stats` for bests and the longer trend. When the athlete shares Health, call `get_sleep_and_recovery` to set sleep, resting heart rate and HRV beside the training. Nextset keeps only the last two weeks of Health days, so for a longer review say the earlier weeks have no Health data kept, not that nothing was recorded.
3. **Pick what to judge.** Give full verdicts for the main lifts and every active ladder, usually 2–4 exercises. Put accessories that are steady into one summary line, unless one has pain, skips or a ready step.
4. **Judge each one** with the method below and give the verdict with the numbers behind it.
5. **Answer plainly.** Lead with the answer: what moved, what stalled, what was missed. Name the exercises, numbers and dates. If a ladder has a `benchmark`, give it one line: the levels passed and when (`passed`), read against the norm, in the words of `norm` ("level 3 passed on 2 Dec; level 4 is the norm"). Levels are 0-based in the tools (`level`, `passed`, `normLevel`); say them 1-based to the athlete, with the level's name where the context gives one. If it is `unchecked`, say once that it hasn't been tested in 6 weeks. If the athlete has goals, close with one line per goal: the training done for its pillars and any benchmark they actually tested. Never claim a lift improved their sport ("your plank went up, so your serve is better"): report what was trained and measured, nothing more.
6. **Offer the changes.** Propose at most 2 changes at a time and write them only after the user agrees (see "Writing changes").

## Judging an exercise

Go down this list; the first match is the verdict. "Sessions" means sessions of this exercise unless it says otherwise.

1. **Ease off (pain):** a tracked area that loads this exercise above 3/10, worse at the next session, or sharp pain in a note or in what the athlete tells you. Follow the server's pain guidance and change one thing first (range, load, support or tempo). On a ladder, go back to that ladder's baseline (the last dose completed in full at the current level). Red-flag signs go to a clinician, not the program. Numbness or weakness, with or without pain, keeps that area out of every upcoming session until a clinician has seen them, not just today's: offer to change this week's days that load it, and a personal rule (`set_athlete_rule`) keeping it out until they're cleared.
2. **Ease off (gap):** 10 or more days since the athlete last trained this exercise (14 or more if they usually train it once a week). Restart a little below where they stopped; missed sessions aren't made up. If the gap was filled with matches or a tournament rather than rest, drop one set and keep the weight: they weren't idle.
3. **Hold (ask):** a skipped set (`skippedSets`) or abandoned session in the latest session, with no reason in a note or in this chat. Ask why before judging. Once you have the reason, judge with it.
4. **Calibrate:** fewer than 3 logged sessions (2 for an exercise trained once a week). Help find the working weight (up or down); no progression verdict yet. If every set was complete and the session felt easy (`effort` 5 or lower), move the weight up now rather than waiting.
5. **Hold (pain rising):** across the last 3 sessions that loaded the area, its level rose by 2 or more points in total, or reached 3/10 when it usually sits at 0–1, even though it's still acceptable. Step nothing up and write nothing new; if it rises again next session, Ease off.
6. **Ease off (load):** set 1 under target, or the last set 3 or more under target, in 2 sessions in a row at the same weight. About 5–10% lighter, written to the program after the athlete's yes.
7. **Adjust (stall):** 4 sessions in a row (3 for an exercise trained once a week) with no gain in top set, estimated 1RM or total reps. This includes being stuck 1–2 reps short. Don't count a session that a gap, pain, or an unusual match explains (a second match that week, a tournament); a match the athlete plays every week is their normal and counts. Change one thing: the rep target, the variation, or about 10% lighter to build back up. In season (see "Season mode"), a lift held cleanly at the planned dose, with the same or lower `effort`, is **Hold (maintaining)**, not a stall: say it's on plan.
8. **Hold (missed target):** any set ended early, or any set after the first 1–2 reps under target.
9. **Progress:** earned under "How things move on" below.
10. Otherwise **Hold**: repeat the same prescription.

**Matches don't change the verdict.** A match the day after the next session (unless it's a light one), or a hard one the day before it, is a reason to lighten lower-body and sport-loaded work for that one session (the plan-today skill), not to hold back a step the athlete earned. The one exception is a benchmark test: see Benchmark ladders. Falling reps the day after a match are sport fatigue: don't count them as a missed target or a stall.

If the program doesn't track pain (`trackPain` is false) there are no pain levels: go by notes, skips and abandoned sessions, and treat an area as quiet when nothing in them points to it.

Always say what changes in the verdict itself: "Progress (+1 rep: 3×9 at 24 kg)", "Progress (+2.5 kg: 3×6 at 26.5 kg)", "Calibrate (try 22 kg)", "Ease off (gap: 3×8 at 20 kg)", "Adjust (stall: 4×6 instead of 3×8)". Hold means the identical prescription. A set 3 or more short that isn't set 1 or the last set falls under step 8.

Pain is logged per body area at Finish, not per exercise. Apply it only to exercises that load that area: a sore knee holds the split squat, not the bench press. When two or more exercises load the area and the note doesn't say which one bothered it, hold them all and ask.

`effort` is session RPE. A high number on a session that was meant to be moderate, with every set complete, counts against moving on: say so, and hold or move by reps rather than weight.

## Season mode

Take it from the season plan when there is one: the block running now (`season` current, or `within` during a lighter week).

- **Build:** everything can progress as below.
- **Sharpen:** main lifts can move on by weight rather than reps (fewer sets, heavier, `effort` around 8); power work progresses as below.
- **Compete:** as "In season" below.
- **Taper, lighter week or break:** no verdicts that add anything. Report what was done and hold the dose; judge again in the next block.

With no season plan, or no block now, decide it from the events and their load. Say which one you used in a line.

- **In season:** 2 or more matches or tournament days in each of the last 2 weeks, or a tournament in the next 14 days. Main lower-body and back-loaded lifts aim to hold strength: keep the dose (sets, reps and weight), keep `effort` around 7 or below, and don't push them to the top of the rep range. Upper-body and accessory work can still move on. Power and jump work stays a short primer (2 to 3 sets of 3 to 4) and doesn't progress.
- **Building:** fewer matches than that. Everything can progress as below.

The athlete can overrule the mode: an athlete who wants to build through a light season can.

## How things move on

- **Power and jump work** (throws, jumps, hops, bounds, sprints): progress by intent, height, distance or a harder version, never by adding reps. Keep 3 to 5 crisp reps per set; if quality drops, the set ends. A ladder for a hop or jump moves by its levels as usual.

- **One thing at a time** (reps, sets, weight or level), and for anything off a ladder, at most once every 1–2 weeks for that exercise. Earned twice in one week still means one step.
- **Weighted lifts (double progression).** Nextset stores one rep target, not a range, so keep the range in mind: about 5–8 reps for main lifts, 8–15 for accessories. After 2 clean sessions at the current dose (every set complete, and `effort` in line with what the session was meant to be), add 1–2 reps to the target. Once it's at the top of the range and clean for 2 sessions, add the smallest weight step and go back to the bottom of the range.
- **Weight steps.** All tool weights are kg. Barbell: 2.5 kg (5 lb). Dumbbells and machines: the next weight the athlete has. If that step is more than about 10% (6 to 8 kg dumbbells is 33%), add reps or a set first. In lb, write the exact kg of the lb weight (lb × 0.45359237, unrounded).
- **Timed holds:** add 5–10 seconds per set up to about 45–60 seconds, then a harder version or added load.
- **Bodyweight and sets of more than 12 reps:** there's no estimated 1RM, so judge by total reps across the sets.
- **Ladders:** trust the clean count in `get_athlete_context`; don't recount it from `get_logs`, which only covers 31 days a call. Suggest moving up once `cleanCount` reaches `cleanNeeded` (a guide, not a gate) and the area is quiet. `set_ladder_level` moves one level at a time. A level the athlete moved themselves (its `lastChange` has `by` set to athlete) is their choice; ask before moving it back.
- **Benchmark ladders** (a ladder with `benchmark`): progress is the levels passed, read against `norm` and `normLevel` only once a `protocol` test has been logged (until then, call them training levels). Never invent a score, a norm or a benchmark the ladder doesn't have. When a level step is ready, always ask about it, even if 2 lifts are also ready: it doesn't count as one of your 2 changes. Move the level on the athlete's yes, like any ladder; don't hold it for a separate test or say a test is done before it's logged. Testing against the norm is a separate, optional set: offer it on a day at least 48 hours before a match and not within 24–48 hours after a hard one, done as `protocol` says (the pace, the setup, the weaker side sets the level, any pain ends the test). If the test was done another way (on a flat floor instead of an incline, say), the step still counts for training, but don't read it against the norm.
- **The athlete's own doses.** Items with `doseBy: athlete` are theirs. You can suggest a step, but only change them if they ask.

## A lighter week

A planned lighter week lets fatigue clear without losing strength. Offer one, in its own line after the verdicts, when either is true:

- 4 to 8 weeks of steady building, counting build and sharpen weeks (4 to 6 if `age` is 40 or over), since the last lighter week, taper or break (`season` lastLighter; without a season plan, check the events and the logs), or
- session `effort` climbing on routine weights over the last 2 weeks, alongside poor sleep, a hard stretch at work or home, or low mood, or
- 2 or more main lifts land on Ease off (load) or Adjust (stall) in the same review.

The lighter week keeps the same exercises and roughly the same weights, cuts the sets to about half, and drops accessories and extra jump work. Matches stay as they are. Don't offer it in season when the athlete is already on maintenance doses, or during a gap: they are already training less.

- It counts as one of the 2 changes you can propose, and it replaces the per-lift Ease off (load) and Adjust (stall) changes: those wait until the week after, and are judged again then.
- Once the athlete agrees, write it now with `set_today_session` for each training day in the next 6 days, with a `coachNote` such as "Lighter week: half the sets". Never as a program edit. If they have a season plan, add the week to it as a lighter block with `set_season_plan`, keeping every other block, so the next one is counted from it. If it runs into a taper or break that's fine; if the plan refuses it, shorten nothing else and tell the user it wasn't recorded. If the lighter week runs past 6 days ahead, say so and ask the user to mention it when they next plan their week.

## Writing changes

- A change that should last (an earned step, a stall change, an ease-off for load, an ease-off for pain that keeps coming back) goes in the program with `set_program_day` or `set_ladder_level`. That changes every future week, so write it only after the user says yes. A note in the log ("use 55 kg from now on") is a request, not that yes: bring it up, offer the change, and wait for their answer in this chat.
- `set_program_day` rewrites the whole day. Read the day first with `get_today` on a coming date that plays it from the program: not a date with a coach session already written, and not one the athlete has tweaked (`tweak`) or made their own (`owned`). For a tweaked item, use the `planned` dose inside its `tweak`, not `prescription`, which is only that day's dose. Send the day back with only the one item changed, and leave athlete-dosed and laddered items as they are (a laddered item has no prescription of its own). Changing an athlete-dosed item clears its `doseBy` mark.
- A change for one day (a gap, a match nearby, a bad night, trying one pain change) goes in that day's session with the plan-today skill. Don't put a one-day change in the program.
- Tell the user what you wrote, in a line.

## Check-in

When the athlete has just finished, reply in 3 sentences at most: how today went, the one thing that matters with its reason, and a question if you have one. The question already asks for their yes, so don't add that nothing has changed or will change until they answer. Leave out that you read the log, and any other exercise's step.

1. Read today's logs (`get_logs` for today) and the context.
2. If something in today's log has no reason (a skipped set, a set ended early, an area at 2/10 or more with no note), ask about that one thing while it's fresh.
3. Otherwise, if one exercise earned its next step today and its areas were quiet (0–1/10, or nothing in the notes if pain isn't tracked), offer that **one** step and write it only after they agree. If an area that loads it was at 2/10 or more, wait: pain is judged by how it feels the next morning, so say you'll look at it next time. On a benchmark ladder, read today against the norm only if the athlete did the `protocol` test today, at least 48 hours before a match and not within 24–48 hours after a hard one; otherwise the step still counts for training.
4. If they say where they felt an exercise or what went wrong ("felt the deadlift in my lower back"), find the matching fix in its guide (`list_exercises` with `ids`) and give it in one line; the next session's cue for that exercise should use it.
5. Don't give a full report, change other days' sessions (except for numbness or weakness: offer those changes), or plan around today's tiredness here. That belongs to the plan-today skill.

## Notes

- Don't change the program or ladders without the user's yes.
- If the logs are thin or missing, say so rather than filling the gap.
- The numbers here are defaults. The athlete's own rules, the program's rules and the server's safety guidance come first.
