COMMAND V2.0 — Personal Command Centre (PWA)

CONTENTS
- index.html: dashboard app
- manifest.webmanifest: install metadata
- sw.js: offline service worker (V2 cache)
- icon-192.png and icon-512.png: app icons

V2.0 CHANGES
- Preserves all five original sections and the existing localStorage key so existing on-device records can carry forward.
- Adds an ADR revision centre, responsibility prompts, Electronic Warfare / radio revision prompts, ePAR objective tracker, and course tracker.
- Keeps the existing Volvo fuel/maintenance log, emergency fund tracker, Daily Command and Social Wingman.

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
