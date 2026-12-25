# Où placer mon argent

Simulateur gratuit pour décider où placer son argent, avec le vrai calcul de l'impôt :

- **Quelle enveloppe ?** Livrets, PEA, assurance-vie, PER, compte-titres, SCPI, à effort d'épargne égal et frais réels.
- **Ce logement est-il rentable ?** Rendements, cash-flow, TRI, sensibilité au prix et au loyer.
- **Quel régime locatif ?** Location nue, LMNP, meublé de tourisme, SCI à l'IS.
- **Immobilier ou bourse ?** et **Acheter ou louer ?**
- **Le prochain euro :** répartition calculée selon vos plafonds, vos projets et votre épargne de précaution.
- **Que recevront mes héritiers ?** Succession, assurance-vie, donations et tous les dispositifs de transmission.

Vos données ne quittent jamais votre appareil : elles restent dans votre navigateur et dans les fichiers que vous enregistrez. Aucun cookie, aucune mesure d'audience.

> Outil pédagogique : il ne constitue pas un conseil en investissement, fiscal ou juridique. Les règles fiscales sont celles de l'année indiquée dans l'outil.

## Utiliser l'outil

Ouvrez l'adresse du site. Pour l'installer comme une application (icône, fonctionnement hors connexion) :

- **Ordinateur (Chrome, Edge) :** icône d'installation à droite de la barre d'adresse.
- **iPhone (Safari) :** bouton Partager, puis « Sur l'écran d'accueil ».
- **Android (Chrome) :** menu ⋮, puis « Installer l'application ».

Pensez à enregistrer votre fichier (bouton « Enregistrer ») : le navigateur garde une copie de travail, mais elle peut être effacée avec les données de navigation.

## Mettre le site en ligne avec GitHub Pages

1. Créez un compte sur [github.com](https://github.com) si vous n'en avez pas.
2. Créez un dépôt : bouton **New**, nom `arbitrage-placements`, visibilité **Public**, puis **Create repository**.
3. Sur la page du dépôt, cliquez sur **uploading an existing file** et glissez **tout le contenu du dossier** (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.nojekyll` et le dossier `icons`). Validez avec **Commit changes**.
   Le fichier `.nojekyll` est masqué par défaut sur Mac (Cmd + Maj + . pour l'afficher) ; il n'est pas indispensable.
4. Allez dans **Settings › Pages**. Sous **Build and deployment**, choisissez **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
5. Après une à deux minutes, l'adresse s'affiche en haut de cette page : `https://votre-pseudo.github.io/arbitrage-placements/`.

## Mettre à jour

Remplacez `index.html` dans le dépôt (Add file › Upload files). Si vous modifiez aussi les icônes ou le fichier `sw.js`, changez le numéro `ou-placer-v1` dans `sw.js` pour forcer la mise à jour des applications installées.

Chaque année, après la loi de finances, vérifiez les paramètres dans **Hypothèses et fiscalité**, puis passez « Année des règles fiscales » à la nouvelle année.

## Licence

Aucune licence n'est indiquée : le code est visible, mais sa réutilisation n'est pas autorisée par défaut. Pour permettre aux autres de le réutiliser, ajoutez un fichier `LICENSE` (par exemple MIT) depuis GitHub : Add file › Create new file › nommez-le `LICENSE` › Choose a license template.
