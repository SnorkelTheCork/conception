# Scénario

Le parcours de l’interacteur comporte trois grandes étapes. Les sous-scènes identifient les changements de vue ou de possibilités d’action, depuis l’arrivée devant l’installation jusqu’au bilan de la manche.

## Scène 1 (L’arrivée des joueurs)

### Sous-scène 1.1 (Découvrir l’installation)

**Ce que l’interacteur voit**

- La personne découvre quatre postes et choisit un écran libre. Elle prend une manette et met son casque.
- Son écran présente le titre _L’Imitateur_, des images de forêt et les boutons **Jouer**, **Options** et **Quitter**.

**Ce que l’interacteur entend**

- La musique du menu dans son casque et les sons de sélection des boutons.

#### Tableau des automatisations

| Déclenchement                    | Effet visuel                              | Effet sonore                | Effet interactif                                    |
| -------------------------------- | ----------------------------------------- | --------------------------- | --------------------------------------------------- |
| La personne reste devant le menu | Les images de forêt se succèdent en fondu | La musique du menu continue | Elle peut prendre le temps de découvrir l’interface |

#### Tableau des actions

| Verbe d’action         | Condition / contexte          | Effet visuel                  | Effet sonore             | Effet interactif                               |
| ---------------------- | ----------------------------- | ----------------------------- | ------------------------ | ---------------------------------------------- |
| Sélectionner **Jouer** | La personne veut participer   | Le lobby remplace le menu     | Son d’appui              | Elle peut se déclarer prête. **Passage à 1.2** |
| Régler le volume       | La personne ouvre **Options** | Le réglage de volume apparaît | Le volume entendu change | Elle adapte le niveau sonore de l’expérience   |

### Sous-scène 1.2 (Se préparer)

![Lobby du prototype avec le bouton Prêt](./images/01-lobby.png)

**Ce que l’interacteur voit**

- Les postes A à D, les places absentes grisées, le décompte et le bouton **Prêt**.

**Ce que l’interacteur entend**

- La musique du menu et les confirmations de ses actions.

#### Tableau des automatisations

| Déclenchement            | Effet visuel           | Effet sonore                                      | Effet interactif                               |
| ------------------------ | ---------------------- | ------------------------------------------------- | ---------------------------------------------- |
| Le décompte est en cours | Les secondes diminuent | Un bip accompagne chaque seconde                  | La personne sait que la partie va commencer    |
| Le décompte atteint zéro | Le lobby s’efface      | Bip de départ et baisse progressive de la musique | La personne quitte le lobby. **Passage à 1.3** |

#### Tableau des actions

| Verbe d’action           | Condition / contexte                            | Effet visuel                                                    | Effet sonore | Effet interactif                                             |
| ------------------------ | ----------------------------------------------- | --------------------------------------------------------------- | ------------ | ------------------------------------------------------------ |
| Appuyer sur **Prêt**     | La personne est prête à jouer                   | Le bouton devient vert et le décompte de trois secondes démarre | Son d’appui  | Le départ est lancé dès qu’un joueur est prêt                |
| Annuler sa préparation   | Elle appuie de nouveau avant la fin du décompte | Le bouton reprend son apparence initiale                        | Son d’appui  | Le départ est annulé dans le prototype à un seul poste actif |
| Sélectionner **Quitter** | Elle souhaite revenir à l’accueil               | Le menu principal réapparaît                                    | Son d’appui  | **Retour à 1.1**                                             |

### Sous-scène 1.3 (Découvrir son rôle)

**Ce que l’interacteur voit**

- Les noms des rôles défilent au centre de son écran. Le mouvement ralentit et la mention « Vous êtes » apparaît.
- Son rôle se révèle en rouge avec un rebond, puis rétrécit en remontant.

**Ce que l’interacteur entend**

- Les bips du défilement, une courte pause et le son de révélation. Ce son et la durée de l’animation sont communs aux quatre rôles.

#### Tableau des automatisations

| Déclenchement                              | Effet visuel                             | Effet sonore           | Effet interactif                                                   |
| ------------------------------------------ | ---------------------------------------- | ---------------------- | ------------------------------------------------------------------ |
| Le défilement atteint sa dernière position | Le rôle attribué apparaît après la pause | Son de révélation      | La personne découvre son identité et la garde pour elle            |
| La révélation se termine                   | La forêt remplace l’écran de tirage      | Le son du tirage cesse | La personne prend le contrôle de son personnage. **Passage à 2.1** |

#### Tableau des actions

| Verbe d’action     | Condition / contexte  | Effet visuel                   | Effet sonore              | Effet interactif                                              |
| ------------------ | --------------------- | ------------------------------ | ------------------------- | ------------------------------------------------------------- |
| Observer son écran | Pendant la révélation | La personne lit le nom du rôle | Elle entend le son commun | Elle découvre les possibilités de son rôle avant de commencer |

## Scène 2 (La partie dans la forêt)

### Sous-scène 2.1 (Explorer, communiquer et agir)

![Vue du Radio-opérateur dans la forêt](./images/03-exploration.png)

**Ce que l’interacteur voit**

- La personne se retrouve à un point de départ dans une forêt sombre. Elle voit son rôle, ses commandes, son inventaire, sa barre d’endurance et le temps restant.
- Les personnages rencontrés ont la même apparence. Les signaux des autres postes lui donnent des indications, mais elle doit décider à qui faire confiance.

**Ce que l’interacteur entend**

- Les sons de course, les bips des signaux et les retours sonores des actions.
- Les échanges passent par les signaux du jeu. Les personnes gardent le silence dans la salle.

#### Tableau des automatisations

| Déclenchement                                                                  | Effet visuel                                                              | Effet sonore                                | Effet interactif                                                                                           |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Un autre poste envoie un signal                                                | Le message, le poste émetteur et une direction approximative apparaissent | Bip radio                                   | La personne choisit de suivre le repère, de répondre ou de s’éloigner. L’Imitateur reçoit aussi le message |
| Le porteur de la radio est éliminé                                             | La radio tombe au sol                                                     | Aucun son supplémentaire                    | Un autre soldat peut la récupérer                                                                          |
| Une grenade atteint la proximité de l’Imitateur                                | Un flash accompagne l’impact. Le poste touché affiche son immobilisation  | Signal d’impact                             | L’Imitateur est immobilisé pendant trois secondes                                                          |
| L’Imitateur déclenche une mine armée                                           | Un flash apparaît à l’emplacement de la mine                              | Son d’impact si la personne est à proximité | L’Imitateur est éliminé. Les soldats peuvent poursuivre leur recherche                                     |
| Le tracé, l’écho ou la discrétion arrive à sa fin                              | Le tracé, les points d’écho ou l’indication de discrétion disparaissent   | Aucun son supplémentaire                    | La personne doit adapter sa décision aux informations et capacités encore disponibles                      |
| La personne est éliminée et un soldat est encore en jeu                        | Son état s’affiche et la vue passe à celle d’un soldat                    | Aucun son supplémentaire                    | Elle devient spectatrice. **Passage à 3.1**                                                                |
| Le chrono atteint huit minutes ou tous les soldats ont quitté la partie active | Le bilan remplace la forêt                                                | Musique de fin                              | **Passage à 3.2**                                                                                          |

#### Tableau des actions

| Verbe d’action                      | Condition / contexte                                                        | Effet visuel                                                                                        | Effet sonore             | Effet interactif                                                                                                            |
| ----------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Se déplacer, courir ou sauter       | La personne cherche un chemin                                               | La caméra suit ses mouvements. L’endurance baisse pendant la course                                 | Sons de course           | Elle choisit sa route et gère son effort                                                                                    |
| S’accroupir ou se cacher            | Elle cherche à éviter une rencontre                                         | La vue s’abaisse et la végétation ou les parois limitent son champ de vision                        | Aucun son supplémentaire | Elle peut se cacher dans un buisson ou une grotte                                                                           |
| Envoyer un signal                   | Elle veut avertir ou rejoindre les autres                                   | **Danger**, **Regroupement** ou **Repère** apparaît avec son identifiant                            | Bip radio                | Tous les postes reçoivent le message, y compris l’Imitateur                                                                 |
| Ouvrir la carte                     | Elle joue le Cartographe et sa capacité est disponible                      | La carte s’ouvre                                                                                    | Son d’activation         | Elle consulte les lieux explorés. **Passage à 2.2**                                                                         |
| Tracer son chemin                   | Elle joue le Cartographe et dispose d’un usage                              | Une piste temporaire marque son parcours à partir de l’activation                                   | Son d’activation         | Elle peut suivre sa piste pendant cinq secondes. Le compteur diminue, sur deux usages                                       |
| Demander les coordonnées            | Elle possède la radio et une demande reste disponible                       | Les coordonnées s’affichent temporairement. Un repère d’extraction est diffusé sur le canal partagé | Bip radio                | Elle peut choisir une direction ou guider les autres. Le compteur diminue, sur deux demandes                                |
| Activer l’écho                      | Elle possède la radio et la capacité est disponible                         | Des points anonymes indiquent les positions relatives des joueurs détectés                          | Bip radio                | Pendant cinq secondes, elle repère des présences sans connaître leurs rôles                                                 |
| Lancer une grenade                  | Elle joue le Porteur de charge et possède encore sa grenade                 | Un geste de lancer et un réticule accompagnent le départ du projectile                              | Son de lancer            | Elle tente d’immobiliser l’Imitateur. Son unique grenade est consommée                                                      |
| Poser une mine                      | Elle joue le Porteur de charge et possède encore sa mine                    | La mine apparaît au sol                                                                             | Son d’action             | Elle choisit un endroit où piéger l’Imitateur. Son unique mine est consommée                                                |
| Activer la discrétion               | Elle joue l’Imitateur et la capacité est disponible                         | Une indication de durée apparaît sur son écran                                                      | Son d’activation         | Pendant cinq secondes, elle échappe à l’écho et peut s’approcher accroupie plus discrètement                                |
| Frapper ou lancer le couteau        | Elle possède le couteau                                                     | Animation de coup ou couteau visible en vol                                                         | Son de geste             | Elle tente d’atteindre un adversaire. Un couteau lancé doit être récupéré après sa chute et peut être ramassé par un soldat |
| Ramasser la radio ou le couteau     | Elle s’approche d’un objet accessible au sol                                | Une invite apparaît, puis l’objet rejoint l’inventaire                                              | Son de ramassage         | Elle peut utiliser l’objet récupéré. L’Imitateur peut reprendre le couteau                                                  |
| Changer d’objet ou allumer la lampe | Elle possède plusieurs objets ou une lampe                                  | L’objet sélectionné change ou le faisceau s’allume                                                  | Son d’action             | Elle adapte son équipement à la situation                                                                                   |
| Noter un soupçon                    | Elle joue un soldat et vise un autre personnage                             | Une confirmation apparaît                                                                           | Aucun son supplémentaire | Son soupçon est conservé dans le rapport de mission                                                                         |
| Appeler l’hélicoptère               | Elle joue un soldat, possède la radio et se trouve dans la clairière active | La balise devient verte et un décompte d’arrivée apparaît                                           | Signal de confirmation   | **Passage à 2.3**. L’appel reste possible après utilisation des deux demandes de coordonnées                                |

### Sous-scène 2.2 (Consulter la carte)

**Ce que l’interacteur voit**

- La personne voit les zones déjà explorées sur une grande carte, sa position et le temps de consultation restant.
- Un repère peut lui indiquer l’extraction si elle l’a découverte ou si ses coordonnées viennent d’être transmises.

**Ce que l’interacteur entend**

- Les sons du jeu et les signaux radio qui surviennent pendant sa consultation.

#### Tableau des automatisations

| Déclenchement                                                            | Effet visuel                                              | Effet sonore                         | Effet interactif                                                                                           |
| ------------------------------------------------------------------------ | --------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Les sept secondes de consultation sont écoulées                          | La carte se ferme et la vue de la forêt revient           | Aucun son supplémentaire             | La personne reprend son repérage dans la forêt. **Retour à 2.1**, ou à **2.3** si elle attend l’extraction |
| La personne est éliminée ou la manche se termine pendant la consultation | La carte est remplacée par le mode spectateur ou le bilan | Musique de fin si le bilan s’affiche | **Passage à 3.1** si un soldat reste en jeu, sinon à **3.2**                                               |

#### Tableau des actions

| Verbe d’action    | Condition / contexte                                    | Effet visuel                                     | Effet sonore               | Effet interactif                                                     |
| ----------------- | ------------------------------------------------------- | ------------------------------------------------ | -------------------------- | -------------------------------------------------------------------- |
| Scruter la carte  | La personne joue le Cartographe et la carte est ouverte | Les portions connues du labyrinthe sont visibles | Les sons du jeu continuent | Elle prépare sa prochaine direction à partir des repères disponibles |
| Envoyer un signal | Elle souhaite guider les autres pendant la consultation | Le repère envoyé peut apparaître sur la carte    | Bip radio                  | Les autres postes reçoivent son message                              |

### Sous-scène 2.3 (Attendre et rejoindre l’extraction)

**Ce que l’interacteur voit**

- La balise verte et le temps restant avant l’arrivée de l’hélicoptère lorsqu’elle se trouve dans la clairière.
- Les environs restent dangereux. Elle peut choisir de rester à couvert ou d’aider les autres à la rejoindre.

**Ce que l’interacteur entend**

- La confirmation de l’appel, les signaux radio et le son annonçant l’arrivée.

#### Tableau des automatisations

| Déclenchement                                                                  | Effet visuel                                                                 | Effet sonore             | Effet interactif                                        |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- | ------------------------ | ------------------------------------------------------- |
| Les 20 secondes d’attente sont écoulées                                        | L’invite **Embarquer** apparaît pour les soldats dans la clairière           | Signal d’arrivée         | Chaque soldat peut embarquer individuellement           |
| La personne est éliminée pendant l’attente                                     | Son état s’affiche et la vue passe à celle d’un soldat si la manche continue | Aucun son supplémentaire | **Passage à 3.1**, ou à **3.2** si la manche se termine |
| Le chrono général atteint zéro ou tous les soldats ont quitté la partie active | Le bilan remplace la forêt                                                   | Musique de fin           | **Passage à 3.2**                                       |

#### Tableau des actions

| Verbe d’action                                        | Condition / contexte                                                              | Effet visuel                               | Effet sonore                   | Effet interactif                                                                                    |
| ----------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------ | --------------------------------------------------------------------------------------------------- |
| Se mettre à couvert, se défendre ou envoyer un repère | La personne attend l’extraction                                                   | La vue et les messages suivent ses actions | Sons des actions et bips radio | Elle dispose des mêmes capacités qu’en 2.1 et décide comment se protéger ou aider les autres        |
| Quitter la clairière                                  | Elle préfère chercher un partenaire ou un abri                                    | Le décompte local disparaît de sa vue      | Sons liés à son déplacement    | Elle poursuit l’exploration en **2.1**. L’appel reste actif                                         |
| Embarquer                                             | Elle joue un soldat, l’hélicoptère est arrivé et elle se trouve dans la clairière | Son état d’évasion apparaît                | Son de confirmation            | Son temps d’évasion est enregistré. **Passage à 3.1** si des soldats jouent encore, sinon à **3.2** |

## Scène 3 (La fin de la partie)

### Sous-scène 3.1 (Observer les survivants)

**Ce que l’interacteur voit**

- La personne voit son état, « Vous êtes mort » ou « Vous vous êtes échappé », puis le point de vue d’un soldat encore en jeu.
- Le nom du poste observé apparaît. La caméra suit uniquement les soldats.

**Ce que l’interacteur entend**

- Les sons de la partie et les confirmations des changements de point de vue.

#### Tableau des automatisations

| Déclenchement                                                                  | Effet visuel                              | Effet sonore             | Effet interactif                          |
| ------------------------------------------------------------------------------ | ----------------------------------------- | ------------------------ | ----------------------------------------- |
| Le soldat observé quitte à son tour la partie active                           | La caméra suit un autre soldat disponible | Aucun son supplémentaire | La personne continue d’observer la manche |
| Tous les soldats ont quitté la partie active ou le chrono général atteint zéro | Le bilan remplace le point de vue observé | Musique de fin           | **Passage à 3.2**                         |

#### Tableau des actions

| Verbe d’action          | Condition / contexte                 | Effet visuel                                       | Effet sonore    | Effet interactif                 |
| ----------------------- | ------------------------------------ | -------------------------------------------------- | --------------- | -------------------------------- |
| Changer de point de vue | Plusieurs soldats sont encore en jeu | La caméra et l’identifiant du poste suivi changent | Son d’interface | La personne suit un autre soldat |

### Sous-scène 3.2 (Découvrir le bilan et choisir la suite)

![Bilan de la manche avec les rôles révélés](./images/06-resume.png)

**Ce que l’interacteur voit**

- Son résultat, les gagnants, les survivants et les rôles révélés.
- Pour chaque poste, le bilan indique qui s’est échappé, à quel moment et qui a éliminé qui. La personne peut relier ces événements à ce qu’elle a vécu.
- Les boutons **Menu** et **Rejouer** sont disponibles.

**Ce que l’interacteur entend**

- La musique de fin et les sons d’appui des boutons.

#### Tableau des automatisations

| Déclenchement      | Effet visuel                              | Effet sonore               | Effet interactif                                                                                                            |
| ------------------ | ----------------------------------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Le bilan s’affiche | Les résultats de la manche sont présentés | La musique de fin commence | La personne découvre l’identité de l’Imitateur. Un rapport numérique conserve les trajets, signaux et soupçons de la manche |

#### Tableau des actions

| Verbe d’action           | Condition / contexte                     | Effet visuel                              | Effet sonore                      | Effet interactif                                          |
| ------------------------ | ---------------------------------------- | ----------------------------------------- | --------------------------------- | --------------------------------------------------------- |
| Consulter les résultats  | La personne lit le bilan                 | Les événements et les rôles sont visibles | La musique de fin continue        | Elle peut comprendre ce qui s’est passé aux autres postes |
| Sélectionner **Menu**    | Elle souhaite revenir à l’accueil        | Le menu principal réapparaît              | Son d’appui, puis musique du menu | **Retour à 1.1**                                          |
| Sélectionner **Rejouer** | Elle souhaite tenter une nouvelle manche | Les noms des rôles recommencent à défiler | Son d’appui, puis bips du tirage  | Une nouvelle attribution a lieu. **Retour à 1.3**         |

## Référence

- [Compendium · Scénarisation de l’interactivité](https://t-o-f.info/aide/#/creation/interactivite/scenarisation/)
