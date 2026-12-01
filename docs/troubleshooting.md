# Troubleshooting and FAQ

### I can't get past the access page.
Use the exact email address your invite was sent to, and check spam for a message from `noreply@notify.cloudflare.com`. Codes expire after 10 minutes. See [Get access](getting-access.md) for the error messages. If it still fails, contact the person who invited you.

### I signed in yesterday and now I have to sign in again.
The email code step lasts 24 hours. Your Muninn session lasts up to 7 days, or a day without use, and an admin can also end it. Sign in again.

### The map is quiet. Is nothing happening?
Check the **Data** chip at the top of Command first. If it says feeds are degraded or not reporting, incidents from those sources may be missing.

### No incidents are showing at all.
Check your filters and event selection (choose **All events**), turn off **Use map bounds**, and look at the Data chip. Right after an update, feeds can take a minute or two to report.

### It says "Muninn didn't answer in time".
For a save, the change may already have gone through. Reload and check before trying again.

### It says "Page unavailable".
Muninn was updated while your tab was open. Press Reload.

### A layer says "May be out of date" or "Unavailable".
The source did not answer recently. Muninn keeps showing recent data where it can, and never shows a false zero. Try **Retry**, or check back later.

### A hospital says "Unknown" for beds or emergency services.
No public source publishes beds, trauma level or helipad any more. Emergency services comes from CMS, and only about half of hospitals can be matched with confidence.

### A button is greyed out or says "Needs operator access".
Your role cannot use it. Ask an admin.

### The live connection indicator stays disconnected.
Muninn reconnects on its own. If it stays disconnected, reload the page; if that does not help, tell us.

### Something looks wrong or doesn't match this guide.
Please tell us. See [Report a problem](../README.md#report-a-problem).
