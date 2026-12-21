COMMAND V2.2 — Personal Command Centre (PWA)

CONTENTS
- index.html: dashboard app
- manifest.webmanifest: install metadata
- sw.js: offline service worker (V2.2 cache)
- icon-192.png and icon-512.png: app icons

V2.1 FOUNDATION (RETAINED)
- Adds a combined Army and personal development calendar.
- Record courses, revision sessions, ePAR / assessments and personal qualifications.
- Each entry supports an activity date, optional deadline / end date, location and status (Planned, In Progress, Completed).
- Includes a current-month overview, all-activity list, status updates and removal.
- Preserves the original five dashboard areas and existing localStorage key, so existing on-device records remain available.
- Retains ADR, Electronic Warfare / radio revision prompts, ePAR objectives, Volvo records, emergency fund, Daily Command and Social Wingman.

DEPLOYMENT
1. Extract this ZIP. Upload the contents of command-dashboard/ to the root of the existing GitHub Pages repository (kandys4u/command-dashboard), replacing the previous app files.
2. Commit the changes and allow GitHub Pages to publish.
3. On iPhone, open the existing Home Screen app while online. If it shows the old version, close it fully and reopen after the service worker refreshes; alternatively open the site in Safari and refresh.

DATA & SECURITY
- Dashboard entries are stored in local browser storage on the device; clearing Safari website data may erase them.
- The app does not send dashboard entries to a server. The website source itself is public when hosted in a public GitHub repository.
- Do not enter classified, operationally sensitive, personal service, financial-account, or other confidential information.
- Gmail and Google Calendar buttons open their websites; OAuth/account syncing is not configured.
- This is a personal productivity tool, not an official MOD application.
- Revision prompts are not a substitute for current authorised course material, regulations or equipment references.


COMMAND V2.2 additions
- Download a JSON backup from Daily Command > V2.2 Data Protection.
- Restore a prior COMMAND JSON backup; restoration replaces current local records.
- Training calendar shows overdue, due-today, due-tomorrow and next-30-day items.
- Enable browser notifications for due-today/tomorrow alerts while the app is open.
- Export unfinished dated activities as an .ics calendar file for Apple Calendar or Google Calendar import.
- Existing localStorage key is preserved to retain V2.1 data.

Important: data remains local to the browser/device. Background push reminders and automatic Google/Apple Calendar account sync are not provided. Back up before clearing browser data or changing devices.
