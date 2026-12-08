# 🌐 Mettre le site du club en ligne avec GitHub Pages

Le site, c'est le dossier **`docs/`** du projet : il n'y a qu'**un seul zip**, `Lou_Honda_Vinasse_Club_v3.2.zip`.
- En ligne (GitHub Pages), ce dossier sert de **site public** : on prépare la soirée, on révise, on rejoint le jeu.
- Pendant la soirée, ce **même site** est servi par le téléphone de l'hôte à l'adresse **/club/**, sans Internet.
  L'onglet 🎮 Jouer devient alors 🍷 **Voter**.

C'est gratuit, ça prend environ 10 minutes et il n'y a rien à installer.

Tu obtiens une adresse du type **https://ton-pseudo.github.io/vinasse-club/**, à mettre dans le groupe WhatsApp.
Chacun y trouve, sans compte et sans rien installer :
- les fiches pour apprendre : cépages, régions, vins du monde, appellations, les bases, les domaines du SAVIM ;
- le quiz, le calculateur « Ma bouteille » et les règles ;
- l'onglet 🎮 **Jouer**, pour rejoindre la soirée.

En https, le site se garde aussi dans le téléphone : il s'ouvre même sans réseau. On peut l'ajouter à l'écran d'accueil comme une appli.

## 1. Créer le compte et le dépôt
1. Va sur **github.com** → *Sign up*. Ton pseudo apparaîtra dans l'adresse.
2. En haut à droite : **+** → **New repository** :
   - *Repository name* : `vinasse-club`, sans espace ni accent ;
   - coche **Public** (GitHub Pages est gratuit pour les dépôts publics) ;
   - **Create repository**.

## 2. Déposer le dossier `docs`
1. Dézippe **`Lou_Honda_Vinasse_Club_v3.2.zip`** sur ton PC.
2. Dans le dépôt : **Add file** → **Upload files**.
3. Ouvre le dossier dézippé et **glisse le dossier `docs` lui-même** (pas son contenu) dans la page :
   le dépôt doit contenir un dossier `docs` avec `index.html` dedans.
   Ne mets **que** `docs` : ni `server`, ni `js`, ni le reste.
4. En bas : **Commit changes**.

## 3. Activer la publication
1. **Settings** → menu de gauche **Pages**.
2. *Source* : **Deploy from a branch** ; *Branch* : **main** et le dossier **/docs** → **Save**.
3. Attends 1 à 2 minutes et recharge la page. L'adresse apparaît (« Your site is live at… »).

## Le jour de la soirée
- **L'hôte** lance le jeu sur son Android : `vinasse` dans Termux.
- **Les invités** se connectent au Wi-Fi de la soirée, ouvrent le site → 🎮 **Jouer** → 📷 **Scanner le QR de l'hôte**,
  ou tapent l'adresse affichée sous le QR. Le site retient cette adresse pour la fois suivante.
- Le jeu **ne passe pas par Internet** : il tourne sur le téléphone de l'hôte, le site sert seulement de porte d'entrée.
  Scanner le QR « Vote » avec l'appareil photo fonctionne toujours aussi.

## Mettre à jour le site
- **Après avoir changé une règle** (`js/config.js`) **ou les fiches** : dans le dossier du projet, lance `node tools/build_site.js`.
  Il recopie les règles, sans le code animateur, ainsi que les fiches et les données dans `docs/`. `LANCER_TESTS.bat` te prévient si tu as oublié.
- **Pour ajouter un pays ou un cépage étranger** : modifie `docs/data/monde.js`. Grands domaines, vocabulaire, accords… : `docs/data/savoirs.js`.
- **Ensuite, sur GitHub** : ouvre le dossier `docs` du dépôt → *Add file → Upload files*, glisse les fichiers modifiés (ils remplacent les anciens), puis **Commit changes**.
- **Le téléphone de l'hôte** prend la nouvelle version en réinstallant le zip, comme d'habitude.
  Pour que les téléphones prennent la nouvelle version tout de suite, change aussi le numéro `CACHE` en haut de `sw.js`.

## Bon à savoir
- Le dépôt est **public** : n'y mets que le dossier `docs`, jamais le dossier `server`, ni `js/config.js`, ni des données de soirée, ni des sauvegardes.
- Le code animateur n'est **pas** dans le site : `tools/build_site.js` le retire exprès.
- GitHub Pages ne peut que **montrer** des pages : les votes restent sur le téléphone de l'hôte.
