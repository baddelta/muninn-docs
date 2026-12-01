# Command: the map and incident list

**Command** is the default view. It starts with a compact summary, then the map and the incident list.

## The summary tiles

- **Needs attention**: open actions and triage work.
- **New changes**: recent or escalated signals.
- **Areas affected**: your selected operating areas, event or watch zones.
- **Resource issues**: resources that are out of date, unavailable or in maintenance. Deployed resources are never counted as out of date, because they are committed to a job.

Use **Open Work**, **Review briefing** and **Prepare handoff** to jump to the next step.

## The Data chip: can I trust a quiet map?

The strip at the top includes a **Data** chip. Check it before assuming that no incidents means no activity.

| Chip says | Meaning |
|---|---|
| `Data: healthy` | Feeds are reporting normally. |
| `Data: N feeds degraded` / `not reporting` | Some sources are failing or silent. Incidents from them may be missing or old. |
| `· delivery degraded` | An alert channel failed to deliver recently. |
| `Data: unknown` | Feeds have not reported yet, which is normal right after an update. |
| `Data: unavailable` | Health could not be loaded. |
| `· may be out of date` | The last health check failed; the chip shows the last good result. |

Operators can click the chip to open **System health**.

## The posture chip

Posture (Normal, Elevated, Critical) summarises how serious things are. The chip explains what drives it. Posture cannot reach Critical until at least one watch zone exists.

## The map

- Pan and zoom to explore. Click a marker for its details.
- Nearby incidents group into clusters. Click a cluster to see what is inside, then **Zoom in**.
- Markers are coloured and shaped by incident type.
- Change the base map with the style switcher at the bottom left: **Light**, **Dark**, **Street** or **Satellite**.
- Right-click (or long-press on touch) for the map menu, for example **Add resource here**.
- Turn layers on and off with the layers button. See [Map layers](map-layers.md).

## The incident list

The list beside the map has two tabs.

**Needs attention** (the default) has one row per incident, ranked by the server, with the reasons it is there and the action that fits.

**All incidents** lists everything in your selected event or area and filters, grouped by type and severity. Sort by **Focus** (the default, which blends relevance, recency and state), **Relevance** or **Newest**. Very large lists show the top 200 by priority and say so.

Each row shows the title, type and status, place, how long ago it was updated, and a one-line reason from the source (for example "Observed 18.4 ft, 2.4 ft above moderate flood stage"). A **Cascade** chip means Muninn has linked the incident into a possible chain of related events.

Severity is always a word: **Extreme**, **Severe**, **Moderate**, **Minor** or **Info**.

**System alarms** (a feed not reporting, or a backup problem) are listed at the end. They are about Muninn itself, not a place.

### Search

Typing in **Search incidents** filters the list at once. From two characters, Muninn also searches the server, which finds older and resolved incidents. With an event or area selected, search follows it; choose **All incidents** to search everything.

## Filters

**Filter** narrows the map and list by state, county, city and type. **Use map bounds** limits the list to what is on screen.

## Saved views

Under **Advanced map tools → Views**, save the current map position, style, filters, layers and panel layout. Views can be private or shared with your team. Mark one as your default (☆) to open Command with it.

## Real-time updates

Command updates live. New incidents appear without refreshing, and a connection indicator in the top bar shows whether you are connected. If it stays disconnected, reload the page.
