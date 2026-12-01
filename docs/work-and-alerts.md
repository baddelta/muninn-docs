# Work: alerts and triage

**Work** is one prioritised list of everything that needs a person: alerts, unowned incidents, items to verify, forecasts, out-of-date resources and public-map tasks.

## Filters

- **All work**: everything, including forecasts.
- **Needs owner**: incidents nobody has claimed.
- **Verify**: low-confidence reports, possible duplicates and unreviewed forecasts.
- **Alerts**: unacknowledged alerts.
- **Public**: public-map tasks, such as an evacuation zone draft that has not been published.
- **Mine** and **Handoff**: work assigned to you, and work flagged for handoff.

A count of "12+" means at least 12; the list was cut short.

With an event selected, Work shows only that event's incidents (**Filtered to <event>**). Items not tied to an incident stay visible as **Unscoped**.

## Row actions

Each row says why it is there and offers the action that fits, such as **Acknowledge**, **Open zone** or **Open resource**. For incident rows you can also select several and use **Assign to me**, **Monitor** or **Mark handoff**.

## Alerts

An alert is raised when an incident's score crosses a threshold.

| Tier | Default score | Meaning |
|---|---|---|
| **Alert** | 75 | High priority; needs attention. |
| **Watch** | 50 | Worth monitoring. |

New alerts show a toast and play a sound (mute it from the profile menu or **More**). Acknowledge alerts one at a time in Work; with several on one incident, **Acknowledge** acts on the most urgent first.

If your team has set up email or webhook delivery, matching alerts are also sent there. A row may show an escalation line such as "Escalation: due 2:05 PM", meaning the alert will be escalated if nobody acknowledges it in time.

## Forecasts

Forecasts are future-looking signals, such as NWS watches and tropical storm guidance. They are kept apart from incidents so you can prepare before something happens.

- Review them under **All work**. Start with severity 4+ and unreviewed ones.
- **Forward Risk** suggests what the signal could become and how to prepare. Treat it as decision support.
- **Acknowledge** marks a forecast as reviewed.
- **Promote** turns it into an incident when it needs assignment, notes, event linking or alerting. Promoting twice does not create duplicates.

Expired forecasts never raise alerts.
