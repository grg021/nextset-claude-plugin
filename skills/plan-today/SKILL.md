---
name: plan-today
description: Plan or change one day's Nextset workout, today or any day in the coming week. Use when the user wants a session shortened to fit their time ("I only have 30 minutes"), made lighter or harder, adjusted for a sore or tired day, an exercise swapped for one day only, or a fresh session written for a specific day in their Nextset app.
---

# Plan one day's session

The user wants one day's workout changed in Nextset. Nextset plays the session exactly as written, so the result of this skill is one `set_today_session` write the user can open and start.

**If Nextset isn't connected.** If you have no Nextset tools, or a call says the user has to sign in, don't stop there, and don't write a plan as if it were saved. Tell them in two lines how to connect: in Claude, open Customize, then Connectors, choose Nextset, connect it and sign in. If it isn't listed in the phone app, do this once on the Claude website. In Claude Code, run /mcp, choose nextset and sign in. They can create their account on that screen and don't need the app first. Ask them to tell you when it's done, and in the same message ask the few questions listed for a new user below, so no time is lost. Then carry on with what they asked for. If they'd rather not connect, help in the chat and say that nothing was saved in Nextset.

**If the context has `appSetup`,** no phone has signed in to this account yet. Follow what it says, and make your first message one short set of questions: whether they already use the Nextset app, what they're training for (a sport or a goal) and whether they've lifted weights before, how long they have, what equipment they have, and whether anything hurts or a health problem limits them. Skip what they already told you, add their city only if you can't tell their time zone, and leave out this skill's other questions until the workout is saved. Make it theirs, not a generic one: choose the main exercises for what their sport or goal needs, fit the difficulty to their experience, start light, and tell them in one line how it serves what they're training for. The app has it when they sign in.

## Steps

1. **Read context first.** Call `get_athlete_context` for the athlete's program, rules, ladders, bests, events and their load, readiness, recent training, their `age` and the `season` block running on that date. Then call `get_today` for the date you're changing to see what's already planned and whether that session has started. A routine the athlete names may be one of `unscheduledDays` (on no weekday). Casual play the athlete mentions in passing (a rally, a friendly game) is light play: ask before saving it as an event, and leave it out if they say no. Either way, the light-match rules still apply to that day.
2. **Check the date.** `set_today_session` takes a `date` from today through 6 days ahead, in the athlete's time zone. It is refused once that day's session has started, finished or been abandoned, and on a rest day until the rest event is cancelled. If it's refused, tell the user why and offer what still works: another date, or logging what they did with `log_sets`.
3. **Ask how they feel, before any numbers.** Unless the user already said, or the ask is only about time or equipment, ask one short question: energy, soreness, any joint or tendon that's bothering them, and whether it's been a stressful few days. Don't open with their HRV or sleep: a number can talk someone into feeling tired.
4. **Weigh readiness, and ease the whole session only when signals agree.** Look at three signals:
   - **Feel:** low energy, unusual soreness or a very stressful few days in what they just told you.
   - **Body data:** in readiness, several days of HRV below or resting heart rate above their usual range, or 2 or more short nights in a row. One night outside the range doesn't count.
   - **Recent sport:** a hard or long match or session yesterday (an event's load, or a workout in readiness).
   Suggest easing the session only when 2 of the 3 point the same way. The match rules in step 8 apply on their own, without a second signal. If the user says they feel ill or unusually drained, offer the lighter version or rest anyway; it's their call. Pain beats everything: a sore joint or tendon is a reason to change what loads it, even with perfect numbers. When readiness changed your suggestion, say so, and after the user agrees set `healthAdjusted` on the write.
5. **Work out the change.** Keep what the user didn't ask to change. For a time limit, keep the main lifts and trim accessories, sets or rest before dropping the main work. Keep a short warm-up: trim it, never drop it to save time.
   - **In a taper or lighter week** (the season block on that date), the day is already light: about half the sets at the same weights, no accessories or extra jumps. Don't cut it further unless pain or the 2-of-3 rule says so, and don't lighten the weights. The halved sets already cover the match rules' set cut; the jumps still come out the day before a match.
   - **To make a day lighter,** cut volume first: one set fewer per lift, and less jumping and slow lowering work, keeping the working weight. Lower the weight only for pain, after a gap (step 8), or when the user asks.
   - **On a borderline day,** offer two versions in one line, the planned session or a lighter one with one set fewer per lift, and let the user pick.
   - **Push back gently.** If the user wants to skip hard work with no pain, no match tomorrow and nothing hard yesterday, offer a shorter version first ("2 good sets instead of 3") and say why it helps their goal. It's their call; never push through pain.
6. **Apply the athlete's rules yourself.** The server stores the session as written and does not apply the athlete's rules, cap load or adjust for pain. Follow every rule from `get_athlete_context` (for example "no overhead pressing") in what you write.
7. **Pick real exercises.** Use exercises already in the session or from `list_exercises`. A search result with `added: false` can go straight into the session: saving it adds the exercise. Make a new exercise with `add_exercise` only if nothing in the full library fits.
8. **Set targets from recent history.** For each loaded exercise, read its last sessions in `get_logs` (not `get_exercise_stats` alone, which hides ended-early sets, skips and notes):
   - By default, keep the planned dose (what `get_today` shows for that day). If the athlete missed it last time (sets ended early or under target), don't raise anything. Don't use a one-day session to slip in a progression: moving on goes through the review-progress skill and the program.
   - Lighter for today when the athlete asked; after a gap of 10 days or more (14 if they usually train it once a week), restarting a little below where they stopped, or with one set fewer at the same weight if the gap was filled with matches or a tournament; near a match (next point); or when a tracked area that loads the exercise is above 3/10.
   - **Near a match,** keep the weights, and have every set stop with about 3 good reps left (say so in the `coachNote`). If two of these apply, follow the stricter one:
     - **Match tomorrow:** one set fewer on lower-body work, no jumps. Before a light match (casual, under 90 minutes, and usually rated 4 or below if rated) keep the leg sets, still with no jumps.
     - **Match in 2 days** (count by date: for a Tuesday match that's Sunday; Saturday is 3 days out, so this doesn't apply): the planned sets, no new exercises, and jumps only as a short primer (up to 3 sets of 3 to 5).
     - **Hard match yesterday** (effort 7 or more, about 2 hours or more, or 90 minutes or more in real heat): offer to move the leg work to another day (plan-week skill); if it stays, one set fewer on lower-body work. No jumps, and you may drop one set from pressing to spare the hitting shoulder. After hard or long play on 2 or more days in a row, no leg work. An easier match yesterday changes nothing by itself.
     - **Length or effort missing** for yesterday's match, or the format or length for the next one: ask once. With no answer, treat singles tennis and tournaments as hard and casual doubles as light, and say that you assumed it.
   - A benchmark ladder (`benchmark` in the context) steps up on the athlete's yes like any ladder. Its optional norm test, done as `protocol` says, goes at least 48 hours before a match and not within 24–48 hours after a hard one.
   - A new exercise gets a conservative starting weight; say in the `coachNote` that it's a first guess to adjust.
   - Items with `doseBy: athlete` keep their dose unless the athlete asks.
9. **Give every exercise that needs it a teaching cue.** The athlete reads a prescription's `cue` under the exercise while they work, so it should teach the movement, not repeat the numbers. Check each exercise in the session:
   - It needs a cue when it's new to the athlete (no logs), technical (loaded squats, hinges, presses and rows, single-leg work, jumps, throws, rotational power), or it loads an area with recent pain or a note.
   - Read the guides of those exercises in one call: `list_exercises` with `ids`. Each guide has `cues` (what a coach says mid-set) and `fixes` (something the athlete might notice, and the cue that fixes it).
   - Pick one: the main cue, or the fix that matches what the athlete told you ("knee felt it last time" on a goblet squat: "Push your knees out over your little toes"). Write it in plain words, with no anatomy or muscle terms, pointing at the floor, the bar or an image where you can, and keep it under about 70 characters (shorten a fix if needed).
   - Side order and other logistics go in the `coachNote`. A hold length the set needs can lead the cue ("5 s holds; push the floor away"), and so can a rep range the program's day already shows there ("8–12 reps; elbows to your back pockets").
   - An exercise with `hasGuide: false` gets a guide with cues first, with `update_exercise`. For one with `added: false`, the guide lookup finds nothing yet: write the cue in its prescription from the steps in the search result. Its guide can wait until the session is saved.
10. **Write it once.** Call `set_today_session` with the `date`, the full session, `timeBudgetMinutes` when the user gave a time, and a short `coachNote` saying what changed and why, in plain words. Lead with the reason in one line, since the app shows the first line on the Coach tab as the coach's note for the week. When a match or tournament shaped the session, name it with its day and format: "Lower body light for Saturday's 2 h singles."
11. **Tell the user** what changed in a line or two, and that it's ready to start in Nextset on that day. Mention anything the result lists in `changes` or `noWeight`.

## Notes

- This changes one date only. For "every leg day" or "from now on", use the build-program skill instead. For a match or trip this week, use the plan-week skill.
- To play a different program day on a date instead of writing a new session, use `set_day_routine` (see the plan-week skill).
- If the user mentions pain, follow the server's safety guidance before changing anything.
- Ask before adding a rest day or changing the program when the user didn't ask for that.
- To lay out the whole week around matches, use the plan-week skill.
