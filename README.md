# Take Your Meds — Vercel Demo Website

A responsive, interactive student-project demonstration website for **Take Your Meds – Smart Medication Reminder and Tracking System**.

## Features in this demo

- Dashboard with daily dose counts and adherence snapshot
- Create, edit and delete medication courses
- Add, edit, search, filter and delete medicines
- Multiple daily reminder times per medicine
- Taken, Skip and Snooze (10 minutes) actions
- In-app reminder alerts while the page is open
- Optional browser notification test
- Searchable medication activity history
- Weekly adherence summary and visual activity chart
- Registration, login and logout screens
- Browser-local accounts with PBKDF2-SHA-256 password hashing and per-account demo data
- One-click sample demo access for presentations
- Demo data persists in the current browser using `localStorage`
- Responsive layout for laptop, tablet and mobile

## Deploy to Vercel

This is a static front-end demo. A small `package.json` is included so npm-based tools and Vercel can recognize the project. It has no npm dependencies and does not need a frontend framework.

### Option 1 — Deploy with GitHub (recommended)

1. Extract this project folder.
2. Create a new GitHub repository and upload all files, keeping the folder structure:
   - `index.html`
   - `assets/css/styles.css`
   - `assets/js/app.js`
   - `vercel.json`
3. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
4. Import the GitHub repository.
5. In project configuration, select **Other** as the framework preset.
6. Use the included Vercel settings: Build Command `npm run build` and Output Directory `.`. The included build script intentionally performs no compilation because this is a plain HTML/CSS/JavaScript site.
7. Click **Deploy**. Vercel will provide a public URL.

### Option 2 — Deploy with Vercel CLI

Install Node.js, then run these commands from the folder that contains `package.json`:

```bash
npm install -g vercel
cd take-your-meds-vercel
vercel
```

Do **not** run `npm install` to add application dependencies; this project has none. If you do run it, it should complete without installing packages.

Follow the prompts. For a production deployment, run:

```bash
vercel --prod
```

## Run locally on Windows

This project includes a tiny local server written with Node.js built-in modules, so no extra npm packages or Python installation are needed.

1. Open this project folder in VS Code (the folder that contains `package.json` and `server.js`).
2. Open Terminal → New Terminal.
3. Run:

```powershell
npm.cmd run dev
```

4. Keep the terminal open and open this exact address in Chrome:

`http://127.0.0.1:8000/`

The terminal should print the same address when the server starts. Do not open `0.0.0.0`, `[::]`, or a Vercel URL for local testing. Press `Ctrl+C` in the terminal to stop the server.

If port 8000 is already in use, close the other local server or start with a different port in PowerShell:

```powershell
$env:PORT=8001; npm.cmd run dev
```

Then open `http://127.0.0.1:8001/`.

## Account demo: register, sign in and sign out

1. Open the website and choose **Create account**.
2. Enter a name, email address and password (minimum 8 characters), then confirm the password.
3. The site opens the dashboard. Your browser keeps your demo data in a separate local storage key for that account.
4. Use the sign-out arrow at the bottom of the sidebar to return to the sign-in screen.
5. Sign in with the same email and password to reopen that account.
6. For a fast lecturer presentation, choose **Explore with sample demo** on the sign-in screen.

The demo hashes passwords in the browser with PBKDF2-SHA-256 and a unique random salt. This is a learning/demo feature only: all accounts and password hashes are stored in browser `localStorage`, which users can inspect or modify. It is **not server-side authentication** and must not be used to protect real accounts or sensitive information.

## Important project limitations

This is a **presentation-ready front-end demo**, not a production medical-record system. User accounts and demo information are stored in the visitor's browser using `localStorage`; they are not shared between users or devices, and they are not protected by server-side authentication. Browser reminders work only while the page is open. Browser notifications require permission and browser support. A deployed Vercel static site does not provide a persistent SQLite database by itself.

For a real multi-user version, connect the interface to a backend API and a hosted database such as Supabase or Neon. Do not use a local SQLite file as persistent storage for a Vercel serverless deployment. Never enter real patient or sensitive medical information into this demo.

## Technology note

The requested Python/Tkinter/SQLite stack is suited to a desktop application. This Vercel-deployable demo uses HTML, CSS and JavaScript for the browser interface. The original Python/SQLite implementation can be developed separately or connected through a hosted API and database.

## Suggested live demonstration sequence

1. Open the dashboard and explain the daily overview.
2. Open **My medicines** and add a sample medicine with two reminder times.
3. Add a medication course, then edit a medicine.
4. Open **Reminders** and demonstrate **Taken**, **Skip** and **+10 min**.
5. Click **Test reminder** to show the simulated reminder and optionally allow a browser notification.
6. Open **Medication history** to show recorded actions.
7. Open **Reports & insights** to explain the weekly adherence visualisation.
8. Use **Reset sample data** in the sidebar tip card to restore the current account's sample data, then use the sign-out arrow to return to the login screen.

**Safety:** This software is for academic demonstration only. It does not prescribe medicines, calculate doses or replace advice from a qualified healthcare professional.
