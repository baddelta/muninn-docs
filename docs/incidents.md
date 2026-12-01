# Working an incident

There is no separate incidents page. You work incidents from **Command** and **Work**. Click a marker or a list row to open the incident's detail panel.

## What the detail panel shows

- Location, source and type-specific details (magnitude, acres burned, containment and so on).
- **Why it matters**: the reasons it is ranked where it is, nearby hazards and matched watch zones.
- **People exposed**: an estimate of residents inside the incident's area, from census data. Hidden when unknown.
- **Score**: a 0–100 relevance score with its breakdown and a confidence badge. A high score with low confidence means the data needs a closer look.
- **Timeline**: started, updated and resolved times, related incidents, and the change history.
- Owner, workflow status and team notes.

## Workflow status

| Status | Meaning |
|---|---|
| **Triage** | New or unclaimed. |
| **Assigned** | Owned by an operator. |
| **Monitoring** | Being watched for changes. |
| **Handoff Ready** | Ready to pass to the next shift or team. |

Use **Assign to Me**, **Handoff Ready** or the workflow selector. Quick actions on rows: **Assign**, **Monitor**, **Handoff**, **Note**, **Dismiss**.

## Team notes and mentions

Add notes for anything the next shift should know. Type `@` and a name, or use the mention buttons, to call someone out. Notes are visible to every signed-in user.

## How incidents end

Incidents resolve on their own when:

- their expiry time passes (most weather alerts and earthquakes);
- a wildfire reaches 100% containment, is declared out, or has had no update for 7 days;
- the source stops listing them for a while (about 15–20 minutes of missed updates).

You can also **Mark resolved** yourself. If the source keeps listing the incident, it stays resolved. If the source drops it and later lists it again, it comes back as a fresh incident.

Resolved incidents have no screen of their own. Your shift reports in **Briefing → Reports** keep the picture from each shift.

## Wildfires reported by more than one source

Some fires are reported by NIFC, the Florida Forest Service and CAL FIRE. When the evidence is strong (same name and close together, for example), Muninn shows them as one incident and credits every source. A **Sources** section lists each source's numbers and age.

When the evidence is weaker, the newer incident is flagged **Possible duplicate** in Needs attention and in Work's **Verify** filter:

- **Merge** combines them. The older incident remains; notes, follows and links move to it.
- **Not the same** keeps them apart for good.
- **Split out** (on a row in **Sources**) undoes a wrong merge.

## Linking to an event

Use **Add to Event** in the detail panel. Incidents inside an event's watch zones are linked automatically.
