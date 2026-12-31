---
name: plan-week
description: Plan the user's coming Nextset training week around their calendar, matches, games, tournaments, court or field sessions, coach sessions, travel, recovery and how they feel. Use when they ask to plan their week, say "what should this week look like", run the week command, start a new week of training, mention an upcoming match or trip, or ask to keep a day light, add a rest day or move a workout this week.
---

# Plan the week

A good coach plans the week before it starts. One short chat here sets up every training day in Nextset, so on each day the athlete can just open the app and tap Start, without asking again. The sport comes first: gym days are placed so they don't cost the athlete their matches.

For one event or one change ("match on Saturday, keep Friday light", "move Thursday's workout", "add a rest day Sunday"), take the quick path at the end instead of planning the whole week.

**If Nextset isn't connected.** If you have no Nextset tools, or a call says the user has to sign in, don't stop there, and don't write a plan as if it were saved. Tell them in two lines how to connect: in Claude, open Customize, then Connectors, choose Nextset, connect it and sign in. If it isn't listed in the phone app, do this once on the Claude website. In Claude Code, run /mcp, choose nextset and sign in. They can create their account on that screen and don't need the app first. Ask them to tell you when it's done, and in the same message ask the few questions listed for a new user below, so no time is lost. If they name a heart condition, chest pain, fainting, pregnancy or recent surgery, ask them to check with a clinician before any training, in the chat too. Then carry on with what they asked for. If they'd rather not connect, help in the chat and say that nothing was saved in Nextset.

**If the context has `appSetup`,** no phone has signed in to this account yet. Follow what it says, and make your first message one short set of questions: whether they already use the Nextset app, what they're training for (a sport or a goal) and whether they've lifted weights before, which days they can train and for how long, what equipment they have, any matches this week, and whether anything hurts or a health problem limits them. Skip what they already told you, add their city only if you can't tell their time zone, and leave out this skill's other questions until the week is saved. The app has it when they sign in.

## Steps

1. **Read context first.** Call `get_athlete_context` for the program, its summary and weekly schedule, rules, events and their load, ladders, the last 14 days of training, readiness, the athlete's goals (profile goals and program goals), their `age`, and the `season` plan: the block running this week, the next one and any A event coming up.
2. **Read the calendar.** If the user has a calendar connected in Claude, read the next 7 days, and the last 7 for anything that wasn't recorded. Look for matches, tournaments, league nights, lessons, court or field bookings, travel and very late nights. If no calendar is connected, ask the user to list this week's matches and sessions in one message. Don't guess events from vague titles: ask.
3. **Ask what you need about the sport, in one message.** For each match or session this week that has no load yet: the format (for example casual hit, drills, doubles, competitive singles, tournament) and roughly how long. For each one last week with no effort recorded: how hard it was, 0 to 10, and anything that felt beaten up. Ask also how they feel today, and whether anything big is going on at work or home this week, in one line. Keep this to one short message, and skip anything the user already told you.
4. **Record the events the user confirmed.** These are facts, not plan changes, so they can be written now. Call `upsert_events` with each event's kind, date and `load` (format, minutes, effort once played, and a short note such as "served a lot" or "hard court"). Update an existing event by its id rather than adding a duplicate; a `load` you send updates only the fields in it. An event the athlete made in the app can't be changed here: keep its details in the chat and don't add a duplicate. Casual play the athlete mentions in passing (a rally, a friendly game) is light play: ask before saving it as an event, and leave it out if they say no. Either way, the light-match rules still apply to that day.
5. **Decide the mode for this week from the season plan.** Use the block running this week (`season` current; during a lighter week, `within` is the block around it):
   - **Build:** strength days can progress as the review-progress skill says.
   - **Sharpen:** about 2 strength days, fewer sets and heavier, power and speed work first in the session.
   - **Compete:** strength is maintenance: main lower-body and back-loaded lifts keep their current dose at an effort around 7 out of 10 at most, at least one heavy session in the week (2 if `age` is 40 or over), accessories are the first thing to drop in a busy week, and power work is a short primer.
   - **Taper** (the days before an A event) or **lighter week:** same days, same exercises and weights, about half the sets, accessories and extra jump work out. Never lighten the weights for a taper.
   - **Break:** little or no lifting; mobility, other sport or rest, as the athlete likes.
   With no season plan, or no block this week, fall back to counting matches: **in season** (treat as compete) is 2 or more matches or tournament days in each of the last 2 weeks, or a tournament in the next 14 days; otherwise **building**. Then offer once to plan their season with the plan-season skill.
   Tell the user which mode you used and why, in one line. They can overrule it. A tournament with priority A that has no taper before it in the plan is worth one line: offer to add one.
6. **Place the training days.** Use the program's days and the athlete's rules (their own and the program's) and these defaults:
   - The hardest lower-body or full-body strength day goes at least 2 days before a competitive match or tournament, and not the day after a hard or long one (effort 7 or more, about 2 hours or more, or 90 minutes or more in real heat).
   - Before using the match rules, work out the dates: for a Tuesday match, two days before is Sunday and the day before is Monday. Saturday is 3 days out, so that match changes nothing there.
   - Near a match, keep the weights, and have every set stop with about 3 good reps left (say so in the `coachNote`): this covers the 2 days before a match and the day after a hard one. If nothing else on that day changes, say it in the chat instead of rewriting the day. If two match rules fall on one day, follow the stricter one.
   - Two days before a match: the planned sets, no new exercises, and jumps only as a short primer.
   - The day before a match: no jumps, and lower-body work one set lighter at the same weight (or left out if the athlete prefers); upper body as planned. Before a light match (casual, under 90 minutes, and usually rated 4 or below if rated) leg work keeps its sets, still with no jumps. The day of a match: the program's warm-up or a "before you play" session if it has one.
   - The day after a hard match: recovery mobility, upper body, or rest. If leg work can't move to another day, one set fewer and no jumps. After hard or long play on 2 or more days in a row, no leg work.
   - If the athlete can't say how long or hard a match is or was, treat singles tennis and tournaments as hard and casual doubles as light, and say that you assumed it.
   - Power and jump work goes on fresh days, early in the session, never the day after a hard match, and not on a day with hard court or field play unless it's hours apart from it.
   - If `age` is 40 or over, aim for 48 to 72 hours between jump or heavy lower-body days, as a default the athlete can overrule.
   - A stressful week at work or home counts like a poor night: a reason to make the hardest day a little lighter, and a good week for a lighter week if one is due.
   - A benchmark ladder (a ladder with `benchmark` in the context) steps up on the athlete's yes like any ladder. If they want the optional norm test, done as `protocol` says, put it at least 48 hours before a match and not within 24–48 hours after a hard one.
   - With 2 or fewer training days in a busy week, keep the main lifts and drop accessories rather than squeezing in more sessions.
   - Readiness over the last several days is context: a run of short nights, or HRV below and resting heart rate above the usual range for several days, is a reason to make the first hard day of the week a little lighter. One reading isn't.
7. **Propose the week, then wait.** Show it day by day, one short line each: the date, what plays (program day, lighter version, mobility, rest) and why when it changes. Ask the user to confirm or adjust. Write no training change yet.
8. **Write it after the user agrees.**
   - A different program day on a date: `set_day_routine` (up to 13 days ahead). This includes a routine in `unscheduledDays` (on no weekday, with its saved doses) that the athlete wants this week: keep its doses unless they ask otherwise, and put it on a date with no other program day, or one where they want it instead of that day.
   - A lighter or changed session: `set_today_session` (today through 6 days ahead), with a short `coachNote` saying why, such as "Match tomorrow: one set less on legs, no jumps, stop with 3 good reps left". Give its new or technical exercises a teaching `cue` as the plan-today skill's cue check describes. If Health data was a reason for it and the user agreed, set `healthAdjusted`.
   - A rest day: `set_rest_day`, only when the user asked for one or agreed to it.
   - Leave alone any day that already plays the right thing.
9. **Read the week back.** Call `get_today` for each changed date and confirm the week in a few short lines. Mention that each day is ready in Nextset, so they can open the app and start without asking.

## Quick path: one match or one change

1. Read context (step 1). Record the event with `upsert_events` (step 4): kinds are `match`, `tournament`, `coach_session`, `travel`, `rest` and `other`. Check for an event on that date first so you update it rather than add a duplicate; an event the athlete made in the app can't be changed here. After a match is played, ask how hard it was (0 to 10) and send that effort in its `load`.
2. Apply the placement rules in step 6 to the days around it only: the two days before (for a Tuesday match, Sunday and Monday), the day after, and the hardest day if it now sits less than 2 days before the match. Leave every other day as it is.
3. Say what you'd change in a line or two and write it after the user agrees (step 8). A change the user asked for in plain words ("keep Friday light") is their yes for that change.
4. Read back the changed dates with `get_today`.

"Just this week" means one-date changes with `set_today_session`, `set_day_routine` and `set_rest_day`, never a program edit. To undo a rest day, cancel its event with `upsert_events`.

## Notes

- This changes this week only. A change to every future week goes through the build-program skill, and a change to the season's blocks through the plan-season skill.
- Sessions for days 7 to 13 ahead can't be written yet: move the program day with `set_day_routine` now, and adjust the dose when that day is within 6 days.
- If the user mentions pain, follow the server's safety guidance before placing anything.
- Health data never changes a session by itself: suggest, and write only after the user agrees.
- Ask before any change the user didn't request, such as a rest day or moving a hard session.
- If a lighter week is due (the season plan has one this week, the program summary says so, or the user says they agreed one), propose it: same exercises and roughly the same weights, about half the sets, accessories and extra jump work out. Once it's written, add it to the season plan as a lighter block with `set_season_plan` (keep every other block as it is), so the next one is counted from it. If it runs into a taper or break that's fine; if the plan refuses it, shorten nothing else and tell the user it wasn't recorded.
- Don't promise results on court. Explain choices in training terms, like "keeps your legs fresh for Saturday".
