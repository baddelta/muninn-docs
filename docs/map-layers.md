# Map layers

Open the layers button at the top left of Command's map. Layers are grouped into **Threats**, **Sensors**, **Infrastructure** and **Context**. **Show all** and **Hide all** switch every incident type at once. Incident types with no active incidents are hidden until you press **Show N empty incident types**.

Your layer choices are yours alone. **Save layers** keeps them for your login, **Reset** returns to the defaults, and the presets switch between common mixes: **Operator focus**, **Infrastructure** and **Event response**.

## Every layer says whether it is current

| Row says | Meaning |
|---|---|
| (a count and "Updated 12 min ago") | Current. |
| **May be out of date** | The last refresh failed, but the previous data is recent enough to keep showing. |
| **Unavailable** | No recent data, so nothing is drawn. Use **Retry** if offered. |
| **Not set up** | The source needs setup by an admin. |

A layer never shows a false zero: if Muninn does not know, it says so.

## Hazard layers

These eight layers are shared with the public map.

| Layer | Source | Notes |
|---|---|---|
| **Fire perimeters** | NIFC | Wildfire boundaries, refreshed every 15 min. On by default. |
| **Warnings** | NWS | Warnings, watches and advisories, coloured by type. Refreshed every 2 min. On by default. |
| **Evacuation zones** | Your team, NWS, Oregon, Washington (and California when enabled) | Coloured by status. On by default. See [Evacuation zones](evacuation-zones.md). |
| **Road closures** | State transportation departments and work-zone feeds | Solid red = road closed, dashed amber = lanes closed, dotted grey = impact unknown. On by default. |
| **Satellite hotspots** | NASA FIRMS | Heat detected in the last 24 hours. |
| **Smoke** | NOAA HMS | Daily smoke plume analysis. |
| **Radar** | NEXRAD via Iowa State Mesonet | Reflectivity or precipitation type. |
| **Air quality** | AirNow | Current AQI readings, contiguous US only. |

Click a feature to open its card with details, times and source.

### Road closures

Most closures are planned road work and stay on the layer only. An **unplanned full closure of a through road** caused by fire, emergency or weather, that started in the last 7 days, also becomes a Moderate traffic incident. Some sources give only start and end points, so their closures are drawn as a straight line marked **Approximate segment**.

A closure leaves the map when its source stops listing it, or 15 minutes after its stated end time.

## Nearby hazards

When you open an incident, **Why it matters → Nearby hazards** lists what the hazard layers say about that spot: evacuation zones and warnings it is inside, the nearest fire perimeter, nearby full road closures, recent hotspots, smoke and air quality. Each line names its source.

## Infrastructure

Under **Facility types**: Hospitals, Urgent care, Fire stations, Law enforcement, Shelters and Power plants, loaded for the current map view. Each row shows a count, **Loading**, **May be out of date** or **Unavailable**.

- If a row says **First 1,000 shown; zoom in**, the view holds more than Muninn fetches at once.
- Many hospital details (beds, trauma level, helipad) are no longer published by any public source and read **Unknown**. About half of hospitals will also show **Unknown** for emergency services, because they could not be matched with the CMS record confidently.

## Other overlays

- **Cameras**: public traffic and weather cameras. Click a marker to view.
- **TFRs**: FAA temporary flight restrictions.
- **Flood zones**: FEMA flood hazard areas (zoom 8 or closer).
- **Resources**: your team's resource inventory. Faded dots are in maintenance or unavailable.
- **Events** and **Watch zones**: the areas your team monitors.
- **Uploaded layers**: GeoJSON overlays added by your team. Your choice to show or hide one applies to you only.

Fire perimeters and TFRs are map features, not incidents, so they have no actions or notes.
