# Esthétique
<br>

## Normes esthétiques

<img src="../esthetique/img/palette_de_couleur.png" alt="Palette de couleurs" width="600">
<br>
<img src="../esthetique/img/couleur_de_marque.png" alt="Couleur de marque" width="600">
<br>

<img src="../esthetique/img/semantique_indicateur.png" alt="Couleurs sémantiques et indicateurs" width="600">
<br>

<img src="../esthetique/img/typo_jeu.png" alt="Typographie principale du jeu : Bangers" width="600">
<br>
<img src="../esthetique/img/typo_document.png" alt="Typographie du document : Inter" width="600">
<br>
<img src="../esthetique/img/hierarchie_visuelle.png" alt="Hiérarchie visuelle de l'écran de lobby" width="600">
<br>

## Interface utilisateur
<img src="../esthetique/img/debat-des-classements_02.png" alt="Interface lors du classement" width="600">
<br>
<img src="../esthetique/img/debat-des-classements_03.png" alt="Interface titre du classement" width="600">

<br>
<img src="../esthetique/img/jouer_pret.png" alt="Interface des joueurs prêts ou pas prêts" width="600">

## Banque de sons

Voici tous les sons de l'expérience, regroupés par scène. Clique sur lecture pour les écouter.

### Scène 1 : Lancement

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique d'accueil | En boucle sur l'écran d'attente | <audio controls loop preload="none" src="../esthetique/audio/home_music.mp3"></audio> |
| Bruit de lancement | Quand un joueur appuie sur le bouton vert | <audio controls preload="none" src="../esthetique/audio/lancement.mp3"></audio> |

### Scène 2 : Gameplay

#### Choix des catégories

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique de jeu (quiz thinking) | En fond pendant tout le jeu | <audio controls loop preload="none" src="../esthetique/audio/quiz.mp3"></audio> |
| Défilement | Boutons gauche et droit | <audio controls preload="none" src="../esthetique/audio/click.mp3"></audio> |
| Confirmation de catégorie | Bouton central | <audio controls preload="none" src="../esthetique/audio/choisir_categorie.mp3"></audio> |

#### Vote sur l'image

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Début de manche | Une nouvelle image apparaît | <audio controls preload="none" src="../esthetique/audio/lancement.mp3"></audio> |
| Choix de classe | Un joueur appuie sur un bouton de classe | <audio controls preload="none" src="../esthetique/audio/click.mp3"></audio> |
| Erreur | Un joueur n'a pas voté à la fin du temps | <audio controls preload="none" src="../esthetique/audio/error.mp3"></audio> |
| Révélation des votes | Les notes de chaque joueur sont affichées | <audio controls preload="none" src="../esthetique/audio/revelation.mp3"></audio> |

#### Validation du classement

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Validation | L'image est ajoutée à la tier list | <audio controls preload="none" src="../esthetique/audio/Stone_hit6.ogg"></audio> |
| Échec | L'image est supprimée et le groupe perd une vie | <audio controls preload="none" src="../esthetique/audio/uh_0h.mp3"></audio> |
| Horloge stressante | Pendant le chronomètre de 15 secondes (égalité) | <audio controls loop preload="none" src="../esthetique/audio/clock.mp3"></audio> |
| Fin de partie | Les 3 vies sont épuisées | <audio controls preload="none" src="../esthetique/audio/fin_partie.mp3"></audio> |

### Scène 3 : Final

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique finale | En boucle pendant l'affichage de la tier list | <audio controls loop preload="none" src="../esthetique/audio/home_music.mp3"></audio> |
| Nouvelle partie | Le joueur principal relance une partie | <audio controls preload="none" src="../esthetique/audio/lancement.mp3"></audio> |

## Signifiants de l'interface utilisateur

Comme les joueurs utilisent les boutons des stèles, on a choisi des couleurs et des icônes qui leur permettent de comprendre rapidement ce qui se passe à l'écran.

### Joueurs prêts ou pas prêts

<img src="../esthetique/img/jouer_pret.png" alt="Joueurs prêts ou pas prêts" width="600">

Quand un joueur appuie sur le bouton pour participer, sa carte avec son avatar passe du rouge au vert et affiche « Prêt ». Si le joueur n'a pas encore appuyé, sa carte reste rouge avec la mention « Pas prêt ». Ça permet de voir facilement qui participe. Il faut au moins deux joueurs pour commencer la partie.

### Mise en évidence et navigation

<img src="../esthetique/img/ui_carroussel.png" alt="Navigation et sélection des catégories" width="600">

Les joueurs utilisent les boutons gauche et droit pour changer de catégorie. La carte sélectionnée est plus grande que les autres et les flèches indiquent dans quel sens on peut se déplacer. Les icônes aident à reconnaître chaque thème rapidement.

### Chronomètre et changement d'état

<img src="../esthetique/img/ui_timer.png" alt="Chronomètre" width="600">

Le chronomètre indique le temps qu'il reste pour voter. Il est bleu en temps normal et devient rouge pendant la phase d'égalité pour montrer aux joueurs qu'ils n'ont que 15 secondes pour se mettre d'accord.

### Indicateur de vies

<img src="../esthetique/img/ui_COEUR.png" alt="Vies restantes" width="600">

Les trois cœurs représentent les vies du groupe. Quand une vie est perdue, le cœur devient sombre. On peut donc voir rapidement combien de vies il reste.

### Rétroaction visuelle du classement

<img src="../esthetique/img/ui_ranking.png" alt="Classement" width="600">

Chaque rang a sa propre couleur. Quand le classement est confirmé, un contour blanc met en évidence la ligne où l'image va être ajoutée. Les joueurs peuvent ainsi voir le résultat de leur vote.

### Navigation et choix de fin de partie

<img src="../esthetique/img/ui_quiter_rester.png" alt="Rejouer ou quitter" width="600">

À la fin de la partie, les joueurs peuvent rejouer ou quitter. La flèche circulaire verte représente une nouvelle partie et la porte rouge représente la sortie. Le bouton sélectionné devient plus lumineux pour qu'on sache lequel on va confirmer.

## IU : Espacer les éléments

On a laissé de l'espace entre les éléments pour que l'écran soit plus facile à lire et que les joueurs puissent bien distinguer les différentes options.

### Écran des joueurs

<img src="../esthetique/img/espacement_jouer.png" alt="Espacement des joueurs" width="600">

Les cartes sont espacées de 75 px et le bandeau d'instructions est à 65 px des cartes. Chaque joueur a ainsi son propre espace.

### Choix des catégories

<img src="../esthetique/img/espacement_choix.png" alt="Espacement des catégories" width="600">

Il y a 27 px entre les cartes et 110 px entre la carte du milieu et le bouton Confirmer. Ça évite que les éléments soient trop collés.

### Présentation du classement

<img src="../esthetique/img/espacement_menu.png" alt="Espacement des vies dans le menu" width="600">

Dans le menu, les cœurs sont espacés de 35 px pour qu'on puisse les distinguer facilement.

### Indicateur de vies

<img src="../esthetique/img/espacement_coeurs.png" alt="Espacement entre les cœurs" width="600">

On garde un espace régulier entre les cœurs pour qu'ils soient faciles à compter. Les mesures sur cette image sont approximatives et correspondent aux pixels de l'image exportée.

### Boutons rejouer et quitter

<img src="../esthetique/img/espacement_boutons.png" alt="Espacement entre les boutons" width="600">

On sépare les deux boutons pour que les joueurs puissent facilement distinguer les deux choix. La mesure indiquée est approximative et correspond à l'image exportée.

### Interface de classement

<img src="../esthetique/img/espacement_tier.png" alt="Espacement du classement" width="600">

Les indicateurs des joueurs sont regroupés en haut de l'écran. Il y a 114 px entre le tableau et la zone des cartes à classer dans la maquette. Les lignes du classement se touchent pour former un seul tableau.
