# 400 Pancartes Mots — Galerie hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 400_Pancartes_Mots »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/400_Pancartes_Mots/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique en pur HTML/CSS/JS. Aucun framework. Fonctionne intégralement
depuis le système de fichiers local (`file://`), sans connexion Internet.

## Ouverture locale

Double-cliquer sur **`index.html`** à la racine du dossier
`400_Pancartes_Mots`. La page d'accueil s'ouvre dans le navigateur par défaut.
Toutes les autres pages sont accessibles via les liens internes ou la barre
d'outils (bouton « Accueil »).

## Structure

```
400_Pancartes_Mots/
├── index.html                              ← Accueil racine
├── README.md                               ← Ce fichier
├── image/
│   ├── index.html                          ← Hub des collections d'images
│   ├── Pancartes_Mots_A/
│   │   ├── index.html                      ← Page 1 (images 1-50)
│   │   ├── page-2.html                     ← Page 2 (51-100)
│   │   ├── page-3.html                     ← Page 3 (101-150)
│   │   ├── page-4.html                     ← Page 4 (151-200)
│   │   └── 001.png … 200.png               ← 200 images
│   └── Pancartes_Mots_B/
│       ├── index.html                      ← Page 1 (images 1-50)
│       ├── page-2.html                     ← Page 2 (51-100)
│       ├── page-3.html                     ← Page 3 (101-150)
│       ├── page-4.html                     ← Page 4 (151-200)
│       └── 001.png … 200.png               ← 200 images
└── musique/
    ├── index.html                          ← Lecteur des 7 pistes audio
    └── Musique (1).mp3 … Musique (7).mp3
```

Total : **11 pages HTML** indexant **407 médias** (400 images + 7 audio)
répartis en **2 collections d'images** + **1 collection audio**.

## Fonctionnalités

### Trois menus centrés
Chaque page comporte, dans cet ordre fixe :
1. **Menu principal** (`nav.main-menu`) — 11 entrées vers les sections du site
   Pascal Delfosse en ligne, ouverture en nouvel onglet.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — quatre commandes :
   - **Musique** (gradient animé multicolore) ouvre `/musique/index.html` dans
     une fenêtre séparée de 480×380 px, persistante entre les navigations.
   - **Police** cycle sur 5 polices : Calligraphique (Special Elite), Courier,
     Georgia, Trebuchet, Verdana. Persistance dans `localStorage["font-idx"]`.
   - **Accueil** retour direct à `/index.html` (chemin relatif).
   - **Mode clair / sombre** bascule l'attribut `data-theme` sur `<body>`.
     Persistance dans `localStorage["theme"]`.

Le centrage horizontal est garanti par **triple verrouillage** :
- Couche CSS inline `!important` (`display:flex`, `justify-content:center`,
  `margin:0 auto`, `width:100%`, `float:none`).
- Couche `style=""` directement sur chaque élément (bat toute règle CSS).
- Couche JS one-shot au `DOMContentLoaded` via `el.style.setProperty(..., 'important')`.

### Galerie avec visionneuse plein écran
- Grille adaptative (`grid-template-columns: repeat(auto-fill, minmax(180px, 1fr))`).
- Formes de tuiles variées : rectangle, cercle, hexagone, losange, trapèze, carré
  (`clip-path` CSS, alternance selon position).
- Clic sur une image ouvre la **lightbox** plein écran.
- Navigation : flèches `←` `→` du clavier, ou boutons « Précédent / Suivant ».
- Fermeture : touche `Échap` ou bouton « ✕ Fermer ».
- Légende : nom du fichier + position dans la collection (ex. `001.png (1/50)`).

### Pagination
Les collections de plus de 50 images sont scindées en pages de 50.
Navigation : « ◀ Précédent », numéros (page courante en jaune moutarde, non
cliquable), « Suivant ▶ ». Les liens pointent vers `index.html`, `page-2.html`,
`page-3.html`, `page-4.html`.

### Charte visuelle automnale
Palette : orange brûlé (#B85C2C), brun (#6B3410), rouge brique (#C13B2E),
jaune moutarde (#D4A017), crème (#FFF8E7), brun sombre (#2D1B0A).

Motifs d'arrière-plan : feuilles mortes (radial-gradient pointillés),
bois (rayures diagonales), pluie (rayures verticales fines), variations par page.
Animation continue limitée au gradient du bouton Musique.

## Notes sur les ressources externes

Le site charge cinq ressources distantes depuis `filedn.eu` (favicons, deux
feuilles de style, un script d'enrichissement). **Toutes sont marquées
`onerror="this.remove()"`** : si le réseau est indisponible ou si une ressource
échoue, elle est silencieusement retirée du DOM, sans casser la page. Le CSS et
le JS nécessaires au fonctionnement (menus, lightbox, persistance, lightbox)
sont **inlinés dans chaque page**.

Le script `menu.js` distant est volontairement exclu : il écrasait
`header.innerHTML`, détruisant les boutons de la barre d'outils. Le menu
principal est reproduit en HTML inline à la place.

## Compatibilité navigateurs

Testé sur Chrome, Firefox, Edge récents (≥ 2 ans). Tout est encodé en UTF-8
sans BOM, déclaré `<html lang="fr">` et `<meta charset="UTF-8">`.

## Récapitulatif chiffré

| Métrique               | Valeur |
|------------------------|--------|
| Pages HTML produites   | 11     |
| Médias indexés         | 407    |
| Collections d'images   | 2      |
| Collection audio       | 1      |
| Ressources externes    | 5 (toutes optionnelles, échec silencieux) |
| Idempotence            | vérifiée (regen + diff = identique) |
| Liens cassés détectés  | 0      |
| Pages orphelines       | 0      |
