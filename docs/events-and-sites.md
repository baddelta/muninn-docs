# Events and operating sites

An **event** is an activation such as a hurricane, wildfire or flood. It groups related incidents. Events are a filter, not a separate page: pick one in the **Event** selector at the top of Command, and the map, list and event panel focus on it. The selection carries over to Work and Briefing.

## Create an event

Operators and admins:

1. In Command, choose **+ New event**.
2. Enter the name, type and severity (1–5), and optionally a description.
3. Under **Affected areas**, search for counties or states (for example "Harris" or "San Juan, NM") and add them. Each area becomes a watch zone. States are watched by their outline; counties by a circle.

Incidents inside the event's areas are linked to it automatically.

## The event panel

With an event selected, its panel sits above the incident list.

- **Status**: Monitoring, Active Response, Recovery or Closed. Closing an event stops its zones matching new incidents; **Reopen** brings it back.
- **Areas**: add or remove counties and states.
- **Sites**: operating sites such as command posts and staging areas (below).
- **Readiness**: one line per site.
- **Resources**: link the trailers and caches that serve this event. The event map shows only linked resources. Admins can choose **Show publicly** for the ones the public page should list.
- **History and benchmarks**: past FEMA declarations and assistance for the event's counties.
- **Playbook**: start a checklist from a template (hurricane, flood, wildfire, major event, communications restoration, shelter support) and mark steps **Done** or **Blocked**.
- **Download event report (PDF)**.
- Event notes for shift-change context.

## Operating sites

A site is a named place that belongs to an event. Choose **+ Add site on map**, click to place the pin, then set the name, labels, monitoring radius and priority. Each site gets its own watch zone, so incidents near it rank higher and link to the event.

### Reading a site's readiness line

Example: `North Staging: 2 active · 1 new 1h · 1 alert · nearest deployable resource 12.3 km · 2 committed · 1 maintenance · 3 resource warnings`

- **Active / new / alert**: incidents in the site's zone.
- **Nearest deployable resource**: the closest resource that is available or staged, within 120 km.
- **Committed**: deployed resources (already on a job, never counted as deployable).
- **Resource warnings**: resources in maintenance, unavailable, or not verified for over 7 days.

Each site gets a status:

| Status | Means |
|---|---|
| **action** | An Extreme incident, or one that needs review, is in the zone. |
| **watch** | Any incident in the zone, any resource warning, or no deployable resource within 120 km. |
| **ready** | None of the above, with at least one deployable resource nearby. |
| **unknown** | The site has no usable monitoring zone. |
