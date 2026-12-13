FinDeck - how to put it on your iPhone
======================================

Files in this folder (keep them together, all in one folder, no sub-folders):
  index.html, seed.json, sw.js, manifest.webmanifest,
  icon-192.png, icon-512.png, apple-touch-icon.png

STEP 1 - Put the folder online (free)
-------------------------------------
Option A (easiest, needs a computer):
  1. Unzip this file.
  2. Open https://app.netlify.com/drop in a browser and sign up (free).
  3. Drag the whole unzipped folder onto the page.
  4. Netlify gives you a link like https://something.netlify.app
     Rename it in Site settings to something hard to guess, and do not share it.

Option B (phone or computer, GitHub Pages):
  1. Make a free account at github.com, create a new PUBLIC repository.
  2. Add file > Upload files, and upload all 7 files above.
  3. Settings > Pages > Branch: main > Save. Your link appears after a minute.

STEP 2 - Install on the iPhone
------------------------------
  1. Open your link in SAFARI (not Chrome).
  2. Tap Share > Add to Home Screen > Add.
  3. Open FinDeck from the home screen. The first launch loads your starter data
     (loans, EMIs, chitty, LIC, cards) from seed.json. After that it works offline.

Privacy
-------
  - Your data is stored only on your phone, inside the app. Nothing is sent anywhere.
  - seed.json holds your starting loan and card figures. After the first launch you
    can delete seed.json from the website if you want; the app keeps working.
  - Use More > Set a PIN, and More > Save backup file regularly.
  - Never type full card numbers, CVVs, PINs or passwords into the app.

Check these starter figures (marked with an amber note in the app)
------------------------------------------------------------------
  - Phone loan start year assumed 2026.
  - Personal loan 1,00,000 / 4,000: tenure assumed 25 months. Lender not given.
  - LIC treated as 9,099 per half-yearly premium, 20 premiums, 2 already paid.
  - Chitty 2 due day assumed 15th. WiFi due day assumed 20th.
  - Every instalment whose date is before today is counted as already paid.
  - Card EMIs: monthly amount = total / months (4,702.11 and 5,456.58).
  - HDFC card outstanding 22,559 is entered as given, separate from the EMIs.
Tap any item in the Loans tab to correct it.
