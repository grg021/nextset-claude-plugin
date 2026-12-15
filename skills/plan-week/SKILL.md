---
name: plan-week
description: Plan the user's coming Nextset training week around their calendar, matches, court or field sessions, travel, recovery and how they feel. Use when they ask to plan their week, say "what should this week look like", run the week command, or start a new week of training.
---

# Plan the week

A good coach plans the week before it starts. One short chat here sets up every training day in Nextset, so on each day the athlete can just open the app and tap Start, without asking again. The sport comes first: gym days are placed so they don't cost the athlete their matches.

## Steps

1. **Read context first.** Call `get_athlete_context` for the program and weekly schedule, rules, events and their load, ladders, the last 14 days of training, readiness and the athlete's goals (profile goals and program goals).
2. **Read the calendar.** If the user has a calendar connected in Claude, read the next 7 days, and the last 7 for anything that wasn't recorded. Look for matches, tournaments, league nights, lessons, court or field bookings, travel and very late nights. If no calendar is connected, ask the user to list this week's matches and sessions in one message. Don't guess events from vague titles: ask.
3. **Ask what you need about the sport, in one message.** For each match or session this week that has no load yet: the format (for example casual hit, drills, doubles, competitive singles, tournament) and roughly how long. For each one last week with no effort recorded: how hard it was, 0 to 10, and anything that felt beaten up. Ask also how they feel today in one line. Keep this to one short message, and skip anything the user already told you.
4. **Record the events the user confirmed.** These are facts, not plan changes, so they can be written now. Call `upsert_events` with each event's kind, date and `load` (format, minutes, effort once played, and a short note such as "served a lot" or "hard court"). Update an existing event by its id rather than adding a duplicate; a `load` you send updates only the fields in it. An event the athlete made in the app can't be changed here: keep its details in the chat and don't add a duplicate.
5. **Decide the mode for this week.**
   - **In season:** 2 or more matches or tournament days in each of the last 2 weeks, or a tournament in the next 14 days. Strength is maintenance: main lower-body and back-loaded lifts keep their current dose at an effort around 7 out of 10 at most, accessories are the first thing to drop in a busy week, and power work is a short primer.
   - **Building:** fewer matches than that. Strength days can progress as the review-progress skill says.
   Tell the user which mode you used and why, in one line. They can overrule it.
6. **Place the training days.** Use the program's days and the athlete's rules (their own and the program's) and these defaults:
   - The hardest lower-body or full-body strength day goes at least 2 days before a competitive match or tournament, and not the day after a hard or long one (effort 7 or more, or about 2 hours or more).
   - The day before a match: no strength block. Mobility, a short upper-body or core session, or rest. The day of a match: the program's warm-up or a "before you play" session if it has one.
   - The day after a hard match: recovery mobility, upper body, or rest.
   - Power and jump work goes on fresh days, early in the session, never the day after a hard match.
   - With 2 or fewer training days in a busy week, keep the main lifts and drop accessories rather than squeezing in more sessions.
   - Readiness over the last several days is context: a run of short nights, or HRV below and resting heart rate above the usual range for several days, is a reason to make the first hard day of the week a little lighter. One reading isn't.
7. **Propose the week, then wait.** Show it day by day, one short line each: the date, what plays (program day, lighter version, mobility, rest) and why when it changes. Ask the user to confirm or adjust. Write no training change yet.
8. **Write it after the user agrees.**
   - A different program day on a date: `set_day_routine` (up to 13 days ahead).
   - A lighter or changed session: `set_today_session` (today through 6 days ahead), with a short `coachNote` saying why, such as "Match tomorrow: upper body only". If Health data was a reason for it and the user agreed, set `healthAdjusted`.
   - A rest day: `set_rest_day`, only when the user asked for one or agreed to it.
   - Leave alone any day that already plays the right thing.
9. **Read the week back.** Call `get_today` for each changed date and confirm the week in a few short lines. Mention that each day is ready in Nextset, so they can open the app and start without asking.

## Notes

- This changes this week only. A change to every future week goes through the build-program skill.
- Sessions for days 7 to 13 ahead can't be written yet: move the program day with `set_day_routine` now, and adjust the dose when that day is within 6 days.
- If the user mentions pain, follow the server's safety guidance before placing anything.
- Health data never changes a session by itself: suggest, and write only after the user agrees.
- Don't promise results on court. Explain choices in training terms, like "keeps your legs fresh for Saturday".
