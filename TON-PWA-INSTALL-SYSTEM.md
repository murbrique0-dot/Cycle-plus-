# TON PWA INSTALL SYSTEM — CYCLE+

Le système commun d'installation PWA est intégré à CYCLE+.

- `ton-pwa-config.js` : identité et consignes de CYCLE+.
- `ton-pwa-install.js` : logique commune d'installation navigateur.
- `manifest.webmanifest` : identité PWA existante de CYCLE+.
- `sw.js` : cache hors ligne, version `cycle-plus-v104`.

Le bouton existant `installApp` est conservé. Le système utilise l'invite native du navigateur lorsqu'elle est disponible ; sinon, il affiche les consignes adaptées à l'appareil.

Pour installer : HTTPS requis, puis utiliser le bouton ou le menu du navigateur. Sur iPhone/iPad, passer par Safari > Partager > Sur l'écran d'accueil.

La présence des fichiers et leur cohérence ont été vérifiées dans GitHub. L'installation réelle doit encore être validée sur un navigateur/appareil et le déploiement public doit être confirmé.
