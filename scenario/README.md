# Scénario

## Parcours de l’interacteur

Dans cette installation, l'intéracteur sera un joueur. Il arrive devant son poste, découvre son rôle, explore la forêt et participe à la partie.

**Les quatre joueurs vivent ces étapes en parallèle sur leur propre écran**

---

## Scène 1 : Arrivée et préparation

### Ce que l’interacteur voit

- Le menu du jeu dans une ambiance sombre inspirée d’une image VHS.
- Le titre _L’Imitateur_ et les boutons disponibles.
- Après avoir choisi de jouer, l’écran de préparation avec les quatre postes de joueurs.
- Son état « Prêt » et le compte à rebours lorsque la partie se prépare.

### Ce que l’interacteur entend

- La musique du menu.
- Un son lorsqu’il sélectionne un bouton.
- Le signal sonore du compte à rebours.

### Tableau des automatisations

| Déclenchement                    | Effet visuel                            | Effet sonore                           | Effet interactif                          |
| -------------------------------- | --------------------------------------- | -------------------------------------- | ----------------------------------------- |
| L’interacteur arrive au menu     | Le menu apparaît avec son style VHS     | La musique du menu commence            | Les boutons deviennent disponibles        |
| Un joueur indique qu’il est prêt | Son poste montre qu’il est prêt         | Un son confirme l’action               | Le compte à rebours de lancement commence |
| Le compte à rebours atteint zéro | L’écran passe à la révélation des rôles | Un dernier signal annonce le lancement | La partie commence                        |

### Tableau des actions

| Verbe d’action         | Condition / contexte                                | Effet visuel                                  | Effet sonore                  | Effet interactif                               |
| ---------------------- | --------------------------------------------------- | --------------------------------------------- | ----------------------------- | ---------------------------------------------- |
| Sélectionner « Jouer » | L’interacteur se trouve au menu                     | Le menu laisse place à l’écran de préparation | Un son de sélection est joué  | L’interacteur rejoint la préparation de partie |
| Appuyer sur « Prêt »   | L’interacteur est dans la préparation               | Son état passe à « Prêt »                     | Un son confirme l’action      | Il participe au compte à rebours               |
| Annuler « Prêt »       | Le compte à rebours n’est pas terminé               | Son état redevient inactif                    | Un son confirme le changement | Il n’est plus indiqué comme prêt               |
| Quitter                | L’interacteur se trouve au menu ou à la préparation | L’écran revient au menu ou quitte le jeu      | Un son de sélection est joué  | La partie n’est pas lancée pour ce poste       |

### Transition vers la scène suivante

La scène se termine lorsque le compte à rebours atteint zéro. L’écran passe alors à la révélation du rôle.

---

## Scène 2 : Exploration de la forêt

### Ce que l’interacteur voit

- Une animation de défilement des rôles, puis son rôle final.
- Une forêt sombre dont certains passages et points d’intérêt changent d’une partie à l’autre.
- Un compte à rebours de partie et les éléments d’interface associés à son rôle.
- Des caches pouvant contenir des objets utiles, ainsi que la zone d’extraction lorsqu’elle est découverte.
- Si son personnage est éliminé ou que sa partie est terminée, la perspective d’un autre soldat encore en jeu.

### Ce que l’interacteur entend

- Le même son de révélation pour tous les rôles.
- Les sons de déplacement et les signaux importants de la partie.
- Les sons associés à l’utilisation d’objets et aux actions de rôle.
- Les signaux de la radio lorsque celle-ci est utilisée.

### Tableau des automatisations

| Déclenchement                                 | Effet visuel                                                 | Effet sonore                                 | Effet interactif                                           |
| --------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------- | ---------------------------------------------------------- |
| Le compte à rebours de lancement atteint zéro | Le rôle défile, puis le rôle attribué apparaît à l’écran     | Le même son de révélation est joué pour tous | Chaque joueur découvre son rôle sur son propre poste       |
| La partie commence                            | La forêt apparaît et le compte à rebours de partie s’affiche | L’ambiance sonore de la forêt commence       | L’interacteur peut explorer                                |
| Une nouvelle partie est lancée                | La position de l’extraction et certains passages changent    | Les sons de la partie recommencent           | Les joueurs doivent s’adapter à une nouvelle configuration |
| Un joueur est éliminé                         | Son écran passe à la perspective d’un soldat encore en jeu   | L’ambiance de la partie continue             | Il observe la partie sans contrôler son personnage         |
| La condition de fin est atteinte              | La partie bascule vers l’écran de fin                        | Le son de fin commence                       | Les interactions de la partie cessent                      |

### Tableau des actions

| Verbe d’action                | Condition / contexte                                                        | Effet visuel                                             | Effet sonore                                     | Effet interactif                                                        |
| ----------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------- |
| Se déplacer                   | L’interacteur est vivant et la partie est en cours                          | La vue progresse dans la forêt                           | Des sons de déplacement peuvent être entendus    | Il explore les sentiers et les passages accessibles                     |
| Courir                        | L’interacteur maintient la commande de course                               | Le déplacement devient plus rapide et la stamina diminue | Le son de déplacement s’intensifie               | Il se déplace plus vite, avec une endurance limitée                     |
| Chercher                      | L’interacteur se trouve près d’une cache                                    | La cache ou l’objet devient visible                      | Un son indique la découverte                     | Il peut tenter de récupérer l’objet                                     |
| Ramasser                      | L’interacteur est près d’un objet qu’il peut prendre                        | L’objet disparaît de la cache et rejoint son inventaire  | Un son confirme la prise                         | L’objet devient utilisable                                              |
| Utiliser la radio             | L’interacteur possède la radio et peut l’utiliser                           | L’interface de radio réagit                              | Un signal radio est joué                         | Il tente de contacter l’hélicoptère selon les règles de la partie       |
| Utiliser le radar             | L’interacteur possède le radar                                              | Des indications de proximité apparaissent                | Un signal peut indiquer une détection            | Il peut chercher des objets dans la forêt                               |
| Utiliser une capacité de rôle | La capacité est disponible                                                  | Une animation ou une indication apparaît                 | Le son associé à la capacité est joué            | L’effet correspondant au rôle se produit                                |
| Reprendre la radio            | Le radio-opérateur est éliminé et un soldat atteint la radio                | La radio devient disponible pour ce soldat               | Un son confirme la récupération                  | Le soldat peut reprendre l’utilisation de la radio                      |
| Rejoindre l’extraction        | L’interacteur trouve la zone d’extraction                                   | La zone est visible à l’écran                            | L’ambiance continue                              | Il peut essayer d’appeler l’hélicoptère si les conditions sont remplies |
| Appeler l’hélicoptère         | L’interacteur est dans la zone d’extraction et possède une radio utilisable | L’appel ou l’arrivée de l’hélicoptère est indiqué        | Un signal radio puis un son d’arrivée sont joués | Le processus d’extraction commence                                      |
| Attaquer ou éliminer          | L’interacteur joue l’Imitateur et l’action est possible                     | Une animation d’attaque apparaît                         | Un son d’impact ou d’attaque est joué            | La cible peut être éliminée selon les règles de la partie               |

### Transition vers la scène suivante

La scène se termine lorsqu’une condition de fin est atteinte : par exemple, des joueurs s’échappent, les soldats sont éliminés ou le temps de partie est écoulé. La condition exacte dépend des règles finales du jeu.

---

## Scène 3 : Résultat de la partie

### Ce que l’interacteur voit

- Un écran de résumé indiquant s’il a survécu, s’est échappé ou a été éliminé.
- Le résultat de la partie et le rôle révélé de chaque joueur.
- Les événements principaux, comme les éliminations et les fuites.
- Les boutons « Menu » et « Rejouer ».

### Ce que l’interacteur entend

- La musique de fin de partie.
- Un son confirme la sélection d’un bouton.

### Tableau des automatisations

| Déclenchement         | Effet visuel                                     | Effet sonore               | Effet interactif                         |
| --------------------- | ------------------------------------------------ | -------------------------- | ---------------------------------------- |
| La partie prend fin   | Le résumé des joueurs et de leur état apparaît   | La musique de fin commence | L’interacteur peut consulter le résultat |
| Le résumé est affiché | Les boutons « Menu » et « Rejouer » apparaissent | L’ambiance de fin continue | L’interacteur peut choisir la suite      |

### Tableau des actions

| Verbe d’action           | Condition / contexte   | Effet visuel                                           | Effet sonore                 | Effet interactif                       |
| ------------------------ | ---------------------- | ------------------------------------------------------ | ---------------------------- | -------------------------------------- |
| Consulter le résumé      | La partie est terminée | Les états et les événements de la partie sont affichés | La musique de fin continue   | L’interacteur découvre le résultat     |
| Sélectionner « Menu »    | Le résumé est affiché  | Le menu principal apparaît                             | Un son de sélection est joué | L’interacteur revient au menu          |
| Sélectionner « Rejouer » | Le résumé est affiché  | L’écran de préparation apparaît                        | Un son de sélection est joué | Une nouvelle partie peut être préparée |

### Fin du parcours

Le parcours de l’interacteur se termine lorsqu’il revient au menu ou qu’il commence à préparer une nouvelle partie.
