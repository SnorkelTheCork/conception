# Scénario

Trois étapes suivent le joueur, de son arrivée au bilan de la manche.

## Scène 1 (L’arrivée)

### Sous-scène 1.1 (Découvrir)

**Ce que l’interacteur voit**

- Quatre postes avec écran, manette et casque.
- Le titre, la forêt et les boutons **Jouer**, **Options** et **Quitter**.

**Ce que l’interacteur entend**

- Musique du menu et sons des boutons.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Attente au menu | Images en fondu | Musique | Le joueur découvre l’interface |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Sélectionner **Jouer** | Au menu | Lobby | Son d’appui | **Passage à 1.2** |
| Régler le volume | Dans **Options** | Curseur de volume | Volume ajusté | Adapter l’écoute |

### Sous-scène 1.2 (Se préparer)

![Lobby du prototype](./images/01-lobby.png)

**Ce que l’interacteur voit**

- Postes A à D, absents grisés, décompte et bouton **Prêt**.

**Ce que l’interacteur entend**

- Musique et confirmations des boutons.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Décompte actif | Secondes restantes | Bips | Le départ approche |
| Décompte à zéro | Fondu du lobby | Bip final, musique atténuée | **Passage à 1.3** |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Appuyer sur **Prêt** | Dans le lobby | Bouton vert, décompte de 3 s | Son d’appui | Départ lancé |
| Annuler | Nouvel appui avant zéro | Bouton réinitialisé | Son d’appui | Départ annulé dans la démo |
| Sélectionner **Quitter** | Dans le lobby | Menu | Son d’appui | **Retour à 1.1** |

### Sous-scène 1.3 (Découvrir son rôle)

**Ce que l’interacteur voit**

- Défilement ralenti, puis rôle rouge avec rebond et remontée.

**Ce que l’interacteur entend**

- Bips, pause et son de révélation commun aux quatre rôles.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Arrêt du défilement | Rôle révélé après la pause | Son commun | Identité découverte |
| Fin de l’animation | Forêt | Fin du tirage | Contrôle du personnage. **Passage à 2.1** |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Observer | Pendant le tirage | Nom du rôle | Son commun | Mémoriser son identité |

## Scène 2 (La forêt)

### Sous-scène 2.1 (Explorer et agir)

![Vue du Radio-opérateur](./images/03-exploration.png)

**Ce que l’interacteur voit**

- Forêt sombre, rôle, commandes, inventaire, endurance et chrono.
- Silhouettes identiques et signaux des autres postes.

**Ce que l’interacteur entend**

- Course, bips radio et sons d’action.
- Les échanges passent par les signaux du jeu.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Signal reçu | Message, auteur et direction | Bip radio | Suivre, répondre ou s’éloigner |
| Porteur de radio éliminé | Radio au sol | Aucun son supplémentaire | Un soldat peut la reprendre |
| Grenade près de l’Imitateur | Flash et état immobilisé | Impact | Gel pendant 3 s |
| Mine déclenchée par l’Imitateur | Flash | Impact à proximité | Imitateur éliminé |
| Capacité temporaire terminée | Indication disparue | Aucun son supplémentaire | Adapter son action |
| Joueur éliminé, soldats encore actifs | Vue spectateur | Aucun son supplémentaire | **Passage à 3.1** |
| Huit minutes écoulées ou tous les soldats sortis du jeu | Bilan | Musique de fin | **Passage à 3.2** |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Se déplacer, courir ou sauter | En exploration | Vue mobile, endurance consommée en course | Course | Choisir sa route |
| S’accroupir ou se cacher | Dans un abri | Vue abaissée | Aucun son supplémentaire | Éviter les rencontres |
| Envoyer un signal | Tous les rôles | Danger, regroupement ou repère | Bip radio | Tous le reçoivent, dont l’Imitateur |
| Ouvrir la carte | Cartographe, capacité disponible | Carte | Activation | **Passage à 2.2** |
| Tracer son chemin | Cartographe, usage disponible | Piste temporaire | Activation | Piste de 5 s, deux usages |
| Demander les coordonnées | Radio, demande disponible | Coordonnées et repère partagé | Bip radio | Guider le groupe, deux demandes |
| Activer l’écho | Radio, capacité disponible | Points anonymes | Bip radio | Repérer les présences pendant 5 s |
| Lancer une grenade | Porteur de charge, grenade disponible | Lancer et réticule | Lancer | Tenter un gel, une grenade |
| Poser une mine | Porteur de charge, mine disponible | Mine au sol | Action | Piéger l’Imitateur, une mine |
| Activer la discrétion | Imitateur, capacité disponible | Durée affichée | Activation | Échapper à l’écho et approcher accroupi pendant 5 s |
| Frapper ou lancer le couteau | Couteau équipé | Coup ou projectile visible | Geste | Toucher un adversaire. Le couteau lancé est récupérable par les soldats |
| Ramasser la radio ou le couteau | Objet accessible au sol | Invite et objet récupéré | Ramassage | Utiliser l’objet. L’Imitateur peut reprendre le couteau |
| Changer d’objet ou allumer la lampe | Équipement disponible | Objet ou faisceau | Action | Adapter son équipement |
| Noter un soupçon | Soldat visant un personnage | Confirmation | Aucun son supplémentaire | Soupçon conservé au rapport |
| Appeler l’hélicoptère | Soldat avec radio dans la clairière | Balise verte et décompte | Confirmation | **Passage à 2.3**, même avec les deux demandes épuisées |

### Sous-scène 2.2 (Lire la carte)

**Ce que l’interacteur voit**

- Zones explorées, position et durée restante.
- Extraction connue ou coordonnées récemment reçues.

**Ce que l’interacteur entend**

- Sons du jeu et signaux radio.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Après 7 s | Carte fermée | Aucun son supplémentaire | **Retour à 2.1**, ou **2.3** pendant l’extraction |
| Élimination ou fin de manche | Spectateur ou bilan | Musique au bilan | **Passage à 3.1** si la manche continue, sinon **3.2** |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Scruter | Carte ouverte | Labyrinthe connu | Sons du jeu | Choisir sa direction |
| Envoyer un signal | Pour guider les autres | Repère | Bip radio | Transmettre une indication |

### Sous-scène 2.3 (Attendre l’extraction)

**Ce que l’interacteur voit**

- Balise verte et décompte dans la clairière.

**Ce que l’interacteur entend**

- Signaux radio et annonce d’arrivée.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Après 20 s | Invite **Embarquer** | Signal d’arrivée | Extraction accessible à chaque soldat |
| Joueur éliminé | Spectateur ou bilan | Musique au bilan | **Passage à 3.1**, ou **3.2** si la manche finit |
| Chrono à zéro ou tous les soldats sortis du jeu | Bilan | Musique de fin | **Passage à 3.2** |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Se protéger ou guider | Pendant l’attente | Actions et signaux | Actions et bips | Utiliser les capacités de 2.1 |
| Quitter la clairière | Chercher un abri ou un partenaire | Décompte local masqué | Déplacement | **Retour à 2.1**, appel maintenu |
| Embarquer | Soldat dans la zone, hélicoptère arrivé | Évasion confirmée | Confirmation | Temps enregistré. **Passage à 3.1** si la manche continue, sinon **3.2** |

## Scène 3 (La fin)

### Sous-scène 3.1 (Observer)

**Ce que l’interacteur voit**

- Son état et le point de vue d’un soldat encore actif.

**Ce que l’interacteur entend**

- Sons de la partie et changements de vue.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Soldat observé sorti du jeu | Autre soldat suivi | Aucun son supplémentaire | Continuer à observer |
| Fin de manche | Bilan | Musique de fin | **Passage à 3.2** |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Changer de vue | Plusieurs soldats actifs | Autre caméra et identifiant | Interface | Observer un autre soldat |

### Sous-scène 3.2 (Lire le bilan)

![Bilan de la manche](./images/06-resume.png)

**Ce que l’interacteur voit**

- Résultat, survivants, rôles révélés, évasions et éliminations.
- Boutons **Menu** et **Rejouer**.

**Ce que l’interacteur entend**

- Musique de fin et sons des boutons.

#### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Ouverture du bilan | Résultats et rôles | Musique de fin | Identité de l’Imitateur révélée. Rapport de mission enregistré |

#### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Consulter les résultats | Au bilan | Événements et rôles | Musique | Comprendre la manche |
| Sélectionner **Menu** | Au bilan | Accueil | Appui et musique du menu | **Retour à 1.1** |
| Sélectionner **Rejouer** | Au bilan | Nouveau tirage | Appui et bips | Nouveaux rôles. **Retour à 1.3** |

## Référence

- [Compendium · Scénarisation](https://t-o-f.info/aide/#/creation/interactivite/scenarisation/)

Texte abrégé avec OpenAI Codex (GPT-6.1). Requête « raccourcit tous les textes dans scenario ».
