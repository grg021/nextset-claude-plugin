---
name: plan-season
description: Plan the user's Nextset training season in blocks of weeks around the matches and tournaments that matter to them, and keep that plan up to date. Use when they ask to plan their season or year, run the season command, mention a tournament or event they want to peak for, ask when their next lighter week or break is, say their league season is starting or ending, or when a block in their season plan has just ended.
---

# Plan the season

A good coach has a plan for the season, not just the week. This skill sets up the athlete's season plan in Nextset: blocks of a few weeks, each with one job, aimed at the events that matter to them. Every other skill reads it, so plan-week, plan-today and review-progress dose each day by the block it falls in. The plan is a draft: it moves with the athlete's life and how training is going.

**If Nextset isn't connected.** If you have no Nextset tools, or a call says the user has to sign in, don't stop there, and don't write a plan as if it were saved. Tell them in two lines how to connect: in Claude, open Customize, then Connectors, choose Nextset, connect it and sign in. If it isn't listed in the phone app, do this once on the Claude website. In Claude Code, run /mcp, choose nextset and sign in. They can create their account on that screen and don't need the app first. Ask them to tell you when it's done, and in the same message ask the few questions listed for a new user below, so no time is lost. If they name a heart condition, chest pain, fainting, pregnancy or recent surgery, ask them to check with a clinician before any training, in the chat too. Then carry on with what they asked for. If they'd rather not connect, help in the chat and say that nothing was saved in Nextset.

**If the context has `appSetup`,** no phone has signed in to this account yet. Follow what it says, and make your first message one short set of questions: whether they already use the Nextset app, their sport or main goal, the events they want to be at their best for, how often they play or compete, and whether anything hurts or a health problem limits them. Skip what they already told you, add their city only if you can't tell their time zone, and leave out this skill's other questions until the plan is saved. The app has it when they sign in.

## Steps

1. **Read context first.** Call `get_athlete_context` for the profile and goals, `age`, the events and their priority, the current `season` (if any), the program, the last 14 days of training and readiness. If the user has a calendar connected in Claude, look ahead for tournaments, league seasons, trips and busy stretches at work.
2. **Ask what you need, in one message.** Skip anything you already know.
   - Is there anything this year they want to be at their best for (a club championship, a league final, a tournament)? Those are A events. Fewer is better: 1 to 3 a year.
   - Do they play matches most weeks? When does their league or season run?
   - Any known busy stretches (work deadlines, travel, holidays)?
   - If `age` is missing, their birth year (optional; it changes a few defaults for athletes 40 and over). Save it with `update_profile`.
3. **Record the events.** For each tournament or match they named, call `upsert_events` with its `priority`: A (peak for it), B (it matters, a normal match week) or C (social, counts only as load). Update an event by its id rather than adding a duplicate. An event the athlete made in the app can't be changed here, so it can't get a priority, but it can still be an anchor by its id.
4. **Pick the shape.** Don't ask the user to pick; tell them which you chose and why in one line.
   - **Anchored:** 1 to 3 A events. Count back from each one.
   - **Themes:** matches most weeks and nothing that matters more, or no competition at all. Rotate 4 to 8 week emphases (for example, strength in the off-season, hold strength through the league), with a lighter week every 4 to 8 weeks (4 to 6 if they are 40 or over).
   - **Mixed:** a weekly league plus one or two A events. Themes until the run-up to an A event, anchored blocks to it, back to themes after the break.
5. **Lay out the blocks.** Block kinds and their jobs:
   - **Build** (6 to 12 weeks): strength progresses, 2 to 3 strength days.
   - **Sharpen** (4 to 6 weeks): about 2 strength days, fewer sets and heavier, power and speed work first in the session.
   - **Compete** (the playing season): hold strength on maintenance doses, at least one heavy session a week (2 if they are 40 or over), power as a short primer.
   - **Taper** (the last 8 to 14 days before an A event): same days, same exercises, same weights, about half the sets, accessories and extra jumps out. Never taper by lightening the weights.
   - **Lighter** (1 week, at most 2): a planned lighter week, every 4 to 8 weeks of build or sharpen (4 to 6 if they are 40 or over). It sits inside a build or sharpen block; a compete block is already on maintenance doses, so it doesn't need one. A lighter week can't start inside a taper or break.
   - **Break** (2 to 4 weeks after an A event or the end of a season): little or no lifting, mobility and other sport, even after a disappointing result.
   For an anchored plan, work back from the A event: break after it, taper before it (ending the day before or within the week before it), sharpen before that, build before that. Blocks are whole weeks, so a taper is 1 or 2 weeks. If the time to the event is too short, shorten the build and sharpen blocks and say so: don't cram. Put lighter weeks in known busy stretches when you can. Give each block a short focus that names what it trains for the athlete's goals.
6. **Propose it, then wait.** Show the plan as one short line per block: the dates, the kind, the focus and why. Show the A events in it. Ask the user to confirm or adjust. Write nothing to the plan yet.
7. **Write it after the user agrees.** Call `set_season_plan` with the shape, the anchors (date, title, and the event id when it's one of their events), every block in date order, and a one-line note. When changing an existing plan, keep the past blocks the context lists (from 8 weeks ago, or from the last lighter week, taper or break) so the last lighter week stays on record; older blocks can go. An anchor that names its event takes the event's date.
8. **Read it back.** Tell the user in two lines which block they're in now, what changes this week because of it, and when the next block starts. If this week's sessions should change (a taper or lighter week starting now), offer to plan the week with the plan-week skill.

## Keeping the plan up to date

- **When a block ends,** or the user asks how it went, review it with the review-progress skill, then check the gates before starting the next one:
  - Still sore the day after training in a way that hurts their sport: extend the build by 2 weeks.
  - Session effort climbing on routine weights, with poor sleep or low mood: put a lighter week in now.
  - An optional norm test on a benchmark ladder: put it in the last week of a build, never in a taper or the week before an A event.
- **A new A event,** a moved tournament or a cancelled one (the context marks an anchor whose event was cancelled): re-plan from today, keeping past blocks.
- **A lighter week the user agreed in another chat** (review-progress or plan-week): add it to the plan as a lighter block so it stays on record.
- **No plan, or no block today:** the other skills fall back to counting matches (in season or building). Offer to make a season plan once, not every chat.

## Notes

- The season plan doesn't change any session or the program by itself. Week by week, the plan-week skill writes the sessions.
- For athletes 40 and over these are defaults they can overrule: 48 to 72 hours between jump or heavy lower-body days, a warm-up of about 10 minutes, heavy slow and holding work over lots of jumping, lighter weeks more often.
- Use the athlete's sport words, not science words: "build", "sharpen", "season", "taper", "lighter week", "break".
- Don't promise results on court. Explain choices in training terms, like "fresh legs for the championship".
- If the user mentions pain, follow the server's safety guidance before planning around it.
