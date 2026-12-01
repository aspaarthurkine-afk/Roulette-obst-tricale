# Roulette obstétricale

Application web pour le suivi de grossesse : roulette que l'on fait tourner à la main, terme (SA + jours) saisi ou calculé, date prévue d'accouchement, hauteur utérine attendue, calendrier du suivi prénatal, congé maternité, et envoi du calendrier à la patiente (message ou fiche PDF d'une page).

Elle s'installe sur téléphone, tablette et ordinateur, puis fonctionne hors connexion. Aucune donnée de patiente n'est enregistrée ni envoyée : tout est calculé dans le navigateur.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'application |
| `manifest.webmanifest` | Nom, couleurs et icônes pour l'installation |
| `sw.js` | Fonctionnement hors connexion |
| `icons/` | Icônes de l'application |
| `.nojekyll` | Indique à GitHub de servir les fichiers tels quels |

## Mettre en ligne avec GitHub Pages

1. Sur github.com, créez un nouveau dépôt **public** (par exemple `roulette-obstetricale`).
2. Dans le dépôt : **Add file → Upload files**, glissez **le contenu** du dossier (pas le dossier lui-même), y compris le dossier `icons`, puis **Commit changes**.
   Le fichier `.nojekyll` est caché sur Mac et Windows : s'il n'est pas envoyé, ce n'est pas grave.
3. **Settings → Pages** : dans *Build and deployment*, Source = **Deploy from a branch**, Branch = **main**, dossier **/ (root)**, puis **Save**.
4. Après une à deux minutes, l'adresse s'affiche en haut de cette page :
   `https://VOTRE-PSEUDO.github.io/roulette-obstetricale/`

## Installer l'application sur chaque appareil

Ouvrez l'adresse ci-dessus, puis :

- **iPhone / iPad (Safari)** : bouton Partager → **Sur l'écran d'accueil**.
- **Android (Chrome)** : menu ⋮ → **Installer l'application** (ou *Ajouter à l'écran d'accueil*).
- **Ordinateur (Chrome ou Edge)** : icône d'installation à droite de la barre d'adresse.

Ouvrez-la une fois avec une connexion pour qu'elle soit disponible hors ligne ensuite.

## Mettre à jour l'application

### Avec de nouveaux fichiers (par exemple fournis par Claude)
1. Dans le dépôt : **Add file → Upload files**, glissez les fichiers modifiés (`index.html`, `sw.js`…). Les fichiers du même nom sont remplacés.
2. **Commit changes**. GitHub Pages republie le site en une à deux minutes (onglet **Actions** : coche verte = en ligne).

### Directement sur GitHub (petites retouches)
1. Cliquez sur le fichier (par exemple `index.html`), puis sur le **crayon** (Edit this file).
2. Modifiez, puis **Commit changes**.
   - Couleurs : en haut de `index.html`, dans `:root`, chaque variable a deux valeurs `light-dark(mode clair, mode sombre)` ; `--rose` est la couleur principale (violet mauve).
   - Textes : cherchez la phrase avec Ctrl+F (Cmd+F sur Mac) dans l'éditeur.

### À chaque mise à jour
- Dans `sw.js`, augmentez le numéro : `const VERSION = 'roulette-v2';` → `'roulette-v3'`, etc. Sans cela, les appareils où l'app est installée gardent l'ancienne version.
- Sur les appareils, fermez puis rouvrez l'application (deux fois si besoin).

## Envoi à la patiente

- **Copier le message** : à coller dans un SMS, WhatsApp ou un mail.
- **Partager le message / la fiche PDF** : sur téléphone, ouvre directement le menu de partage (Messages, WhatsApp, Mail…).
- **Sur ordinateur**, la fiche PDF se télécharge et peut être jointe à un mail.

## Repères utilisés

- Datation échographique : formule de Robinson, LCC de 45 à 84 mm.
- DPA : convention française (début de grossesse + 9 mois ≈ 41 SA) ou OMS (DDR + 280 j).
- Hauteur utérine : 4 cm par mois révolu jusqu'au 7e mois, puis 30 cm au 8e et 32 cm au 9e (± 2 cm).
- Calendrier : repères du suivi prénatal en France.

Outil d'aide au calcul : il ne remplace ni le jugement clinique ni le protocole de la maternité.
