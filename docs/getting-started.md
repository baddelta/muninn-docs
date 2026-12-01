# Find your way around

Muninn is organised around what an operator needs to decide, not around raw data feeds. Each panel tries to say what it is, why it matters, what to do next, and how fresh the information is.

## The five workspaces

| Workspace | Use it to |
|---|---|
| **Command** | See the operating picture: posture, what changed, affected areas, resource issues, the map and the incident list. This is where you start. |
| **Work** | Act on everything that needs a person: alerts, unowned incidents, things to verify, forecasts and public-map tasks. |
| **Resources** | Track trailers, caches, kits and service locations, and submit field reports. |
| **Briefing** | Prepare shift handoff and find saved reports. |
| **Admin** | Setup pages. Operators can open System health, Watch zones, Layers, Settings (scoring, read-only), Onboarding and Help; the rest is for admins. |

A typical shift loop: **Command** to understand the picture, **Work** to act, **Resources** to check field assets, **Briefing** to hand off.

Events are not a separate page. To focus on one activation, pick it in the **Event** selector at the top of a workspace. Choose **All events** for the broad view. See [Events and operating sites](events-and-sites.md).

## Roles

Your role decides what you can change. Muninn hides or disables controls you cannot use, and says **Needs operator access** where something is out of reach. Ask an admin if you need a different role.

| Role | What it can do |
|---|---|
| **Admin** | Everything, including settings, users, notification channels and the AI provider. |
| **Operator** | Work incidents, events, resources, watch zones, evacuation zones, layers and drills. Opens most Admin pages read-only or in part. |
| **Viewer** | Read-only. Sees people by display name only, and does not see resource owners. |
| **Dashboard** | A read-only wall-screen view of Command. |

## Light and dark themes

Operator screens start dark. Switch with the theme button in the top bar (on a phone, in **More**). Your choice is remembered in that browser and also applies to the public map. Both themes are designed to meet WCAG AA contrast.

## Phones and tablets

On screens narrower than about 768 px, the top bar becomes a bottom navigation bar. **More** holds the theme, alert sound mute, your account, **Change Password** and **Sign Out**.

## Keyboard

Every screen works from the keyboard, including drawing shapes on a map.

| Key | Does |
|---|---|
| `?` | Open the keyboard shortcuts help |
| `/` | Jump to the page's search box (Command's incident search) |
| `Alt+1` to `Alt+5` (`⌥1`–`⌥5` on a Mac) | Go to Command, Work, Resources, Briefing, Admin |
| `j` / `k` | Next / previous item in Command's list |
| `Escape` | Close one thing at a time, innermost first |

Shortcuts do nothing while you are typing in a field or have a dialog open.

## When Muninn cannot answer

- **"Couldn't reach Muninn"** means the connection dropped or the server is restarting. Wait a moment and retry.
- **"Muninn didn't answer in time"** appears after 30 seconds for a read and 60 seconds for a save. For a save, the change *may* still have gone through: reload before trying again.
- After Muninn is updated, an old tab may show **Page unavailable**. Press Reload.
- Muninn never shows an empty list for a failed load. It says **unavailable** or **may be out of date**, usually with **Retry**.
