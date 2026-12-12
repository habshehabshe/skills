---
name: scheduler
description: Build and maintain study schedules — a layered task graph (a progression ladder) fitted to a time frame, with checkpoints that account for breaks, rest, and procrastination, and timers that enforce them. Use when the user wants to plan study time for an upcoming exam, assessment, or goal, wants a schedule adjusted, or wants timed sessions, reminders, or alarms during study.
---

# Scheduler — study plans as layered DAGs

This skill defines structures and formats only. The names and locations of the
containers are determined by the host context — keep them flexible. A schedule
system has two documents: a long-term calendar and a short-term schedule.

## 1. Build the ladder

Nodes are study tasks (atoms, topics, reviews); edges are prerequisites — so
the ladder comes from the progress state. Layer it:

- Layer 1 = tasks with no unmet dependencies; each next layer depends only on
  lower layers (a graded poset — every edge points downward).
- Validate: no same-layer dependencies; merge or re-layer if found.
- Estimate each task in minutes from its difficulty and any history.

## 2. Ask for the frame

Ask the user for the time frame (start, deadline) and constraints: available
minutes per day, rest days, session length. Do not schedule without a frame.

## 3. Fit it to the calendar

- Sessions of the given length with breaks between them.
- A daily cap; rest days left empty.
- A procrastination allowance (e.g. +25% slack) baked in — plans that assume
  perfect execution fail.
- Checkpoints at hour/day granularity depending on the horizon; each names
  targets and a criterion (e.g. "band ≥ B on these atoms").

## 4. The two documents

- **Long-term calendar** — milestones across the whole horizon: dated goals
  (targets + bands), in order. Extensions are free (the host may prefer
  markdown or JSON).
- **Short-term schedule** — the operational plan:

    {
      "window": {"start": "2026-12-12", "end": "2026-12-18"},
      "settings": {"session_min": 50, "break_min": 10, "daily_cap_min": 240, "rest_days": ["friday"], "procrastination_factor": 0.25},
      "tasks": [
        {"id": "mt.statement", "layer": 1, "depends_on": [], "estimate_min": 45, "status": "pending"},
        {"id": "mt.case1", "layer": 2, "depends_on": ["mt.statement"], "estimate_min": 60, "status": "pending"}
      ],
      "checkpoints": [
        {"at": "2026-12-13T18:00", "targets": ["mt.statement", "mt.case1"], "criterion": "band >= B", "status": "pending"}
      ],
      "adjustments": [
        {"ts": "2026-12-13T20:00", "change": "checkpoint moved one day", "why": "slipped two sessions"}
      ]
    }

## 5. Adjust

When the user reports slippage or a change: re-fit the remaining tasks, keep
completed statuses, rewrite the checkpoints, and append the change to
`adjustments` with the why. Never silently drop work.

## 6. Enforce with timers

A written schedule is not enforced by anyone reading it. If the host exposes an
automation/timer tool (one-off time, interval, cron, event), register the
boundaries so the plan interrupts the session instead of depending on the user
watching the clock. This is standard practice, not an extra.

- **One timer per boundary**: session end, break end, the hard stop (sleep,
  leave for the exam, submission deadline), and each checkpoint.
- Timers carry a **prompt**, so make it self-contained: state the time, what
  should be finished, and what to do if it is not — the message is read later,
  with no memory of the schedule.
- **Timed assessments**: generate the paper, start the clock, and set one
  alarm at the time limit whose prompt is "pens down — send what you have".
  Practice under exam conditions beats untimed practice; marking is unchanged.
- **Hard stops are timers too.** The sleep/leave alarm fires before the
  deadline and says stop, not "one more question".
- **Caveats**: timers fire only while the host is running; a missed one-off
  runs once on resume (late, not lost); use the user's timezone; keep the list
  small and pause or delete timers when the plan is re-fitted, so old
  boundaries do not fire into a new plan.
- **No timer tool** → fall back to the schedule document and check the clock
  at the start and end of every session.
