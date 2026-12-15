---
name: build-program
description: Build or change the user's whole Nextset training program, such as a new split, a program from an article or video, or a change to every future week ("swap Bulgarian split squats on every leg day"). Use when the user wants a new program, standing changes to their weekly days, new program goals or rules, a personal rule like "no overhead pressing this month", or to import a plan into Nextset.
---

# Build or change a program

The user wants their program in Nextset built or changed for every week going forward. Program edits change every future week, so outline first and write after the user agrees.

## Steps

1. **Read context first.** Call `get_athlete_context` for the current program, days, goals, rules, ladders and equipment.
2. **Agree the goals first** (for a new program, or when the profile has no goals). Ask in one message: their sport and level, what they want to work on (for example a stronger serve, quicker first step, a back that feels good to play on, staying ready all season), how many days a week they can train and how long, and when their season or next big event is.
   - Turn each goal into 2 or 3 **training pillars**: the qualities the program trains for it. For example, a stronger serve: rotation through the upper back, shoulder strength for the back of the shoulder, rotational power. A back that feels good to play on: hip mobility, trunk strength that resists arching and twisting, hinge strength.
   - Show the goal and its pillars in a line each and let the user adjust them.
   - Store them with `update_profile` as `goals`, one line per goal with its pillars, so every later chat sees them.
   - Use `set_program_goal` only for a measurable benchmark the athlete will actually test (a hold time, reps or a weight on one exercise). If the program still carries a goal from a preset that no longer fits, offer to remove it.
   - Promise no results on court or about pain. Talk about what the program trains, not what it will fix. If they have pain now, follow the server's safety guidance before building around it.
3. **Outline the change.** Write a short plan in the chat: the days, the main exercises on each, sets and reps, which pillar each main exercise serves, and anything that changes from today's program. Put power and jump work early in a session, after the warm-up. Ask the user to confirm or adjust.
4. **Pick real exercises.** Use `list_exercises` to match names in the library. Add a missing one with `add_exercise`.
5. **Write it after the user agrees.**
   - Add or change days with `set_program_day` (`create: true` adds a new day). Remove a day with `remove_program_day`, and order days with `set_program_day_order`.
   - Set the weekly schedule with `set_program_week`.
   - Set the name and summary with `set_program_info`.
   - Add goals, ladders and rules with `set_program_goal`, `set_program_ladder` and `set_program_rule` (and their `remove_` tools).
6. **Read it back.** Call `get_athlete_context` again and tell the user what the program now looks like.

## Notes

- Editing a preset program makes a custom copy; say so if the user started from a preset.
- On the empty "Build with your coach" program, the other program tools are refused until a day is scheduled with `set_program_day` (`create: true` and `weekdays`), so start there.
- For a personal standing rule ("no overhead pressing this month"), use `set_athlete_rule` and `remove_athlete_rule`; no program edit is needed.
- For a change to one date only, use the plan-today or plan-around-games skill instead. To lay out one week around matches, use the plan-week skill.
- Respect the athlete's own rules, and follow the server's safety guidance if the user mentions pain or injury.
