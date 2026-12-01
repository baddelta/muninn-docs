# The public map

The landing page is a public map that needs no Muninn account. It shows active incidents, hazard layers and evacuation zones. Testers should know what it shows, because it is what members of the public will see.

> **During the closed beta**, the whole site sits behind the email access check, so only invited testers can open the public map, incident links and zone links. Follow sign-ups only work for invited addresses for now.

## What visitors can do

- Browse active incidents and open an incident's sheet, with its sources and **Nearby hazards**.
- Turn hazard layers on and off under **Layers** (the ones your admin offers). Choices are remembered on that device.
- Open **Legend** for the map key.
- Search a place or use **Locate me** to check whether it is in an evacuation zone.
- Open a zone link (`/z/…`) or incident link (`/i/…`).
- **Follow** an area or an incident to get browser push or email alerts at a chosen severity. Email follows need a confirmation link, valid for 48 hours.

## Honest about gaps

- An incident whose sources have stopped answering is marked **May be out of date**. Nothing is hidden.
- If every source is down, the list says Muninn can't confirm incidents right now, rather than "No active incidents".
- Each incident says who reports it, and whether your team has verified it: "Automated, not verified by our team" or "Verified by <your organisation> 12 min ago".
- "Not in any evacuation zone Muninn knows of" never means safe.

## Privacy

A location checked against evacuation zones is sent once, used for that lookup and not stored or logged. Staff names, drafts, hide reasons and internal notes are never shown publicly.

## What your team controls

Operators can verify, hide or correct an incident's public appearance from Command's incident panel. Admins choose which layers the public map offers and set the organisation's public name.
