# Programmation

### Objectif individuel (Nour)

Une carte toujours identique risque d’être mémorisée. J’ai donc étudié comment varier la forêt d’une manche à l’autre, puis vérifié quel environnement de développement convenait à cette partie du projet. Je veux que les joueurs se retrouvent devant de nouveaux choix à chaque manche.

Est-ce que je peux faire varier les chemins et l’extraction en réutilisant la même carte dans Unity?

### Recherche et conception

J’ai étudié le système de cartes de Dead by Daylight. Les développeurs expliquent que des règles déterminent la forme de la carte et la position de lieux importants. Le reste est complété avec des tuiles génériques orientées au hasard. Pour Badham Preschool, ils ont créé plusieurs versions en conservant ses bâtiments et repères.

![alt text](<images/2899093390_preview_Badham Preschool I.jpg>)
![alt text](<images/2899093390_preview_Badham Preschool II.jpg>)
![alt text](<images/2899093390_preview_Badham Preschool III.jpg>)

Une carte fixe donne les mêmes possibilités à chaque manche. Générer une forêt au complet à chaque fois demanderait de reconstruire les sentiers et leurs embranchements. J’ai donc retenu une solution intermédiaire. Les quatre départs et les chemins principaux restent en place. Le programme fait varier **une zone d’extraction parmi trois** et **l’état de trois raccourcis**.

J’ai comparé les outils selon les besoins du projet ainsi que mes propres compétences. Unity était le meilleur choix pour cette partie car c'est un logiciel fabriqué pour créer des jeux vidéos, dans lequel il est simple et efficace de faire des tests concernant le code et de facilement visualiser les résultat.

### Unity et test de faisabilité

À l'aide de OpenAI Codex, j'ai imaginé une carte adaptée à notre concept et développé un programme simple pour tester et démontrer les changements que peut subir la carte.

Le bouton 'regénérer' permet de regénérer la configuration de la carte, changeant les emplacements des zones d'extraction entre 3 options, et ouvrant/fermant les passages.

Le test consistera simplement à regénerer plusieurs fois la carte et observer si les changements correspondent à l'objectif désiré. Il faut que 'les joueurs se retrouvent devant de nouveaux choix à chaque manche.'

Pour cela, je vérifie que l’extraction change, que les passages peuvent changer d’état et qu’on ne retombe pas immédiatement sur la même configuration.

Le H indique l’extraction et les P indiquent les passages.

![alt text](images/foret-variable-configuration-1.jpg)

L'extraction à l’ouest et le passage près du départ A bloqué

![alt text](images/foret-variable-configuration-2.jpg)

Après regénération, l'extraction au sud et le passage près du départ C aussi bloqué

### Code qui change la carte

Les fonctions importantes dans le code sont ChoisirConfigurationCarte(), TirerSansRepeter et SetActive()

Au début d’une manche, NouvelleManche appelle ChoisirConfigurationCarte. Cette fonction choisit l’extraction et l’état des passages. TirerSansRepeter évite de reprendre immédiatement le tirage précédent. SetActive active ou désactive les objets de la scène, comme une zone d’extraction ou un blocage.

### Vidéo de démonstration

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/FxkDH0W-MvI?si=sQu0kgftv82_j-G9" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Multijoueur (Bradley)

Pour ma part, j'ai voulu tenter de créer un « lobby ». Comment est-on censé concevoir un jeu multijoueur si l'on ne peut pas rassembler les joueurs afin qu'ils puissent lancer la partie ensemble?

### Recherche de guide

Comme c'est la première fois que je tente de réaliser un projet de ce genre, j'ai cherché un guide expliquant comment créer une salle d'attente. Après quelques recherches, je suis tombé sur la vidéo « [Making a MULTIPLAYER Game? Join your Players with LOBBY!](https://www.youtube.com/watch?v=-KDlEBfCBiU&t=27s) » de « Code Monkey ». Cette vidéo m'a beaucoup aidé à appréhender le mode multijoueur dans Unity.

### Paquets

Pour rendre le script fonctionnel, j'ai dû installer les paquets « Lobby », « Relay » et « Netcode for GameObjects ». Le « Multiplayer Play Mode » n'est pas indispensable, mais il m'a aidé à tester ma version du projet.

### Comment ca marche

Pour commencer, l'hôte doit appuyer sur le bouton « créer un salon ». Il obtient alors un code qu'il peut partager avec les autres joueurs. Une fois ce code saisi, les autres joueurs peuvent cliquer sur le bouton « rejoindre via un code » pour accéder au serveur de l'hôte. Ils ont également la possibilité de consulter la « liste des salons » pour voir s'il en existe des disponibles.

Lorsque tout est prêt, l'hôte peut cliquer sur le bouton « démarrer » pour lancer la partie, ce qui a pour effet de faire entrer lui-même ainsi que les autres joueurs dans le jeu.

### Vidéo de démonstration

<iframe width="560" height="315" src="https://www.youtube.com/embed/0I2wWLPYiXc?si=rpOogQZr-JwuqGVn" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
