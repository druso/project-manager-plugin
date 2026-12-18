---
name: plan-my-day
description: Use when the user starts their day or a work session, or asks what to work on, what's next, what's on their plate, what's due, what's overdue or what they're waiting on ("what's for today?", "where do things stand?"). Reads their dashboard in the project manager and says in a few lines what needs them today.
---

# Plan my day

1. **Call `get_dashboard()`** (no argument: the user's main dashboard). If it says they have none yet,
   offer to build one: call `guide` with the topic `dashboards` and follow it, then come back here.
2. **Say what needs them today, in a few lines:** what is due or overdue, what came back from waiting or
   is up for a check, what is in progress, and anything the dashboard's notes point out. Give each task
   as its title with its page link (`[title](link)`), most pressing first. Leave out what doesn't need
   them today; offer the rest in one line.
3. **Stop there and let them choose.** When they pick a task, open it (`get_task`) and read its status
   note and latest log before starting.

If the user's own instructions say how they start their day (other tools to check, an order), follow
them: those win.
