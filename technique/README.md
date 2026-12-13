# Technique
## Équipements
Liste des équipements
- 1	Ordinateur fixe Windows avec carte graphique possédant 4 sorties vidéo indépendantes
- 4	Moniteurs HDMI / DisplayPort
- 4	Câbles HDMI ou DisplayPort
- 4	Manettes filaires USB (GameSir Tegenaria Lite)
- 1	Hub USB 3.0 alimenté
- 4	Casques-micros filaires
- 1	Amplificateur / distributeur audio avec 4 sorties casque
- 1	Ensemble de câbles audio et adaptateurs compatibles
- 1	Multiprise électrique
- 1	Table pour le support de l’ordinateur
- 4	Court Rideau style marionette 
- 4	Éclairage DMX
- Équipements non nécessaires
•	Vidéoprojecteurs
•	Caméras de détection
•	Capteurs de mouvement
•	Routeur et switch réseau
•	Serveur externe
•	Éclairage DMX / ArtNet
## Logiciels
Logiciels et environnements numériques
L'installation repose principalement sur Unity, qui constitue l'environnement central de développement et d'exécution du jeu. Il permet de gérer l'environnement 3D partagé, les personnages, l'attribution des rôles, les interactions, les interfaces utilisateur et les événements de la partie. Le système Input System de Unity assure la reconnaissance et la gestion des quatre manettes, tandis que la fonctionnalité Multi-Display permet de répartir les différentes vues du jeu sur les quatre moniteurs. La gestion des interfaces est effectuée avec les Canvas de Unity, et les effets sonores ainsi que les communications radio sont organisés à l'aide de ses outils audio et d'une interface audio compatible. Le système fonctionne localement sur un ordinateur Windows : aucun serveur externe ni réseau multijoueur n'est nécessaire. Les logiciels de projection, de gestion DMX, de traitement de capteurs et les protocoles de communication tels que OSC, UDP et SLIP ne sont pas requis dans cette configuration.
Liste des logiciels

Catégorie	Logiciel / système	Utilisation 
- Système d'exploitation	Windows	Gestion de l'ordinateur et des quatre affichages
- Environnement de développement	Unity	Développement et exécution du jeu
- Programmation	C#	Gestion des rôles, personnages, interactions et règles
- Gestion des manettes	Unity Input System	Reconnaissance et association des quatre manettes
- Affichage vidéo	Unity Multi-Display	Répartition des caméras sur les quatre moniteurs
- Interfaces utilisateur	Unity Canvas / UI	Création des interfaces propres à chaque rôle
- Gestion audio	Unity Audio Mixer	Organisation des effets sonores et de l'ambiance
- Gestion audio matérielle	Logiciel et pilotes de l'interface audio	Configuration des sorties du casque


## Synoptique
![Synoptique de l’installation](./Synoptique.png)

L'installation repose sur un ordinateur central qui exécute une seule application Unity et gère une partie multijoueur locale pouvant accueillir jusqu'à quatre joueurs simultanément. Les quatre joueurs partagent le même environnement virtuel, mais disposent chacun de leur propre écran, de leur propre caméra, de leur interface utilisateur et de leur manette.<br>

**Affichage vidéo** : L'ordinateur central utilise quatre sorties vidéo indépendantes de sa carte graphique, en HDMI ou DisplayPort, afin de transmettre une image différente à chacun des quatre moniteurs. Dans Unity, la fonctionnalité Multi-Display permet d'associer chaque caméra et chaque interface Canvas à son écran respectif. Ainsi, chaque joueur voit uniquement les informations liées à son rôle : imitateur, cartographe, radio-opérateur ou porteur de charge.<br>

**Contrôles et commandes** : Les quatre manettes filaires sont reliées à un hub USB 3.0 alimenté, lui-même connecté à l'ordinateur central par USB. Les commandes sont reconnues individuellement par Unity grâce au système Input System, notamment aux composants PlayerInput et PlayerInputManager. Chaque manette est ainsi associée à un personnage et à des actions différentes selon le rôle attribué. <br>

**Système audio** : Le son du jeu est transmis de l'ordinateur vers une interface audio par connexion USB. Le signal audio stéréo ressort ensuite de l'interface par une sortie ligne analogique et rejoint un amplificateur ou distributeur audio à quatre sorties casque. Celui-ci permet aux quatre joueurs d'entendre l'ambiance sonore et les effets du jeu à travers leurs casques filaires. Pour les communications vocales, les microphones des quatre casques doivent également être reliés à des entrées audio indépendantes. L'ordinateur pourra alors capter chaque voix séparément et Unity pourra gérer leur transmission dans le système de communication radio du jeu.<br>

**Gestion des communications et du réseau** : Puisque les quatre joueurs utilisent un seul ordinateur et une seule application Unity, aucun réseau local entre plusieurs ordinateurs n'est nécessaire. Les échanges de commandes passent par USB, les signaux vidéo par HDMI ou DisplayPort et les signaux audio par USB et connexions analogiques. La logique multijoueur est entièrement gérée dans Unity par le Game Manager et le Role Manager, qui centralisent les événements, les rôles et les actions des joueurs. Les protocoles réseau comme UDP, OSC, SLIP ou Wi-Fi ne sont donc pas nécessaires dans cette configuration locale.
Cette architecture permet de conserver un environnement de jeu commun tout en offrant une expérience individuelle à chaque joueur, grâce à quatre affichages indépendants et à des interfaces adaptées à leurs rôles respectifs.<br>



## Plans
![Vue des appareils](./haut_appareils.png)
![Vue de dessus de l’installation](./vue_dessus.png)
![Vue de face de l’installation](./vue_face.png)
![Vue du poste de jeu](./vue_jeu.png)
![Plan 2D de l’installation](./plan_2d.png)

## Budget
Équipement	Quantité	Coût estimé
- Casques-micros filaires	4	220–380 $
- Amplificateur / distributeur de casques	1	72 $
- Hub USB 3.0 alimenté	1	40–60 $
- Petit rideau noir	1	17 $
- Tringle à rideau	1	14 $

BUDGET TOTAL ESTIMÉ : 417–624 $ CAD + les taxes 
- Budget cible à prévoir : 520 $ CAD

## Demo technique
https://github.com/user-attachments/assets/966dd21f-268d-46fc-93ec-e334a52187bb

## Processus de recherche
https://github.com/user-attachments/assets/fe86dd65-42c4-4edb-9342-d85dfe09ad7a



