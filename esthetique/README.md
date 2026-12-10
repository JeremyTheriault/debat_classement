# Esthétique
<br>

## Normes esthétiques

![Palette de couleurs](/esthetique/img/palette_de_couleur.png)
<br>
<br>
![Couleur de marque](/esthetique/img/couleur_de_marque.png)
<br>
<br>
![Couleurs sémantiques et indicateurs](/esthetique/img/semantique_indicateur.png)
<br>
<br>
![Typographie principale du jeu : Bangers](/esthetique/img/typo_jeu.png)
<br>
<br>
![Typographie du document : Inter](/esthetique/img/typo_document.png)
<br>
<br>
![Hiérarchie visuelle de l'écran de lobby](/esthetique/img/hierarchie_visuelle.png)
<br>
<br>

<br>

## Interface utilisateur

![Interface lors du classement](/esthetique/img/debat-des-classements_02.png)
<br>
![Interface titre du classement](/esthetique/img/debat-des-classements_03.png)
<br>
![Interface des joueurs prêts ou pas prêts](/esthetique/img/jouer_pret.png)

<br>

## Banque de sons

Voici tous les sons de l'expérience, regroupés par scène. Clique sur lecture pour les écouter.

### Scène 1 : Lancement

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique d'accueil | En boucle sur l'écran d'attente | [Musique d'accueil](/esthetique/audio/home_music.mp3) |
| Bruit de lancement | Quand un joueur appuie sur le bouton vert | [Bruit de lancement](/esthetique/audio/lancement.mp3) |

### Scène 2 : Gameplay

#### Choix des catégories

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique de jeu (quiz thinking) | En fond pendant tout le jeu | [Musique de jeu](/esthetique/audio/quiz.mp3) |
| Défilement | Boutons gauche et droit | [Défilement](/esthetique/audio/click.mp3) |
| Confirmation de catégorie | Bouton central | [Confirmation de catégorie](/esthetique/audio/choisir_categorie.mp3) |

#### Vote sur l'image

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Début de manche | Une nouvelle image apparaît | [Début de manche](/esthetique/audio/lancement.mp3) |
| Choix de classe | Un joueur appuie sur un bouton de classe | [Choix de classe](/esthetique/audio/click.mp3) |
| Erreur | Un joueur n'a pas voté à la fin du temps | [Erreur](/esthetique/audio/error.mp3) |
| Révélation des votes | Les notes de chaque joueur sont affichées | [Révélation des votes](/esthetique/audio/revelation.mp3) |

#### Validation du classement

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Validation | L'image est ajoutée à la tier list | [Validation](/esthetique/audio/Stone_hit6.ogg) |
| Échec | L'image est supprimée et le groupe perd une vie | [Échec](/esthetique/audio/uh_0h.mp3) |
| Horloge stressante | Pendant le chronomètre de 15 secondes (égalité) | [Horloge stressante](/esthetique/audio/clock.mp3) |
| Fin de partie | Les 3 vies sont épuisées | [Fin de partie](/esthetique/audio/fin_partie.mp3) |

### Scène 3 : Final

| Son | Quand il joue | Écoute |
| -- | -- | -- |
| Musique finale | En boucle pendant l'affichage de la tier list | [Musique finale](/esthetique/audio/home_music.mp3) |
| Nouvelle partie | Le joueur principal relance une partie | [Nouvelle partie](/esthetique/audio/lancement.mp3) |

<br>

## Signifiants de l'interface utilisateur

Comme les joueurs utilisent les boutons des stèles, on a choisi des couleurs et des icônes qui leur permettent de comprendre rapidement ce qui se passe à l'écran.

### Joueurs prêts ou pas prêts

![Joueurs prêts ou pas prêts](/esthetique/img/jouer_pret.png)

Quand un joueur appuie sur le bouton pour participer, sa carte avec son avatar passe du rouge au vert et affiche « Prêt ». Si le joueur n'a pas encore appuyé, sa carte reste rouge avec la mention « Pas prêt ». Ça permet de voir facilement qui participe. Il faut au moins deux joueurs pour commencer la partie.

### Mise en évidence et navigation

![Navigation et sélection des catégories](/esthetique/img/ui_carroussel.png)

Les joueurs utilisent les boutons gauche et droit pour changer de catégorie. La carte sélectionnée est plus grande que les autres et les flèches indiquent dans quel sens on peut se déplacer. Les icônes aident à reconnaître chaque thème rapidement.

### Chronomètre et changement d'état

![Chronomètre](/esthetique/img/ui_timer.png)

Le chronomètre indique le temps qu'il reste pour voter. Il est bleu en temps normal et devient rouge pendant la phase d'égalité pour montrer aux joueurs qu'ils n'ont que 15 secondes pour se mettre d'accord.

### Indicateur de vies

![Vies restantes](/esthetique/img/ui_COEUR.png)

Les trois cœurs représentent les vies du groupe. Quand une vie est perdue, le cœur devient sombre. On peut donc voir rapidement combien de vies il reste.

### Rétroaction visuelle du classement

![Classement](/esthetique/img/ui_ranking.png)

Chaque rang a sa propre couleur. Quand le classement est confirmé, un contour blanc met en évidence la ligne où l'image va être ajoutée. Les joueurs peuvent ainsi voir le résultat de leur vote.

### Navigation et choix de fin de partie

![Rejouer ou quitter](/esthetique/img/ui_quiter_rester.png)

À la fin de la partie, les joueurs peuvent rejouer ou quitter. La flèche circulaire verte représente une nouvelle partie et la porte rouge représente la sortie. Le bouton sélectionné devient plus lumineux pour qu'on sache lequel on va confirmer.

## IU : Espacer les éléments

On a laissé de l'espace entre les éléments pour que l'écran soit plus facile à lire et que les joueurs puissent bien distinguer les différentes options.

### Écran des joueurs

![Espacement des joueurs](/esthetique/img/espacement_jouer.png)

Les cartes sont espacées de 75 px et le bandeau d'instructions est à 65 px des cartes. Chaque joueur a ainsi son propre espace.

### Choix des catégories

![Espacement des catégories](/esthetique/img/espacement_choix.png)

Il y a 27 px entre les cartes et 110 px entre la carte du milieu et le bouton Confirmer. Ça évite que les éléments soient trop collés.

### Présentation du classement

![Espacement des vies dans le menu](/esthetique/img/espacement_menu.png)

Dans le menu, les cœurs sont espacés de 35 px pour qu'on puisse les distinguer facilement.

### Indicateur de vies

![Espacement entre les cœurs](/esthetique/img/espacement_coeurs.png)

On garde un espace régulier entre les cœurs pour qu'ils soient faciles à compter. Les mesures sur cette image sont approximatives et correspondent aux pixels de l'image exportée.

### Boutons rejouer et quitter

![Espacement entre les boutons](/esthetique/img/espacement_boutons.png)

On sépare les deux boutons pour que les joueurs puissent facilement distinguer les deux choix. La mesure indiquée est approximative et correspond à l'image exportée.

### Interface de classement

![Espacement du classement](/esthetique/img/espacement_tier.png)

Les indicateurs des joueurs sont regroupés en haut de l'écran. Il y a 114 px entre le tableau et la zone des cartes à classer dans la maquette. Les lignes du classement se touchent pour former un seul tableau.
