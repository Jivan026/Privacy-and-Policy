# WebLogs

**Local-first API tester & event logger.**

WebLogs shows you exactly what any website is doing behind the scenes — every API call, analytics event, and tracking beacon — live in a clean side panel. No DevTools, no setup, and your data never leaves your machine.

## Features

- **Live capture** — requests stream into the side panel the moment they fire as you click around.
- **Full payloads** — complete request & response bodies, with JSON pretty-printed and readable.
- **Analytics X-ray** — instantly see what's being sent to Amplitude, Mixpanel, Segment, GA4, and other trackers.
- **Replay & test** — grab any captured request, tweak the URL, headers, or body, and re-fire it using the page's own cookies and auth.
- **Smart filtering** — search across URLs and payloads, filter by method, static files hidden by default.

## Installation

1. Download or clone this repository.
2. Add your icons to an `icons/` folder (`icon16.png`, `icon48.png`, `icon128.png`).
3. Open `chrome://extensions` in Chrome.
4. Enable **Developer mode** (top right).
5. Click **Load unpacked** and select the extension folder.

## Permissions

The permissions WebLogs requests are used solely to capture and display network activity for the page you are inspecting, on your device:

- **sidePanel** — renders the extension's entire UI.
- **tabs** — associates captured requests with the correct tab and clears them when a tab closes.
- **storage** — temporarily holds captured requests in session storage so they survive service-worker restarts.
- **webNavigation** — resets the capture buffer when the inspected tab navigates to a new page.
- **host access** — runs the capture script on whatever site you choose to inspect.

---

## Privacy Policy

WebLogs is local-first. It does not collect, store, transmit, or sell any user data.

All network requests, payloads, and other information captured by WebLogs are processed entirely within your browser and displayed only to you. This data is held temporarily in your browser's session storage so it can be shown in the side panel, and it is cleared automatically when you close the tab or end your browsing session. None of it is ever sent to the developer, to any external server, or to any third party.

WebLogs contains no analytics, no telemetry, no tracking, and no remote code. It requires no account and no login.

The permissions WebLogs requests (side panel, tabs, storage, web navigation, and host access) are used solely to capture and display network activity for the page you are inspecting, on your device. They are not used to collect information about you.

If you have questions about this policy, contact: **[your email]**.

_Last updated: June 14, 2026._
