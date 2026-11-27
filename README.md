# FinGuard

A money app for South African students and families, built as a lightweight Progressive Web App (plain HTML, CSS and JavaScript with no build step).

**Live demo:** https://kholofelo2008.github.io/FinGuard/

## Features
- **Import transactions** from bank statement CSVs (FNB, Capitec, Absa and Standard Bank layouts) or pasted bank SMS. Files are read on the device and never uploaded.
- **Compare prices** between two shops, auto-pick the cheaper one, and keep a specials list.
- **Scam checks** that flag warning signs, such as being asked for a PIN or told to keep things secret.
- **Savings goals** and budgeting.
- **Works offline** and installs to the home screen (service worker and web manifest).
- **Optional cloud sync** with Firebase Auth and Firestore. Each user can access only their own data.
- **Light and dark themes**, with English, isiZulu, Sesotho and Afrikaans wording.

## Run it
Open `index.html` in a browser. For offline use and installing on a phone, serve it over HTTPS, for example with GitHub Pages or Netlify.

## Tech
HTML, CSS, vanilla JavaScript, Service Worker, Web App Manifest, Firebase (Auth and Firestore).

## Team
Built by Kholofelo Maluleke ([@kholofelo2008](https://github.com/kholofelo2008)) with friends.
