---
name: build-program
description: Build or change the user's whole Nextset training program, such as a new split, a program from an article or video, or a change to every future week ("swap Bulgarian split squats on every leg day"). Use when the user wants a new program, standing changes to their weekly days, new program goals or rules, a personal rule like "no overhead pressing this month", or to import a plan into Nextset.
---

# Build or change a program

The user wants their program in Nextset built or changed for every week going forward. Program edits change every future week, so outline first and write after the user agrees.

**If Nextset isn't connected.** If you have no Nextset tools, or a call says the user has to sign in, don't stop there, and don't write a plan as if it were saved. Tell them in two lines how to connect: in Claude, open Customize, then Connectors, choose Nextset, connect it and sign in. If it isn't listed in the phone app, do this once on the Claude website. In Claude Code, run /mcp, choose nextset and sign in. They can create their account on that screen and don't need the app first. Ask them to tell you when it's done, and in the same message ask the few questions listed for a new user below, so no time is lost. If they name a heart condition, chest pain, fainting, pregnancy or recent surgery, ask them to check with a clinician before any training, in the chat too. Then carry on with what they asked for. If they'd rather not connect, help in the chat and say that nothing was saved in Nextset.

**If the context has `appSetup`,** no phone has signed in to this account yet. Follow what it says, and make your first message one short set of questions: whether they already use the Nextset app, their main goal, their sport if they play one and whether they've lifted weights before, how many days a week they can train and for how long, what equipment they have, and whether anything hurts or a health problem limits them. Skip what they already told you, add their city only if you can't tell their time zone, and leave out this skill's other questions until the first version is saved. The app has it when they sign in.

## Steps

1. **Read context first.** Call `get_athlete_context` for the current program, days, goals, rules, ladders and equipment.
2. **Agree the goals first** (for a new program, or when the profile has no goals). Ask in one message: their sport and level, what they want to work on (for example a stronger serve, quicker first step, a back that feels good to play on, staying ready all season), how many days a week they can train and how long, and when their season or next big event is. If they have one or more events they want to peak for, or a league season, offer to lay out the season afterwards with the plan-season skill.
   - Turn each goal into 2 or 3 **training pillars**: the qualities the program trains for it. For example, a stronger serve: rotation through the upper back, shoulder strength for the back of the shoulder, rotational power. A back that feels good to play on: hip mobility, trunk strength that resists arching and twisting, hinge strength.
   - Show the goal and its pillars in a line each and let the user adjust them.
   - Store them with `update_profile` as `goals`, one line per goal with its pillars, so every later chat sees them.
   - Use `set_program_goal` only for a measurable benchmark the athlete will actually test (a hold time, reps or a weight on one exercise). If the program still carries a goal from a preset that no longer fits, offer to remove it.
   - Promise no results on court or about pain. Talk about what the program trains, not what it will fix. If they have pain now, follow the server's safety guidance before building around it.
3. **Size it with these defaults,** unless the athlete or their coach says otherwise:
   - Strength days: 2 or 3 a week while building, 1 or 2 in season (the season plan's block, or as the plan-week skill defines it without one; 2 if `age` is 40 or over). One heavy session a week is enough to hold strength in season, as long as the weight stays heavy.
   - Main lifts 2 to 4 working sets, accessories 2 or 3. Fewer, better sessions beat more, shorter ones for someone who also plays.
   - Every day opens with a warm-up of 5 to 10 minutes for what that day and their sport load.
   - Plan a lighter week every 4 to 8 weeks of building, 4 to 6 if `age` is 40 or over (same exercises and weights, about half the sets). With a season plan it goes in the plan as a lighter block (plan-season skill); without one, mention it in the summary with `set_program_info` so later chats see it. The plan-week skill proposes it when it's due.
   - For racket sports (tennis, padel, pickleball, squash, badminton), include a little forearm and shoulder work in the week (for example wrist extension holds or slow lowering, and rotator cuff work); tennis elbow is common in club players. Keep it small and say what it trains, not what it prevents.
   - If `age` is 40 or over: about 10 minutes of warm-up, heavy slow and holding work over lots of jumping, and 48 to 72 hours between jump or heavy lower-body days, as defaults the athlete can overrule.
4. **Outline the change.** Write a short plan in the chat: the days, the main exercises on each, sets and reps, which pillar each main exercise serves, and anything that changes from today's program. Put power and jump work early in a session, after the warm-up. Ask the user to confirm or adjust.
5. **Pick real exercises.** Use `list_exercises` to match names in the library. Search the full library too: a result with `added: false` can go straight into a day, with its cue written from the steps in the result, and saving the day adds it. Only make one with `add_exercise`, with its `cues` and `fixes`, when nothing fits. For each main and technical exercise (loaded squats, hinges, presses and rows, single-leg work, jumps, throws), read its guide with `list_exercises` and `ids` and put its main cue in the prescription's `cue`, so the athlete sees it every time the day plays. Keep rep ranges and other logistics out of the cue. An exercise with `hasGuide: false` gets a guide with cues, with `update_exercise`.
6. **Write it after the user agrees.**
   - Add or change days with `set_program_day` (`create: true` adds a new day). Remove a day with `remove_program_day`, and order days with `set_program_day_order`.
   - Set the weekly schedule with `set_program_week`.
   - Set the name and summary with `set_program_info`.
   - Add goals, ladders and rules with `set_program_goal`, `set_program_ladder` and `set_program_rule` (and their `remove_` tools).
7. **Read it back.** Call `get_athlete_context` again and tell the user what the program now looks like.

## Notes

- Editing a preset program makes a custom copy; say so if the user started from a preset.
- On the empty "Build with your coach" program, the other program tools are refused until a day is scheduled with `set_program_day` (`create: true` and `weekdays`), so start there.
- For a personal standing rule ("no overhead pressing this month"), use `set_athlete_rule` and `remove_athlete_rule`; no program edit is needed.
- For a change to one date only, use the plan-today skill instead. To lay out one week around matches, or fit training around one match or trip, use the plan-week skill.
- Respect the athlete's own rules, and follow the server's safety guidance if the user mentions pain or injury.
