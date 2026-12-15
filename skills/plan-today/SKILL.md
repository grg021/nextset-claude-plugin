---
name: plan-today
description: Plan or change one day's Nextset workout, today or any day in the coming week. Use when the user wants a session shortened to fit their time ("I only have 30 minutes"), made lighter or harder, adjusted for a sore or tired day, an exercise swapped for one day only, or a fresh session written for a specific day in their Nextset app.
---

# Plan one day's session

The user wants one day's workout changed in Nextset. Nextset plays the session exactly as written, so the result of this skill is one `set_today_session` write the user can open and start.

## Steps

1. **Read context first.** Call `get_athlete_context` for the athlete's program, rules, ladders, bests, events and recent training. Then call `get_today` for the date you're changing to see what's already planned and whether that session has started.
2. **Check the date.** `set_today_session` takes a `date` from today through 6 days ahead, in the athlete's time zone. It is refused once that day's session has started, finished or been abandoned, and on a rest day until the rest event is cancelled. If it's refused, tell the user why and offer what still works: another date, or logging what they did with `log_sets`.
3. **Work out the change.** Keep what the user didn't ask to change. For a time limit, keep the main lifts and trim accessories, sets or rest before dropping the main work.
4. **Apply the athlete's rules yourself.** The server stores the session as written and does not apply the athlete's rules, cap load or adjust for pain. Follow every rule from `get_athlete_context` (for example "no overhead pressing") in what you write.
5. **Pick real exercises.** Use exercises already in the session or from `list_exercises`. Add a new exercise with `add_exercise` only if nothing in the library fits.
6. **Set targets from recent history.** For each loaded exercise, read its last sessions in `get_logs` (not `get_exercise_stats` alone, which hides ended-early sets, skips and notes):
   - By default, keep the planned dose (what `get_today` shows for that day). If the athlete missed it last time (sets ended early or under target), don't raise anything. Don't use a one-day session to slip in a progression: moving on goes through the review-progress skill and the program.
   - Lighter for today when the athlete asked; after a gap of 10 days or more (14 if they usually train it once a week), restarting a little below where they stopped; with a match in the next 2 days or one played the day before (lighten lower-body load or drop a set); or when a tracked area that loads the exercise is above 3/10.
   - A new exercise gets a conservative starting weight; say in the `coachNote` that it's a first guess to adjust.
   - Items with `doseBy: athlete` keep their dose unless the athlete asks.
7. **Write it once.** Call `set_today_session` with the `date`, the full session, `timeBudgetMinutes` when the user gave a time, and a short `coachNote` saying what changed and why, in plain words.
8. **Tell the user** what changed in a line or two, and that it's ready to start in Nextset on that day. Mention anything the result lists in `changes` or `noWeight`.

## Notes

- This changes one date only. For "every leg day" or "from now on", use the build-program skill instead.
- To play a different program day on a date instead of writing a new session, use `set_day_routine` (see the plan-around-games skill).
- If the user mentions pain, follow the server's safety guidance before changing anything.
- Ask before adding a rest day or changing the program when the user didn't ask for that.
