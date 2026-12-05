# Itinerary Wina 23–25 Des 2026

Kalender trip yang bisa diedit bareng. Situs: https://kevinherman1104.github.io/itinerary_planner/

- `index.html` – aplikasinya (kalender drag & drop, versi per orang, bandingkan)
- `firebase-config.js` – konfigurasi Firebase (proyek `itinerary-planner-40044`)
- `firebase-sdk.js` – Firebase JS SDK 13.4.0 (app, auth, firestore) yang sudah dibundel
- `firestore.rules` – salinan Security Rules yang dipasang di Firebase console
- `.github/workflows/deploy.yml` – deploy otomatis ke GitHub Pages setiap push ke `main`

Data tersimpan di Firestore: `trips/wina2026/versions/{id}`, satu dokumen per versi.
