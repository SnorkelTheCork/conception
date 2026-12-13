# Programmation

### Objectif individuel (Nour)

Une carte toujours identique risque d’être mémorisée. J’ai donc étudié comment varier la forêt d’une manche à l’autre, puis vérifié quel environnement de développement convenait à cette partie du projet. Je veux que les joueurs se retrouvent devant de nouveaux choix à chaque manche.

Est-ce que je peux faire varier les chemins et l’extraction en réutilisant la même carte dans Unity?

### Recherche et conception

J’ai étudié le système de cartes de Dead by Daylight. Les développeurs expliquent que des règles déterminent la forme de la carte et la position de lieux importants. Le reste est complété avec des tuiles génériques orientées au hasard. Pour Badham Preschool, ils ont créé plusieurs versions en conservant ses bâtiments et repères.

[images]

Une carte fixe donne les mêmes possibilités à chaque manche. Générer une forêt au complet à chaque fois demanderait de reconstruire les sentiers et leurs embranchements. J’ai donc retenu une solution intermédiaire. Les quatre départs et les chemins principaux restent en place. Le programme fait varier **une zone d’extraction parmi trois** et **l’état de trois raccourcis**.

J’ai comparé les outils selon les besoins du projet ainsi que mes propres compétences. Unity était le meilleur choix pour cette partie car c'est un logiciel fabriqué pour créer des jeux vidéos, dans lequel il est simple et efficace de faire des tests concernant le code et de facilement visualiser les résultat.

### Prototype dans Unity

À l'aide de OpenAI Codex, j'ai imaginé une carte adaptée à notre concept et développé un programme simple pour tester et démontrer les changements que peut subir la carte.

[gif]

- Le bouton 'regénérer' permet de regénérer la configuration de la carte, changeant les emplacements des zones d'extraction entre 3 options, et ouvrant/fermant les passages.

### Code qui change la carte

Dans `ConfigurationForet.cs`, `ChoisirExtraction()` active une seule zone. `ChoisirBlocages()` choisit l’état des passages et `AppliquerBlocages()` active les obstacles correspondants dans la scène.

```csharp
for (int i = 0; i < blocages.Length; i++)
{
    blocages[i].SetActive((masqueBlocages & (1 << i)) != 0);
}
```

Le masque contient une décision par raccourci. Un bit à `1` active l’obstacle et bloque le passage. Les deux cas extrêmes sont écartés pour conserver au moins un passage ouvert et un passage bloqué. Les six combinaisons de passages et les trois zones d’extraction donnent **18 configurations possibles**. Le tirage écarte aussi la dernière zone active et le dernier ensemble de blocages pour rendre chaque nouvelle génération visible.

### Tests de faisabilité

Le test consistera simplement à regénerer plusieurs fois la carte et observer si les changements correspondent à l'objectif désiré. Il faut que 'les joueurs se retrouvent devant de nouveaux choix à chaque manche.'
![Première configuration, extraction à l’ouest et passage près du départ A bloqué](./images/foret-variable-configuration-1.jpg)

![Après régénération, extraction au sud et passage près du départ C également bloqué](./images/foret-variable-configuration-2.jpg)

### Vidéo de démonstration

La séquence à filmer compare les trois modes et surligne l’appel à `ChoisirExtraction()` puis à `ChoisirBlocages()` quand la configuration change à l’écran.

<!-- lien YouTube -->

[Consignes de la démo de faisabilité](https://t-o-f.info/aide/#/creation/interactivite/faisabilite/)

Rédaction assistée par OpenAI Codex (GPT-6).

## Multijoueur (Bradley)

...
