# Briefing: handoff and reports

**Briefing** is where you communicate out. It has two tabs: **Handoff** (the default) and **Reports**.

## Handoff

Everything the next shift needs:

- **What changed** in the last 1, 6 (default) or 24 hours. Use it to catch new signals hidden below long-running severe incidents.
- **Forward risk** and **Why posture changed**.
- **Site readiness** for the selected event's operating sites.
- **Resource concerns & notes**.
- **Completion checklist**: tick items as you review unresolved tasks, resource warnings, alerts and notes. Saved in this browser.
- **Generate shift report** (operators and admins): a Markdown snapshot of event readiness, queue counts, resource freshness, handoff notes and next-shift checks.
- **Latest shift report**, with **Copy Markdown**.

## Reports

The archive of everything generated: daily briefings, area briefs, resource exposure reports and shift reports. Filter by **Area briefs**, **Resource exposure**, **Shift** or **Daily**.

- **Generate daily briefing**: posture, top priorities, recent changes, watch zones, anomalies, cascades and suggested actions, for the selected area.
- **Generate AI summary** (when your team has turned it on): a short narrative summary. It is advisory only; incidents, alerts and scores always come from Muninn's own data.
- Each report has **Show full report**, **Copy Markdown** and **Download MD**.

Shift report rows also show suggested next actions as chips. Per-site detail is under **Operating Area Readiness** in the full report.

## Analysis cues

- **Anomalies**: an incident type is well above its normal 30-day level.
- **Cascade** chips and **Related events**: signals that may be connected, such as a storm followed by power outages. These are prompts for review, not proof of cause.
- **Why posture changed**: what is driving the current posture.
