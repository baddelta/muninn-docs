# Evacuation zones

An evacuation zone is an area under an evacuation status. Your team can draw or import zones and publish them. NWS messages and official state feeds add read-only zones on their own. Published zones show on Command and the public map, and people following the area are alerted.

| Status | Colour | Default instruction |
|---|---|---|
| **Evacuation Order** | red | "Leave now." |
| **Shelter in place** | purple | "Stay indoors." |
| **Evacuation Warning** | amber | "Be ready to leave." |
| **Evacuation advisory** | pale yellow | "Be ready to leave if told to." |
| **Evacuation lifted** | grey, dashed | "Follow local officials before returning." |

From least to most severe: advisory, warning, shelter in place, order.

## Create a zone (operators and admins)

**Draw:** open **Advanced map tools → Draw evacuation zone**, draw the shape with the polygon or rectangle tool, then fill in:

- **Name** (3–80 characters)
- **Status**
- **Instructions** (optional; leave empty to use the default line)
- **Incident** (optional; incidents in or near the shape)

**Save draft** saves it. A draft is visible only to your team, with a dashed edge.

**Import:** **Advanced map tools → Import zones** takes a GeoJSON file (up to 10 MB, 500 features). Each polygon becomes a draft Evacuation Warning. Check each one before publishing.

## Publish, change and lift

Click a zone to open its card.

- **Publish** puts a draft on the public map and alerts followers. Your organisation's public name must be set first (an admin setting).
- **Change status**: every step up alerts followers; a step down sends nothing.
- **Edit details** and **Redraw shape**. A new shape alerts only areas it newly reaches.
- **Link incident** connects the zone to an incident.
- **Lift** ends a published zone and alerts followers. A lifted zone stays on the public map, grey, for 24 hours. It cannot be changed again; draw a new zone if needed.
- **Delete draft** removes a draft that was never public. Published zones are lifted, never deleted.

A draft left unpublished for 15 minutes shows up in Needs attention.

## Zones from NWS and official state feeds

- **NWS**: "Evacuation Immediate" messages become Evacuation Orders and "Shelter In Place Warning" messages become Shelter in place zones. They lift when NWS cancels or the warning expires.
- **Oregon** (OEM) and **Washington** (SEOC) evacuation levels are read every 5 and 15 minutes. Level 1 is an advisory, Level 2 a warning, Level 3 an order. **California** (CAL FIRE) is available but off by default.

These zones are read-only and show the publisher's name. You can link them to incidents. A zone the publisher has not updated for 14 days is marked and listed in Needs attention.

## On the public map

Visitors can tap a zone for its card, or search an address to see whether it is in a zone. "Not in any evacuation zone Muninn knows of" never means a place is safe: the public map always tells people to follow local officials. Staff names, drafts and lift notes are never public. See [The public map](public-map.md).
