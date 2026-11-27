FinGuard - standalone build (no Base44 needed)
==============================================
Plain HTML/CSS/JavaScript. No build step.

TRY IT
  Double-click index.html. For install-to-home-screen, offline use and phone alerts, put it online over https:
    Netlify:  app.netlify.com/drop  (drag this whole folder in)
    GitHub Pages / Firebase Hosting also work.
  Keep these 4 files together: index.html, manifest.webmanifest, sw.js, icon.svg

WHAT'S IN THIS VERSION
  - Follows the phone's dark/light setting; back button on inner screens; safe-area spacing for notches;
    no pull-to-refresh bounce; buttons can't be text-selected.
  - Import money: bank statement CSV (FNB, Capitec, Absa and Standard Bank style layouts) or pasted bank SMS /
    your own words. Read on the phone, never uploaded. PDF, Excel and photos are NOT read in this version.
  - Compare prices (two shops, or auto-pick the cheaper), pamphlet entry, specials list. Prices marked "sample" are
    demo data until real prices are added.
  - Delete my account (Settings), with password check.

CLOUD ACCOUNTS (sync across devices)
  Use your own Firebase project (Email/Password sign-in + Firestore) and these Firestore rules:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /users/{uid} {
          allow read, write, delete: if request.auth != null && request.auth.uid == uid;
        }
      }
    }

  Without Firebase the app works and saves on that one device.

LIMITS TO KNOW
  - Prices and specials are saved per account. Sharing them between users needs a shared database (not in this build).
  - Pamphlet photos are shown on screen only while you type the deals; they are not saved or read automatically.
  - Deleting a cloud account was not tested against a live Firebase project.
  - isiZulu and Sesotho wording should be checked by native speakers.

NEW: Settings -> Appearance lets you pick Auto / Light / Dark. Auto follows the phone or computer.
If you ran an older version: open DevTools -> Application -> Service Workers -> Unregister, then hard refresh (Ctrl+Shift+R).
