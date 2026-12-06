# ClassDesk — Your Schoolwork, Organized.

**Tagline:** *Your Schoolwork, Organized.*

ClassDesk is a zero-dependency, offline-capable student productivity web application built with **HTML5, CSS3, and Vanilla JavaScript**.

---

## How to Run Locally

1. **Direct in Chrome/Edge:** Double-click `index.html` (or Right-click → **Open with → Google Chrome**).
2. **Local Static Server (recommended for full Service Worker & Web Crypto):**
   - `npx serve .` or `python -m http.server 8080` → open `http://localhost:8080`.

## How to Deploy Live on Netlify (Free)

1. Open [https://app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the `classdesk` folder (`index.html`, `manifest.webmanifest`, `sw.js`).
3. Netlify publishes an instant `https://....netlify.app` URL (HTTPS enables full PWA + Web Crypto AES-256-GCM encryption + File System Sync API).

## How Updates Roll Out to Both Old & New Users

- `sw.js` uses **Network-First** caching for `index.html`, `version.json`, and `manifest.webmanifest`, so online users get new deployments right away while offline users load from cache.
- Whenever you deploy a code update, bump `APP_VERSION` in `index.html`, `"version"` in `version.json`, and `CACHE_NAME` in `sw.js`:
  - **Old users** get a live **"Update Now"** notification (and automatic non-destructive `Store.migrateAndSanitize()` migration that keeps 100% of their existing tasks, practicals, marks, and notes intact).
  - **New users** immediately get the latest version on first visit.

---

## Key Features (v4.0)

- **Zero Default Tasks & Protected Persistence:** Starts completely clean with zero pre-loaded tasks. Tasks are mirrored across `localStorage` + `BACKUP_KEY` + `IndexedDB` (`ClassDeskDB`) and are never deleted without explicit confirmation.
- **Encrypted Vault & Device Transfer (`.cdesk`):** Uses Web Crypto API (`AES-256-GCM` + `PBKDF2-SHA256`) so downloaded `.cdesk` backups show only unreadable ciphertext in any text editor, and decrypt cleanly after login/upload on a new computer.
- **Same-Device Chrome ↔ Edge Sync File:** Link a single `.cdesk` file via the File System Access API so Chrome and Edge on the same PC can share data and survive browser data clears.
- **Startup Pending Reminder Window:** On opening or refreshing the app while tasks remain pending, displays a reminder popup listing all unfinished tasks with a large Close button at the bottom of the list.
- **Reminders & Messaging:** Browser notifications while open/PWA, plus 1-click **WhatsApp**, **SMS**, and **Calendar Alarm (`.ics` with `VALARM`)** actions for closed-app reminders.
- **Adaptive OS/Device Design:** Distinct styling and layout tailored for **macOS** (frosted glass sidebar & pill controls), **Windows** (Fluent sharp cards), **Tablet** (compact icon rail), and **Mobile** (floating bottom dock).
- **PDF Timetable Importer:** Upload a school/college timetable PDF inside **Planner/Timetable → 📄 Import Timetable PDF** to automatically extract days, times, subjects, and rooms into an editable preview and sync with Tomorrow's Bag.
- **Full Student Suite:** 18-field Tasks, Kanban, Calendar, Weekly Timetable & Tomorrow's Bag, Practical Tracker, Exams & Syllabus (7-day Panic Mode + Spaced Revision), Marks & Attendance (75% rule), Doubt List, Notice Board, Sticky Notes & 3D Flashcards, Focus Timer (Pomodoro + Web Audio ambient sounds), Insights, Gamification, and English/Hindi toggle.

---

## Known Limitations (Technical Browser Boundaries)

1. **Cross-Browser Storage Isolation:** Without linking a shared `.cdesk` sync file (Chrome/Edge Desktop) or adding a backend database, Chrome and Edge keep separate browser storage sandboxes, and clearing all site data wipes browser storage (re-open your linked `.cdesk` file or upload your encrypted `.cdesk` backup to restore).
2. **Closed-App Messages/Notifications:** A static Netlify frontend without a backend server cannot send automatic background SMS, WhatsApp messages, or Web Push notifications while the browser/app is closed. Use the built-in **Calendar Alarm (`.ics`)** export or 1-click **WhatsApp/SMS** buttons for device-level reminders when closed.
3. **LocalStorage Limit:** Browser LocalStorage is limited to ~5 MB per origin.
