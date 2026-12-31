# La marelle du CM2 — webapp (sans back)

Fichiers statiques : n'importe quel hébergement HTTPS suffit (GitHub Pages, Netlify, Cloudflare Pages, un nginx…).
Le service worker exige HTTPS (ou localhost).

Tester en local : `python3 -m http.server 8000` puis http://localhost:8000

Installer sur le téléphone : ouvrir l'adresse, puis
- Android (Chrome) : menu ⋮ > « Installer l'application »
- iPhone (Safari) : Partager > « Sur l'écran d'accueil »

Les étoiles sont stockées dans le localStorage du téléphone. Après une mise à jour des fichiers, changer `V` dans sw.js (marelle-v2…) pour forcer le rafraîchissement.
