# cdpicard86-bot-ptcg-counter
# PTCG Damage Counter Master

Application web progressive (PWA) légère, rapide et utilisable **100 % hors ligne** pour suivre les marqueurs de dégâts, les PV et le temps de jeu lors de vos parties physiques du **Jeu de Cartes à Collectionner Pokémon (JCC)**.

## Fonctionnalités principales

- **Gestion complète du plateau :** Suivi du Pokémon Actif et du Banc (5 emplacements standards extensibles à 8 pour les cartes Stade comme *Abîme Zéro*), avec échange instantané Actif/Banc lors des retraites.
- **Marqueurs de dégâts & PV Max :** Ajout/retrait rapide (`-10`, `+10`, `+50`, `+100`), saisie libre des PV maximums par carte et bascule entre l'affichage des dégâts cumulés ou des PV restants.
- **Scanner de cartes intégré :** Capture photo via la caméra du smartphone avec reconnaissance de texte locale (Tesseract.js) et recherche des versions françaises via l'API TCGdex pour remplir automatiquement le nom et les PV.
- **Détection de K.O. et fin de partie :** Animation pulsante lorsqu'un Pokémon atteint 0 PV et détection automatique des conditions officielles de défaite (plus de Pokémon en jeu ou toutes les cartes Récompense récupérées).
- **Mode 1 ou 2 joueurs :** Affichage standard ou écran partagé avec rotation à 180° pour jouer face à face sur un seul téléphone.
- **Outils de match :** Minuteur officiel de **40 minutes** recalibré sur l'horloge réelle (résiste à la mise en veille), compteur de cartes Récompense, marqueur VSTAR, États Spéciaux, lancer de pièce, bouton Annuler et maintien de l'écran allumé (*Screen Wake Lock*).
- **Sauvegarde automatique :** L'état de la partie est enregistré en continu dans le stockage local (`localStorage`) pour reprendre instantanément après verrouillage ou fermeture.

---

## Déploiement sur GitHub Pages

1. Créez un nouveau dépôt **Public** sur [GitHub](https://github.com/) (par exemple `ptcg-counter`).
2. Importez les fichiers suivants à la racine du dépôt (**Add file > Upload files**) :
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `README.md`
3. Allez dans **Settings > Pages**.
4. Sous **Build and deployment > Source**, sélectionnez **Deploy from a branch**, choisissez la branche **`main`** et le dossier **`/ (root)`**, puis cliquez sur **Save**.
5. Après quelques instants, votre application sera accessible en HTTPS à l'adresse :
   `https://<votre-pseudo>.github.io/ptcg-counter/`

---

## Installation sur smartphone (PWA)

1. Ouvrez l'URL GitHub Pages sur votre téléphone (avec internet activé lors du premier lancement pour mettre l'application en cache).
2. **Android (Chrome) :** Appuyez sur le menu `⋮` puis **Ajouter à l'écran d'accueil** (ou **Installer l'application**).
3. **iPhone / iPad (Safari) :** Appuyez sur l'icône **Partager** puis **Sur l'écran d'accueil**.

---

## Mise à jour de l'application

Si vous modifiez le code de `index.html`, pensez à incrémenter le numéro de version dans `sw.js` (`const CACHE_NAME = 'ptcg-counter-cache-v2';`) afin que les téléphones téléchargent automatiquement la nouvelle version.
