---
name: build-program
description: Build or change the user's whole Nextset training program, such as a new split, a program from an article or video, or a change to every future week ("swap Bulgarian split squats on every leg day"). Use when the user wants a new program, standing changes to their weekly days, new program goals or rules, a personal rule like "no overhead pressing this month", or to import a plan into Nextset.
---

# Build or change a program

The user wants their program in Nextset built or changed for every week going forward. Program edits change every future week, so outline first and write after the user agrees.

## Steps

1. **Read context first.** Call `get_athlete_context` for the current program, days, goals, rules, ladders and equipment.
2. **Outline the change.** Write a short plan in the chat: the days, the main exercises on each, sets and reps, and anything that changes from today's program. Ask the user to confirm or adjust.
3. **Pick real exercises.** Use `list_exercises` to match names in the library. Add a missing one with `add_exercise`.
4. **Write it after the user agrees.**
   - Add or change days with `set_program_day` (`create: true` adds a new day). Remove a day with `remove_program_day`, and order days with `set_program_day_order`.
   - Set the weekly schedule with `set_program_week`.
   - Set the name and summary with `set_program_info`.
   - Add goals, ladders and rules with `set_program_goal`, `set_program_ladder` and `set_program_rule` (and their `remove_` tools).
5. **Read it back.** Call `get_athlete_context` again and tell the user what the program now looks like.

## Notes

- Editing a preset program makes a custom copy; say so if the user started from a preset.
- On the empty "Build with your coach" program, the other program tools are refused until a day is scheduled with `set_program_day` (`create: true` and `weekdays`), so start there.
- For a personal standing rule ("no overhead pressing this month"), use `set_athlete_rule` and `remove_athlete_rule`; no program edit is needed.
- For a change to one date only, use the plan-today or plan-around-games skill instead.
- Respect the athlete's own rules, and follow the server's safety guidance if the user mentions pain or injury.
