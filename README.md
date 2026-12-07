# Buzzword Bingo 🎯

An interactive multiplayer web game and printable card generator designed to help teams survive corporate meetings filled with clichés and jargon.

## Features

* **Real-Time Multiplayer Rooms:** Create a session and share a unique 6-character room code, direct invite link, or scannable QR code so teammates can join from their phones or laptops.
* **Unique 5×5 Bingo Cards:** Every player receives a uniquely shuffled board with a center **FREE SPACE**.
* **Customizable & Themed Word Banks:** Choose from pre-loaded decks (*Corporate Classic*, *Tech & Agile*, *All-Hands Townhall*) or add/remove your own custom meeting buzzwords.
* **Configurable Winning Rules:**
  * **Patterns:** Standard 5-in-a-Row (horizontal, vertical, diagonal), Four Corners, or Full Board Blackout.
  * **Winners:** Single Winner (first Bingo wins) or 1st, 2nd, and 3rd Place Podium.
* **Live Winner Verification:** When a player hits Bingo, everyone in the room is alerted immediately and shown the exact winning buzzwords so the team can verify they were actually spoken.
* **Print Mode (1 Card per Page):** Generate and print any number of unique, cleanly formatted bingo sheets for in-person conference room meetings.

## Tech Stack

* **Frontend:** Single-file HTML5, Tailwind CSS, and Vanilla JavaScript (`index.html`)
* **Backend & Real-Time Sync:** Firebase Firestore & Anonymous Authentication
* **Hosting:** GitHub + Vercel

## How to Run & Deploy

1. **Firebase Setup:**
   * Create a free project in the [Firebase Console](https://console.firebase.google.com/).
   * Enable **Cloud Firestore** and **Anonymous Authentication**.
   * Paste your web app `firebaseConfig` credentials into `CUSTOM_FIREBASE_CONFIG` inside `index.html`.
2. **Deploy to Vercel:**
   * Push `index.html` and `README.md` to a GitHub repository.
   * Import the repository into [Vercel](https://vercel.com) for instant, free HTTPS deployment.