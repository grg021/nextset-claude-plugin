---
description: Plan or change today's Nextset workout
argument-hint: "[what to change, e.g. 'only 30 minutes']"
---

Use the plan-today skill to plan or change the user's workout in Nextset. Use today's date unless the ask names another day in the coming week.

The user's ask: $ARGUMENTS

If the ask is empty, read today's session with `get_today`, show it in a few lines, and ask how they feel today and whether they'd like to change anything. Weigh their answer with readiness and recent matches as the skill says. For an account no phone has signed in to yet, ask only what the skill lists for a new user.
