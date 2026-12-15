---
name: plan-around-games
description: Fit the user's Nextset training week around matches, games, tournaments, coach sessions or travel. Use when they mention an upcoming match or game, a tournament, a trip, or ask to keep a day light, add a rest day, or move a workout this week.
---

# Plan around games and the week ahead

The user has something on their calendar (a match, a tournament, a coach session, travel) and wants training to fit around it. The plan lives in Nextset, so the result is events and day changes the user can see in the app.

## Steps

1. **Read context first.** Call `get_athlete_context` for the program, rules and what's coming up this week.
2. **Record the event.** Call `upsert_events` with the right kind (`match`, `tournament`, `coach_session`, `travel`, `rest` or `other`) and its date. Check for an existing event on that date first so you update it rather than add a duplicate. For a match or session, add its `load` when you know it: the format (for example doubles or competitive singles) and roughly how long. After it's played, ask how hard it was (0 to 10) and send that effort in the load; the fields you leave out stay as they were.
3. **Adjust only the days that need it.**
   - Make a day lighter or different with `set_today_session` (any date from today through 6 days ahead).
   - Make one date play a different day from the program (up to 13 days ahead) with `set_day_routine`. The weekly schedule stays as it is.
   - Add a rest day with `set_rest_day` only when the user asked for one, or after they agree to your suggestion.
4. **Read the week back.** Call `get_today` for each changed date and tell the user what the week now looks like, day by day, in a few short lines.

## Notes

- "Just this week" means one-date changes with `set_day_routine` and `set_rest_day`, never a program edit.
- To undo a rest day, cancel its event with `upsert_events`.
- Ask before any change the user didn't request, such as a rest day or moving a hard session.
- To plan the whole coming week from the calendar, use the plan-week skill.
