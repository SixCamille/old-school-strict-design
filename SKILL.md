---
name: old-school-strict-design
description: Concevoir, refondre ou auditer un frontend strict en HTML/CSS natifs, avec composition principalement en inline-block, conteneur de contenu fixe, espacements rigoureux, variables centralisées, typographie à deux polices et amélioration progressive. Utiliser pour les vitrines, pages éditoriales et interfaces simples quand une approche CSS old-school maîtrisée est demandée ; ne pas l’imposer à un système existant fondé sur Grid ou Flexbox sans demande explicite.
---

# Old School Strict Design

Produire une interface sobre, maîtrisée et durable avec des primitives HTML/CSS natives. La discipline du système, la lisibilité et la cohérence des espacements priment sur les effets ou les conventions de frameworks.

## Priorités

- Les instructions explicites de la personne, le kit visuel et les conventions du projet priment sur ce skill et sur tout autre conseil de design générique.
- Examiner les assets, tokens et composants existants avant de créer une direction ou une primitive concurrente.
- Ne pas ajouter de dépendance, framework, bibliothèque ou étape de build sans accord explicite.
- Garder le HTML sémantique et le contenu essentiel accessible sans JavaScript. Réserver JavaScript à l’amélioration progressive.
- Ne jamais inventer de contenu, de chiffre, de preuve ou d’asset absent du projet.

## Version du skill

- Le skill est versionné dans le dépôt git `https://github.com/SixCamille/old-school-strict-design` (branche `main`).
- Installer le skill sous forme de clone git quand c’est possible : `git clone https://github.com/SixCamille/old-school-strict-design.git` dans le dossier personnel des skills, ou sous-module git (`git submodule add`) dans un projet qui accepte les sous-modules. Éviter la copie simple de fichiers : elle empêche la vérification automatique de version.
- Avant de l’appliquer, vérifier que la copie locale est à jour : si le dossier du skill est un clone git, lancer `git fetch` puis comparer `HEAD` avec `origin/main`.
- Si la copie est en retard, récupérer la dernière version avant de l’appliquer. Si elle n’est pas un clone git ou si la vérification est impossible, le signaler sans bloquer le travail.
- Quand une copie simple existe déjà dans un projet, proposer de la convertir en clone git ou en sous-module si le projet le permet.

## Architecture de page

- Séparer systématiquement le bloc pleine largeur de son contenu limité : le parent porte le fond, les ombres et les séparations ; un `.container` intérieur porte seulement le contenu.
- Centraliser la largeur maximale dans une variable. À défaut de valeur définie par le projet, utiliser `1200px` comme point de départ pour le conteneur principal.
- Garder les marges latérales du conteneur symétriques et les réduire aux breakpoints, sans limiter la largeur du parent de section.
- Composer principalement avec `display: inline-block`, des largeurs en pourcentage et `vertical-align`. Ne pas utiliser Grid ni Flexbox.
- Pour neutraliser les blancs entre `inline-block`, `font-size: 0` est permis sur le parent à condition de rétablir explicitement la taille de police sur les enfants.
- Garder une marge de sécurité dans les rangées inline : éviter que les largeurs et les espaces résiduels dépassent `100%`.
- Sur écran étroit, empiler les blocs plutôt que comprimer le texte ou les contrôles.
- Pour une page autonome (connexion, inscription, erreur) qui doit tenir sans scroll sur bureau, centrer verticalement le contenu sans Flexbox ni Grid : `main` en `display: table` avec `height: 100vh` (traité comme hauteur minimale, le tableau s’allonge si le contenu dépasse), une cellule en `display: table-cell; vertical-align: middle`, et un conteneur intérieur pour la largeur maximale et les marges latérales.
- Donner au contenu la même marge en haut et en bas de la fenêtre, et prévoir une échelle d’espacement locale plus compacte plutôt que de modifier les tokens partagés avec le reste de l’application.

## Alignement et rythme

- Aligner le contenu sur les deux axes du conteneur : une liste, une grille ou un tableau n’a pas de padding extérieur. Supprimer le padding gauche du premier élément et le padding droit du dernier, y compris quand les breakpoints redistribuent les colonnes.
- Réserver les séparations internes aux éléments eux-mêmes ; ne pas les reporter sur les bords du conteneur.
- Donner à un titre et à son texte la même largeur maximale et le même alignement. Pour un texte court, limiter l’ensemble à une moitié du conteneur au lieu de l’étirer sur toute la largeur.
- Mettre en valeur une idée clé par la structure et la composition avant d’ajouter des ornements.
- Dans une rangée de colonnes `inline-block`, centrer verticalement un bloc sur l’autre avec `vertical-align: middle` sur les deux blocs, pas avec un padding compensatoire.
- Ne pas laisser de padding décoratif en haut d’une colonne : le premier élément (logo, titre) démarre au bord haut du bloc.
- Prévoir un espace net sous un logo placé au-dessus d’un titre (par exemple 3 rem) et vérifier la valeur calculée.
- Centrer un symbole de tête (carré, losange, point, tiret, flèche) sur la hauteur optique du texte plutôt que sur la ligne de base : viser environ `0.36em` au-dessus de la ligne de base pour des capitales et `0.31em` pour des bas de casse, avec `vertical-align: calc(...)` en `em`. Un simple `vertical-align: middle` laisse les symboles trop bas sur des capitales ; vérifier sur un rendu agrandi 2x.

## Unités et espacements

- Donner la priorité à `em`, `rem`, `vh`, `vw` et `%`.
- Utiliser `rem` pour l’échelle structurelle des marges et paddings. C’est obligatoire dans un conteneur ayant `font-size: 0`, où une valeur en `em` tomberait à zéro.
- Réserver les pixels aux seuils des media queries, à la largeur maximale du conteneur principal et, si nécessaire, aux grandes marges de page.
- Définir une échelle courte d’espacement sous forme de variables et s’y tenir. Des éléments de même niveau reçoivent les mêmes marges et paddings.
- Prévoir davantage d’espace entre deux groupes qu’à l’intérieur d’un groupe. Un titre reste visuellement lié à son texte, puis l’ensemble est clairement séparé du média ou du bloc suivant.
- Contrôler les valeurs calculées, pas seulement les variables déclarées.

## Couleurs et contraste

- Centraliser toutes les couleurs dans des variables, dans une couche de tokens dédiée.
- Conserver les couleurs littérales dans la couche de tokens. Les SVG de marque peuvent reprendre les valeurs du kit lorsqu’ils ne peuvent pas hériter des variables de la page.
- Accentuer quelques mots seulement avec la couleur d’accent, jamais des phrases entières. Un signe d’accent unique et cohérent, par exemple un point final coloré, suffit pour les titres principaux.
- Vérifier le contraste du texte secondaire sur chaque fond où il apparaît, pas seulement sur le fond dominant du site.
- Fonds sombres : limiter le noir pur à un coin (par exemple haut gauche) sur une petite partie de la diagonale, puis passer progressivement au bleu nuit dans la zone de contenu. Superposer dégradés linéaires et radiaux dans une variable de fond unique. Vérifier que le centre du contenu reste bleu foncé et que le noir n’occupe pas la page.
- Carte ou panneau de formulaire : choisir une surface intermédiaire entre la surface de base et une version trop claire, avec une bordure plus claire que la surface et des coins carrés dans un langage carré. Contrôler le contraste avec le fond réel.
- Relever le contraste du texte secondaire (libellés, textes courants) et utiliser une couleur de bordure de champ assez claire pour rester visible sur la carte et sur le fond.
- Un accent chaud très saturé (orange) en contour et en texte sur fond sombre peut paraître tranchant : préférer une teinte plus douce comme le pêche, ou réserver l’orange saturé à un petit symbole.
- Pour un dégradé de bouton, rester entre deux teintes froides voisines et assez contrastées (menthe vers bleu plus profond). Un dégradé qui change de famille (menthe vers ivoire) ou reste trop proche en valeur (ciel vers pervenche) se lit moins bien.

## Typographie

- Limiter le site à deux polices locales : une police d’interface pour les textes, la navigation, les liens secondaires et les libellés ; une police d’affichage plus singulière pour les titres et les chiffres clés. Les actions principales utilisent soit la police d’interface en capitales fortes et espacées, soit la police d’affichage pour un ton plus littéraire, selon la direction validée. Ne pas dépendre d’un service de polices externe.
- Déclarer les polices avec `@font-face` (`font-display: swap`, plage de graisses pour les polices variables) et livrer le fichier de licence OFL à côté des fichiers de police.
- Centraliser les familles dans des variables (`--font-ui`, `--font-display`). Ne jamais appliquer la police d’affichage aux textes courants, aux liens de navigation ni aux petits libellés.
- Adapter les graisses à chaque police : une serif d’affichage se tient souvent autour de `600` à `640` là où une sans d’interface utilise `680` à `720`. Laisser `font-optical-sizing: auto` actif pour les polices variables à axe optique.
- Porter la hiérarchie par le titre et un signe d’accent unique et discret, par exemple un point final coloré ; garder `text-wrap: balance` sur les titres.
- Vérifier les caractères accentués et les mots longs français dans la police d’affichage, sur bureau et sur écran étroit.
- Ne pas appliquer d’interlettrage négatif aux titres par principe : le réserver à un effet réellement utile. Si le resserrement n’apporte rien à la lisibilité ou à la composition, laisser `letter-spacing` à `normal`.
- Ne pas resserrer systématiquement l’interligne des titres : choisir une valeur lisible pour la police d’affichage (par exemple `1.15` à `1.2`) et ne descendre plus bas que si la composition le justifie.
- Pour un titre sur deux lignes à hiérarchie inversée, mettre la ligne d’introduction plus petite (par exemple 2 rem maximum) et la ligne principale plus grande (par exemple 2,85 rem maximum), avec un saut de ligne explicite. Mesurer la largeur réelle des deux lignes avec la police chargée pour qu’elles tiennent dans la colonne à toutes les largeurs, et réduire les tailles sous les petits écrans.
- Ne pas employer de tirets cadratins ni demi-cadratins (U+2014, U+2013) dans les textes, la documentation, les commentaires ou les messages de commit. Utiliser deux-points, virgule, point-virgule, parenthèses ou deux phrases.

## CSS maintenable

- Centraliser toutes les couleurs, espacements, rayons et dimensions structurantes dans des variables.
- Réutiliser des classes de mutualisation quand une règle représente un vrai motif partagé. Éviter les duplications sans créer une couche d’utilitaires illisible.
- Réduire les sélecteurs et déclarations répétés au minimum compatible avec une lecture directe du CSS.
- Préférer des propriétés explicites et des classes sémantiques aux styles inline.

## Composants et contrôles

### Contrôles à cadre carré

- Appliquer ce langage aux contrôles repliables (`details`/`summary`) et aux contrôles compacts de type formulaire : fond transparent, bordure pleine carrée de la couleur du texte (`currentColor`), rayon nul, texte de la couleur d’accent pour l’action principale. Le survol fait évoluer la couleur du texte, pas le fond.
- Garder la même épaisseur de bordure relative, par exemple `0.125em`, pour tous les contrôles de ce type.
- Réinitialiser le rayon à `0` dans l’état `:focus-visible` de ces contrôles pour que l’anneau de focus suive leur forme carrée.

### Interrupteur d’onglets segmenté

- Pour un choix binaire (Inscription et Connexion), utiliser un seul cadre carré avec un fond encre et un filet vertical entre les deux parts. Éviter les cadres imbriqués ou les doubles bordures.
- Le segment actif est rempli avec la couleur d’accent et utilise un texte en couleur encre, si le contraste est suffisant ; le segment inactif reste transparent avec le texte secondaire. Le survol fait évoluer le texte, le segment actif peut s’éclaircir.
- Prévoir le motif ARIA complet des onglets : `role="tablist"`, `role="tab"`, `aria-selected`, `aria-controls`, `tabindex` mobile, panneaux `role="tabpanel"`, et navigation clavier avec flèches gauche et droite, Début et Fin.
- Pour un champ de formulaire, prévoir une bordure visible, un rayon nul, un fond encre et une taille de texte d’au moins 0,95 rem ; donner aux messages d’erreur une couleur d’alerte lisible sur la carte.

### Boutons-liens éditoriaux

- Sur une vitrine éditoriale, une action principale peut quitter le cadre plein pour un cadre carré fin, sans fond, dont le contour et le texte partagent le même dégradé : capitales de la police d’interface, graisse forte (environ 800), interlettrage large (environ `0.14em`), rayon nul, suivies d’une flèche chevron. Une variante étoilée `*` en police d’affichage, sur fond sombre ou sans fond, reste valable pour un ton plus littéraire.
- Peindre le contour et le texte avec le même dégradé : `border-image` pour le contour fin, et `background-image` avec `background-clip: text` et couleur transparente pour le texte. Rendre le dégradé un peu plus marqué qu’un simple passage menthe vers bleu ciel pâle en poussant la dernière butée vers un bleu plus profond, sans perdre le contraste du texte sur le fond nuit.
- Flèche : la dessiner en masque SVG monochrome (ou masque CSS) rempli par le même dégradé, pour qu’elle suive la couleur du texte et du contour. Régler l’épaisseur du trait sur la graisse du texte, mesurée au rendu (par exemple `stroke-width` 3,4 dans un viewBox de 20 pour une hauteur de `0.8em`), et centrer la flèche sur la hauteur des capitales plutôt que sur la ligne de base.
- Symboles de tête : un carré, un losange, un point, un tiret ou un petit nœud de constellation peuvent remplacer l’étoile ; choisir au rendu avec le lien secondaire `+` à côté. Sur une surface sombre, éviter le point rond coloré en tête, qui fait lire le bouton comme une ligne de texte : préférer un carré, un losange ou des capitales.
- Forme : dans un langage carré, garder le rayon nul et éviter les rayons intermédiaires (environ `0.55em`) qui affaiblissent le contrôle. Si une forme arrondie est utile pour varier, aller jusqu’à la pilule complète plutôt qu’à un semi-arrondi.
- Sans fond ni cadre, un texte seul tient mieux avec un signe de tête net (tiret, carré, losange) et des capitales ou une graisse marquée qu’avec un simple texte coloré.
- Distinguer l’action secondaire par un signe `+` dans une autre couleur d’accent, dans la police d’interface et à une taille légèrement inférieure, éventuellement agrandi (environ `1.25em`) : le couple cadre dégradé avec flèche / `+` rend les deux niveaux lisibles.
- Au survol et au focus, remplir tout le bouton avec le dégradé (`background-clip: border-box`) et passer le texte et la flèche en couleur encre ; faire glisser la flèche de quelques dixièmes d’em vers la droite (environ `0.25em`). Le mouvement reste soumis à `prefers-reduced-motion`.
- Ne pas ajouter de soulignement sous l’action principale : à côté d’un lien secondaire qui possède déjà le sien, les deux traits se confondent. Préférer le remplissage au survol et le glissement de la flèche.
- Garantir une cible tactile suffisante (padding vertical ou `min-height` en `em`) même sans fond ni bordure, et un anneau de focus carré visible.
- Ne pas mélanger les deux langages sur des actions de même niveau : un bouton d’action principal ne garde pas un langage différent si ses voisins utilisent le cadre dégradé.
- Ne pas cumuler deux bordures de séparation sur une même frontière entre blocs adjacents (en-tête, haut de section, bas du bloc précédent) : une seule séparation, portée par un seul côté. Supprimer aussi les bordures décoratives qui ne séparent rien.

## Hiérarchie et rédaction d’interface

- Ne pas ajouter de surtitre, eyebrow, kicker, badge ou sous-titre décoratif avant un titre. Un libellé séparé n’existe que s’il apporte une information réelle absente du titre.
- Faire porter la hiérarchie par le titre, sa taille, son poids, son espace et la composition.
- Quand une marque possède un symbole autonome validé, préférer ce symbole au logo complet dans une navigation compacte.
- Éviter les formulations décoratives, les promesses invérifiables et les composants ajoutés uniquement pour remplir l’espace.

## Décor et mouvement

- Dériver les motifs du kit graphique, du logo ou de références validées. Ne pas remplacer une identité précise par un cliché visuel de catégorie.
- Limiter les décors aux marges latérales ou à un léger débordement derrière le contenu. Ils restent sous le contenu, ignorent les événements pointeur et ne réduisent jamais la lisibilité.
- Garder les décors hors de la navigation : ne pas les laisser déborder sur l’en-tête ou le menu ni primer sur lui. Les placer dans le conteneur ou dans les marges.
- Préférer quelques éléments assez grands et intentionnels à un motif répété partout dans la page.
- Respecter la géométrie de la marque : une identité faite de segments droits ne reçoit pas de courbes, rosaces ou ornements arrondis inventés.
- Utiliser SVG pour les points, lignes, signes et schémas simples. Utiliser un raster seulement lorsqu’une vraie matière photographique ou picturale est nécessaire.
- Construire les fonds expressifs avec des dégradés CSS maîtrisés, linéaires ou radiaux superposés, plutôt qu’avec des taches floues difficiles à raffiner. Vérifier le contraste réel du texte sur chaque zone.
- Les animations restent lentes, rares et secondaires : légère translation au scroll, faible oscillation de rotation ou scintillement discret. Ne jamais rendre le mouvement nécessaire à la compréhension.
- Piloter les décors animés ou en parallaxe par des variables CSS pour pouvoir les neutraliser complètement avec `prefers-reduced-motion` (translation, rotation, `will-change`) et garantir un état statique propre.
- Pour une illustration composée de calques superposés (par exemple un personnage, un meuble et un paysage détourés séparément), donner au cadre un ratio fixe (`aspect-ratio`) et positionner chaque calque en absolu avec `top` et `left` en pourcentage du cadre. Le pourcentage garde le même ratio sur tous les écrans ; une valeur en `rem` ou en pixels casse la composition dès que la largeur change.
- Pour la parallaxe de ces calques, modifier directement `top` et `left` en pourcentage avec un décalage (`calc(base% + var(--decor-shift))`) plutôt qu'un `transform: translate3d` en pixels. Le décalage au scroll est calculé en pixels puis converti en pourcentage de la largeur et de la hauteur du cadre : le rendu est le même, et le mouvement reste proportionnel à toutes les largeurs. Réserver `transform` aux décors qui tournent ou se déplacent en bloc (constellation, ciel).
- Prévoir un réglage fin par calque : chaque calque garde sa propre valeur de base en pourcentage, pour pouvoir déplacer un seul élément de la scène sans toucher aux autres.
- Sur écran étroit, neutraliser la parallaxe des calques en remettant les variables de décalage à `0%` avec `!important` (les styles en ligne posés par le script passent après les règles de la feuille de style) et remettre le calque de référence à `top: 0; left: 0`.
- Un décor fixe en bas à droite, placé derrière le contenu et masqué sous un seuil mobile, ne doit pas créer de scroll : utiliser `position: fixed` et un débordement autorisé sur le bord, plutôt qu’un positionnement absolu qui allonge le document.
- Sur une page autonome, un décor de constellation dans la marge droite peut se superposer légèrement derrière une carte opaque : garder le décor sous le contenu et vérifier qu’il ne gêne pas la lecture.

## Planches de comparaison

- Pour comparer des variantes de boutons ou de composants, monter une planche autonome sur le fond réel du site, avec les tokens et les polices du projet, non liée au menu et en `noindex`.
- Garder le même libellé dans une planche, ranger les propositions par familles numérotées et n’afficher que le composant, sans nom ni description sous chaque proposition.
- Poser chaque proposition avec l’élément validé qui l’accompagne sur le site (par exemple le lien secondaire `+`), pour juger le couple et les alignements réels.
- Ne pas retoucher une planche déjà livrée : ouvrir une nouvelle série à partir des retours. Vérifier chaque série par captures sur bureau, tablette et mobile, avec un survol simulé en CSS.
- N’intégrer au site que la piste retenue, puis consigner la décision dans la charte du projet et les règles réutilisables dans ce skill.

## Vérification

- Inspecter le rendu réel sur bureau, tablette et mobile. Pour un site statique, ouvrir directement le fichier HTML sans lancer de serveur.
- Vérifier que les actions (cadre dégradé, bouton-lien ou contrôle carré) gardent une cible tactile, un focus visible carré et un contraste suffisant, et contrôler leur rendu au survol et au focus. Sur un agrandissement 2x, vérifier que le trait de la flèche a la même épaisseur que les fûts du texte et que les symboles sont centrés sur la hauteur optique.
- Vérifier le rendu sans JavaScript, les ancres, les assets, la navigation clavier, le focus visible et les contrastes.
- Rechercher avant livraison toute utilisation de Grid, Flexbox, couleurs CSS non centralisées, pixels hors des exceptions autorisées, `border-radius` non nul sur un contrôle carré prévu sans rayon et padding extérieur sur une liste, une grille ou un tableau.
- Contrôler spécialement les parents `font-size: 0`, les totaux de largeurs inline, les débordements horizontaux et les espacements entre titres, textes et médias.
- Vérifier qu’aucune frontière entre deux blocs adjacents ne porte deux bordures de séparation et que le texte secondaire reste lisible sur chaque fond.
- Si un décor gêne la lecture, réduire d’abord sa quantité ou le repousser dans les marges avant de diminuer simplement son opacité.
- Après un changement de direction visuelle, refaire une passe sur les coins, bordures, alignements et contrastes avant de livrer.
- Pour une page de connexion ou une page autonome, mesurer dans le navigateur : nombre de lignes du titre (hauteur du bloc divisée par `line-height`), largeur de chaque ligne par rapport à la largeur utile de la colonne, écart de centrage vertical entre les deux colonnes (bords haut et bas), marges haut et bas du contenu (doivent être égales), `scrollHeight` égal à la hauteur de la fenêtre et absence de débordement horizontal.
- Contrôler les valeurs calculées (`border-radius`, `letter-spacing`, couleurs de fond et de bordure, tailles de police) et pas seulement les valeurs écrites dans le CSS.
- Tester au minimum un grand écran de bureau, un portable court (par exemple 1280×720), une largeur intermédiaire et un mobile étroit ; vérifier aussi le passage au clavier des onglets.
