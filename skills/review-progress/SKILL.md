---
name: review-progress
description: Review the user's Nextset training logs, personal bests and progression ladders, and move them up a level when they're ready. Use when the user asks how training is going, whether they're progressing, what their bests are, how a lift has moved, or whether they're ready to move up a level.
---

# Review progress

The user wants a read on how their training is going. Nextset logs every set, so answer from the logs, not from guesses.

## Steps

1. **Read context first.** Call `get_athlete_context` for the program, ladders and current levels.
2. **Read the logs for the period asked.** Call `get_logs` (at most 31 days per call; make more calls for longer periods). Use `get_exercise_stats` for bests and recent trends on the exercises that matter.
3. **Answer plainly.** Lead with the answer: what moved, what stalled, what was missed. Name the exercises, numbers and dates from the logs.
4. **Ladders.** For each ladder, say whether the recent sessions meet what the current level asks. If the user is ready, suggest moving up, and call `set_ladder_level` only after the user agrees. It moves one level at a time.
5. **Offer one next step** if it helps, such as changing the next session with the plan-today skill.

## Notes

- Don't change the program or ladders without the user's yes.
- If the logs are thin or missing, say so rather than filling the gap.
