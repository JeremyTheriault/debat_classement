# Esthétique
<br>

## Esthétique du projet et palette de couleurs
<img src="/esthetique/img/debat-des-classements_01.png" alt="Esthétique du projet" width="600">
<br>
<img src="/esthetique/img/debat-des-classements_palette.png" alt="Palette de couleurs" width="600">

## Interface utilisateur
<img src="/esthetique/img/debat-des-classements_02.png" alt="Interface lors du classement" width="600">
<br>
<img src="/esthetique/img/debat-des-classements_03.png" alt="Interface titre du classement" width="600">

## Banque de sons

Voici tous les sons de l'expérience, regroupés par scène. Clique sur lecture pour les écouter.

### Scène 1 : Lancement

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique d'accueil | En boucle sur l'écran d'attente | <audio controls loop preload="none" src="esthetique/audio/home_music.mp3"></audio> |
| Bruit de lancement | Quand un joueur appuie sur le bouton vert | <audio controls preload="none" src="esthetique/audio/lancement.mp3"></audio> |

### Scène 2 : Gameplay

#### Choix des catégories

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique de jeu (quiz thinking) | En fond pendant tout le jeu | <audio controls loop preload="none" src="esthetique/audio/quiz.mp3"></audio> |
| Défilement | Boutons gauche et droit | <audio controls preload="none" src="esthetique/audio/click.mp3"></audio> |
| Confirmation de catégorie | Bouton central | <audio controls preload="none" src="esthetique/audio/choisir_categorie.mp3"></audio> |

#### Vote sur l'image

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Début de manche | Une nouvelle image apparaît | <audio controls preload="none" src="esthetique/audio/lancement.mp3"></audio> |
| Choix de classe | Un joueur appuie sur un bouton de classe | <audio controls preload="none" src="esthetique/audio/click.mp3"></audio> |
| Erreur | Un joueur n'a pas voté à la fin du temps | <audio controls preload="none" src="esthetique/audio/error.mp3"></audio> |
| Révélation des votes | Les notes de chaque joueur sont affichées | <audio controls preload="none" src="esthetique/audio/revelation.mp3"></audio> |

#### Validation du classement

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Validation | L'image est ajoutée à la tier list | <audio controls preload="none" src="esthetique/audio/Stone_hit6.ogg"></audio> |
| Échec | L'image est supprimée et le groupe perd une vie | <audio controls preload="none" src="esthetique/audio/uh_0h.mp3"></audio> |
| Horloge stressante | Pendant le chronomètre de 15 secondes (égalité) | <audio controls loop preload="none" src="esthetique/audio/clock.mp3"></audio> |
| Fin de partie | Les 3 vies sont épuisées | <audio controls preload="none" src="esthetique/audio/fin_partie.mp3"></audio> |

### Scène 3 : Final

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique finale | En boucle pendant l'affichage de la tier list | <audio controls loop preload="none" src="esthetique/audio/home_music.mp3"></audio> |
| Nouvelle partie | Le joueur principal relance une partie | <audio controls preload="none" src="esthetique/audio/lancement.mp3"></audio> |

## Signifiants de l'interface utilisateur

Puisque les joueurs interagissent avec l'expérience à l'aide de boutons physiques situés sur les stèles, l'interface projetée utilise différents signifiants visuels pour les guider. Les changements de couleur, les contours lumineux et les icônes permettent de communiquer les différentes actions et les états du jeu.

### Mise en évidence et navigation

<img src="/esthetique/img/ui_carroussel.png" alt="Navigation et sélection des catégories" width="600">

Lors du choix de la catégorie, les joueurs naviguent entre les différentes options à l'aide des boutons physiques gauche et droit. La catégorie sélectionnée se distingue par un contour lumineux plus prononcé et une taille légèrement supérieure à celle des autres catégories.

Les flèches situées aux extrémités du carrousel indiquent les directions de navigation possibles. Les icônes permettent de reconnaître rapidement les catégories sans avoir à lire leur nom.

### Chronomètre et changement d'état

<img src="/esthetique/img/ui_timer.png" alt="État normal et état d'urgence du chronomètre" width="600">

Le chronomètre permet aux joueurs de connaître le temps restant pour effectuer leur vote. Dans son état normal, il présente un contour lumineux bleu clair accompagné d'une icône de chronomètre et d'un affichage numérique.

Lors de la phase d'égalité, le chronomètre devient rouge et des traits lumineux apparaissent autour de celui-ci. Ce changement visuel permet de signaler l'urgence et d'attirer l'attention des joueurs sur les 15 secondes dont ils disposent pour trouver un accord.

### Indicateur de vies

<img src="/esthetique/img/ui_COEUR.png" alt="Représentation des vies restantes" width="600">

Les trois vies du groupe sont représentées par des icônes de cœur. Les vies restantes sont illustrées par des cœurs rouges et lumineux.

Lorsqu'une vie est perdue, le cœur correspondant devient sombre et perd sa luminosité. La forme du cœur reste visible afin que les joueurs puissent distinguer les vies restantes des vies perdues et connaître rapidement leur progression dans la partie.

### Rétroaction visuelle du classement

<img src="/esthetique/img/ui_ranking.png" alt="Mise en évidence de la classe validée" width="600">

Chaque classe de la tier list possède une couleur distinctive correspondant à la palette de couleurs du projet et aux boutons physiques utilisés pour voter.

Lorsqu'un classement est validé, la ligne correspondant à la classe retenue est mise en évidence par un contour blanc lumineux. L'image est ensuite ajoutée à cette ligne.

Cette rétroaction visuelle permet aux joueurs de comprendre que leur vote a été pris en compte et de repérer immédiatement la position attribuée à l'image dans le classement.

### Navigation et choix de fin de partie

<img src="/esthetique/img/ui_quiter_rester.png" alt="Sélection entre rejouer et quitter" width="600">

À la fin de la partie, deux options sont proposées : rejouer ou quitter l'expérience.

L'option permettant de rejouer est représentée par une flèche circulaire accompagnée d'un contour vert, tandis que l'option permettant de quitter est représentée par une icône de porte de sortie accompagnée d'un contour rouge.

Lors de la navigation entre les deux options, celle qui est actuellement sélectionnée présente un contour plus épais et une luminosité supérieure. L'autre option reste visible, mais son intensité lumineuse est réduite.

Cette mise en évidence permet au joueur de reconnaître l'option sélectionnée avant de confirmer son choix à l'aide du bouton physique.