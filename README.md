# PulseCare

**PulseCare: A Bilingual Mobile Application to Support Self-Monitoring, Medication Adherence, and Early Risk Detection in Adults with Hypertension**

PulseCare is a bilingual (Arabic/English), responsive, offline-capable educational web app designed to support adults living with hypertension.

## Features
- No login or account required.
- Separate sections: Dashboard, BP Tracker, Medications, Lifestyle & Education, Safety & Red Flags, Health Reports, My Health File, Settings & Backup.
- Blood pressure and pulse logging with date/time and notes.
- Medication list with a simple taken/not-taken status.
- Bilingual interface with RTL Arabic layout.
- Local browser storage.
- JSON backup and restore.
- Printable health summary (Print / Save PDF).
- Basic offline caching through a service worker.

## Run locally
Open `index.html` in a browser. For full PWA/offline service-worker support, run through a local static server (for example VS Code Live Server).

## Publish on GitHub Pages
1. Create a new GitHub repository (for example `PulseCare`).
2. Upload all files and folders from this ZIP to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages deployment and open the published URL.

## Important clinical and privacy notes
- PulseCare is an educational self-monitoring aid, not a medical device and not a substitute for clinician advice, diagnosis, or treatment.
- The app does not diagnose hypertension, set individualized targets, continuously monitor users, or send emergency alerts.
- Red-flag guidance is educational. For emergency symptoms such as chest pain, severe shortness of breath, fainting, new one-sided weakness/numbness, facial drooping, speech difficulty, sudden vision changes, or sudden severe headache, users should contact local emergency services immediately.
- A reading above 180 systolic and/or 120 diastolic should be repeated after at least one minute. Persistent very high readings require urgent clinical guidance; emergency symptoms require emergency services.
- Medication doses must never be changed based only on the app.
- Data is stored in the current browser on the current device. Users should export backups regularly and avoid shared devices. There is no cloud sync or encryption layer in this student-project prototype.
- The app is not connected to emergency services or healthcare providers.

## Project structure
```text
PulseCare/
├── index.html
├── styles.css
├── app.js
├── manifest.json
├── sw.js
├── README.md
└── assets/
    └── icon.svg
```

## Academic project title
PulseCare: A Bilingual Mobile Application to Support Self-Monitoring, Medication Adherence, and Early Risk Detection in Adults with Hypertension
