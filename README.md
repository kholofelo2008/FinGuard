# FinGuard

**Live demo:** https://kholofelo2008.github.io/FinGuard/

FinGuard is a money app for South African students and families. I built it with friends because we kept running out of money before month-end and getting scam messages we weren't sure about. It's a Progressive Web App made with plain HTML, CSS and JavaScript, with no build step.

## Features
- **Import transactions** from FNB, Capitec, Absa and Standard Bank statement CSVs, or from pasted bank SMSes. Files stay on your phone and are never uploaded.
- **Compare prices** between two shops and keep a specials list.
- **Scam checks** that flag warning signs, like being asked for your PIN or told to keep something secret.
- **Savings goals** and a simple budget.
- **Works offline** and installs to your home screen.
- **Optional cloud sync** with Firebase, where each person can only see their own data.
- Light and dark themes, in English, isiZulu, Sesotho and Afrikaans.

## Run it
Open `index.html`. For offline use and installing on a phone, serve it over HTTPS (GitHub Pages works).

## Tech
HTML, CSS, JavaScript, Service Worker, Web App Manifest, Firebase Auth and Firestore.

## What I learned
Every bank formats its CSV differently, so the importer was the hardest part. I also learned to keep people's financial data on their own device unless they choose to sync it.

## Team
Built by Kholofelo Maluleke ([@kholofelo2008](https://github.com/kholofelo2008)) with friends.
