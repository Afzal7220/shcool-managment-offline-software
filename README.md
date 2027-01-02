<div align="center">
  <img src="icons/icon-192.png" width="88" height="88" alt="School Manager app icon">
  <h1>School Manager</h1>
  <p><strong>A practical, offline-first workspace for everyday school administration.</strong></p>
  <p>
    <a href="https://afzal7220.github.io/shcool-managment-offline-software/">🚀 Open the app</a>
    &nbsp;·&nbsp;
    <a href="#features">Explore features</a>
    &nbsp;·&nbsp;
    <a href="#getting-started">Get started</a>
  </p>
  <p>
    <img alt="Offline-first" src="https://img.shields.io/badge/works-offline--first-0f766e?style=for-the-badge">
    <img alt="Installable PWA" src="https://img.shields.io/badge/installable-PWA-2563eb?style=for-the-badge">
    <img alt="Built with HTML" src="https://img.shields.io/badge/built_with-HTML%2C_CSS_%26_JavaScript-f97316?style=for-the-badge">
  </p>
</div>

---

## A calmer way to run school operations

School Manager brings key day-to-day tasks into one simple web app: keep student records organized, track fees and attendance, prepare marks and notices, and manage staff. It is designed to keep working when the internet is unavailable after the app has been opened and cached once.

<div align="center">
  <img src="docs/dashboard-preview.svg" alt="Illustrative School Manager dashboard preview" width="100%">
  <sub>Illustrative dashboard preview — sample information, not a live-data screenshot.</sub>
</div>

### Offline sign-in

<div align="center">
  <img src="docs/login-preview.png" alt="School Manager Admin PIN sign-in screen in light mode" width="100%">
  <sub>Current Admin PIN sign-in screen, captured in light mode.</sub>
</div>

## Features

| Module | What you can do |
| --- | --- |
| **Dashboard** | Get a quick view of student totals, today's fee collection, recent activity, and a session-based class-wise pending-fee chart with students who have outstanding tuition highlighted. |
| **Students** | Keep student profiles and class details together; import or export student lists and print ID cards. |
| **Fee collection** | Record payments, view a session-to-date balance sheet with tuition due, total receipts paid, and pending tuition per student, collect all due months at once, export/print the balance sheet, print receipts, and prepare WhatsApp payment reminders. |
| **Attendance** | Mark daily attendance and print monthly class registers. |
| **Marks & cards** | Record marks and prepare report cards and admit cards. |
| **Notices** | Manage school notices and print/share-ready notice details. |
| **Staff & accounts** | Track staff and salary payments, plus petty-cash entries. |
| **Backup & restore** | Export a portable JSON backup or restore a previous backup. Automatic backups can be kept locally and optionally synced. |
| **Settings** | Configure school details, classes, subjects, and optional Firebase sync. |

## Getting started

1. Open the **[School Manager app](https://afzal7220.github.io/shcool-managment-offline-software/)** in a modern browser.
2. Sign in and configure your school, classes, and subjects in **Settings**.
3. Add student and staff records, then use the relevant module for fees, attendance, marks, and notices.
4. Install it from your browser's **Install app** / **Add to Home Screen** option for an app-like experience.

### Offline use and your data

- The app shell is cached by a service worker, so revisit the app after the first online load to use it offline.
- On first launch, create a 4–6 digit Admin PIN and confirm it. The Admin PIN is stored on that device as a SHA-256 hash; after five incorrect attempts, sign-in pauses for 30 seconds. Other existing user accounts remain available from the username selector.
- School records are stored in the browser on that device. Clearing browser data or switching devices can remove access to local records, so export and store regular JSON backups.
- Firebase sync is optional and must be configured in Settings. It is not required for local use.
- Use HTTPS (the hosted app already does) for service-worker and install support. Keep the browser updated.

> **Before using real student information:** review access and backup practices for your school, protect the device and browser profile, and change any starter sign-in credentials. This app stores sensitive records in the browser and should only be used in a setup appropriate for your school's privacy requirements.

## Technology

A static HTML, CSS, and JavaScript app with IndexedDB/local browser storage, a service worker, and an installable web-app manifest. No server install is needed for the hosted version; Firebase is an optional cloud-sync integration.

## Project

- **Live app:** [afzal7220.github.io/shcool-managment-offline-software](https://afzal7220.github.io/shcool-managment-offline-software/)
- **Source:** [Afzal7220/shcool-managment-offline-software](https://github.com/Afzal7220/shcool-managment-offline-software)

<div align="center"><sub>Made for simpler, more dependable school administration.</sub></div>
