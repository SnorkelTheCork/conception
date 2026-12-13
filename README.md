# L’Imitateur

Ce site présente la faisabilité d’un *concept d’expérience multimédia* proposé dans le cours *582-501 MO, Conception d’une expérience multimédia* au collège Montmorency, enseigné par Thomas O. Fredericks.

## Équipe

- Nour (programmation)
- Rada (technique)
- Iryna (esthétique)
- Bradley (programmation)

## Résumé du projet

Un jeu d’arcade multijoueur dans lequel quatre soldats doivent s’échapper d’une forêt labyrinthique en communiquant par radio. Parmi eux se cache un imposteur qui cherche à les éliminer et à saboter leur extraction.

## Le parcours de l’interacteur

Lorsque les joueurs arrivent devant l’installation, ils découvrent quatre écrans disposés de manière à ce que chacun voie uniquement son propre écran. Chaque joueur est invité à se placer devant un poste et à prendre une manette.

Depuis le menu du jeu, les joueurs appuient sur un bouton de leur manette pour indiquer qu’ils sont prêts. Dès qu’un joueur se déclare prêt, un compte à rebours commence. Cela permet de lancer une partie sans attendre que les quatre postes soient occupés.

Une fois la partie lancée, une animation révèle le rôle attribué aléatoirement à chaque joueur. Tous les rôles possèdent une interface similaire, avec quelques différences.

- **Imitateur**

  Les commandes apparaissent dans le coin droit de l’écran. Un bouton permet de courir, un autre d’attaquer et un troisième de s’approcher discrètement d’un joueur pendant une durée limitée. La main de son personnage est tachée.

- **Cartographe**

  Les commandes apparaissent dans le coin droit de l’écran. Un bouton permet de courir, un autre d’afficher la carte en plein écran pendant une durée limitée et un troisième de tracer un chemin temporaire, visible pendant cinq secondes. Cette dernière capacité peut être utilisée deux fois. Lorsqu’il affiche la carte, une animation montre son personnage en train de l’ouvrir.

- **Radio-opérateur**

  Les commandes apparaissent dans le coin droit de l’écran. Un bouton permet de courir, un autre d’appeler l’hélicoptère pour obtenir ses coordonnées, avec une limite de deux utilisations, et un troisième d’activer une écholocalisation pendant cinq secondes pour repérer la position relative des personnages. Le personnage tient une vieille radio militaire dont l’interface affiche une batterie faible, les signaux d’écholocalisation et, temporairement, les coordonnées de l’hélicoptère.

- **Porteur de charge**

  Les commandes apparaissent dans le coin droit de l’écran. Un bouton permet de courir, un autre de lancer une grenade et un troisième de poser une mine. Un indicateur affiche la quantité disponible pour chaque objet, soit une grenade et une mine. Le personnage tient une grenade. Lorsqu’il déclenche une action avec son équipement, une animation accompagne le geste et un réticule de visée apparaît.

Tous les joueurs disposent d’une barre d’endurance située en bas, au centre de l’écran. Elle indique combien de temps ils peuvent encore courir. Un compte à rebours apparaît également en haut, au centre de l’écran.

Pendant la partie, les personnages sont séparés dans un environnement virtuel sombre. À la fin de la manche, les joueurs voient un résumé présentant le classement, les scores, les survivants et les gagnants.

Deux boutons sont alors disponibles dans l’interface, **Menu** et **Rejouer**.

## Comment le projet s’adapte-t-il à un ou plusieurs interacteurs ?

L’installation peut accueillir de un à quatre joueurs humains. Les rôles inoccupés peuvent être pris en charge par des personnages contrôlés par le jeu. L’expérience conserve ainsi son fonctionnement collectif, même lorsqu’une seule personne joue.

## Pourquoi ce projet est-il original ?

L’originalité du projet repose notamment sur son esthétique et sur la combinaison de la coopération et de la méfiance. Inspiré des jeux de poursuite, il encourage les joueurs à communiquer et à s’entraider pour s’échapper. Les capacités propres à chaque rôle enrichissent les échanges et renforcent l’importance de la communication.

L’Imitateur poursuit un objectif individuel. Pour gagner, il doit éliminer les autres tout en communiquant avec eux pour gagner leur confiance. Les joueurs doivent donc coopérer tout en doutant des intentions de leurs partenaires.
