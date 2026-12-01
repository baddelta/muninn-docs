# Resources and field reports

Resources are your organisation's assets: response trailers, equipment caches, comms kits, power kits, supply caches, and service locations such as shelters, feeding sites, charging stations and Wi-Fi hotspots.

## The inventory

Open **Resources**. Summary cards show deployable, deployed and limited resources. Filter by type, status or text.

| Status | Meaning |
|---|---|
| `available` | Ready to deploy. |
| `staged` | Positioned for likely use. |
| `deployed` | Assigned to an operation. Counted as committed, never as deployable. |
| `maintenance` | Temporarily not deployable. |
| `unavailable` | Not usable now. |

Every status change is kept in the resource's history.

## Keep verification current

**Verified** is separate from "last updated". Use **Mark verified now** only after someone has confirmed the resource is where Muninn says and has the listed status. A resource not verified for more than 7 days becomes a resource warning. One that was never verified says **Never verified**.

**Resource Confidence** labels combine verification age, status and location quality, with the reason shown.

## Add or edit a resource

**Add Resource** opens the form: name, type, status, location, home base, capacity, owner, notes and services. Name and a valid location are required.

- Type an address or place in **Search address or place** and press **Find**, then pick a match to fill in the coordinates. Or enter latitude and longitude directly.
- Or right-click the Command map and choose **Add resource here**.
- The owner is a name ("County EMS") or one email address.

## Import from a spreadsheet

1. **Download Template** for the CSV format:
   `name,resource_type,status,lat,lon,home_base,capacity_summary,owner,notes,services`
2. Put several services in one cell with semicolons, for example `public_wifi;charging`.
3. **Import CSV**, paste it, and **Validate CSV**. Invalid rows must be fixed. Warnings (missing owner, home base, capacity or notes) do not block import.
4. **Apply Import**. It is all or nothing. Rows that match an existing resource are skipped.

Imported resources start unverified. Spot-check a few on the map.

## Exposure report

Pick an operating area, watch zone or map view, then **Generate Exposure Report**. It ranks nearby resources by distance, separates deployable from limited ones, flags out-of-date verification, and saves to **Briefing → Reports**.

## Field reports

The **Field Reports** tab is a quick form for observations from the field: a title, type, note, optional location and an optional linked resource. Setting a resource status on a report updates that resource. Recent reports show below the form.
