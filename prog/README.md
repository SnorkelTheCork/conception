# Programmation

### Objectif individuel (Nour)

Une carte toujours identique risque d’être mémorisée. J’ai donc étudié comment varier la forêt d’une manche à l’autre, puis vérifié quel environnement de développement convenait à cette partie du projet. Je veux que les joueurs se retrouvent devant de nouveaux choix à chaque manche.

Est-ce que je peux faire varier les chemins et l’extraction en réutilisant la même carte dans Unity?

### Recherche

J’ai étudié le système de cartes de Dead by Daylight. Les développeurs expliquent que des règles déterminent la forme de la carte et la position de lieux importants. Le reste est complété avec des tuiles génériques orientées au hasard. Pour Badham Preschool, ils ont créé plusieurs versions en conservant ses bâtiments et repères.

[images]

Une carte fixe donne les mêmes possibilités à chaque manche. Générer une forêt entière demanderait de reconstruire les sentiers et leurs embranchements. J’ai retenu une solution intermédiaire. Les quatre départs et les chemins principaux restent en place. Le programme fait varier **une zone d’extraction parmi trois** et **l’état de trois raccourcis**.

### Prototype dans Unity

La vue de haut permet de comparer les configurations sans se déplacer dans la forêt. Les cercles **A à D** montrent les départs, les **H** indiquent les zones d’extraction et les **P** indiquent les passages. Le H actif est jaune, les passages ouverts sont verts et les repères inactifs sont gris et transparents.

- **1 · Carte fixe.** Le bouton **Régénérer** conserve la même configuration.
- **2 · Extraction variable.** Le bouton change la zone active. Les passages restent ouverts.
- **3 · Extraction et passages variables.** Le bouton change l’extraction et les obstacles. C’est le mode actif au lancement de la démo.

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

| Essai                                 | Résultat observé                                                                                                                 |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Régénérer en mode carte fixe          | L’extraction reste au nord-est et les trois passages restent ouverts.                                                            |
| Régénérer en mode extraction variable | La zone active change et les passages restent ouverts.                                                                           |
| Régénérer en mode complet             | La zone active et l’état des passages changent. Une seule zone est active, avec au moins un passage ouvert et un passage bloqué. |

Le test automatisé a contrôlé **161 régénérations** dans les trois modes. Il valide les règles de tirage et l’état des objets de la scène. L’accessibilité de toutes les zones depuis chacun des quatre départs reste à vérifier.

![Première configuration, extraction à l’ouest et passage près du départ A bloqué](./images/foret-variable-configuration-1.jpg)

![Après régénération, extraction au sud et passage près du départ C également bloqué](./images/foret-variable-configuration-2.jpg)

### Vidéo de démonstration

La séquence à filmer compare les trois modes et surligne l’appel à `ChoisirExtraction()` puis à `ChoisirBlocages()` quand la configuration change à l’écran.

<!-- lien YouTube -->

[Consignes de la démo de faisabilité](https://t-o-f.info/aide/#/creation/interactivite/faisabilite/)

Rédaction assistée par OpenAI Codex (GPT-6).

## Multijoueur (Bradley)

...
