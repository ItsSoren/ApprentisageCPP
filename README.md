# ApprentisageCPP — Exercices C++

![Statut : Apprentissage en cours](https://img.shields.io/badge/Statut-Apprentissage%20en%20cours-596780)
![Contribution : à préciser](https://img.shields.io/badge/Contribution-%C3%A0%20pr%C3%A9ciser-a78bfa)

Exercices de console et de flux et classe IPv4 partiellement implémentée. Ce dépôt documente une progression ; la contribution personnelle et les aides utilisées restent à confirmer.

[Contribution humaine et assistance IA](AI_USAGE.md) · [Portfolio](https://itssoren.github.io/)

## Parcours visible dans les sources

| Dossier | Contenu et état |
| --- | --- |
| `CPP_TD0_fiche1-6/` | Exercices sur console, flux, formats et fichiers ; plusieurs exemples sont commentés dans `main.cpp` |
| `AdresseIP/` | Classe IPv4 avec calcul du masque ; `ObtenirAdresseReseau` et `ObtenirAdresseDiffusion` ont encore un corps vide |

Le `main.cpp` d’AdresseIP affiche pour l’instant « Hello World! » : il ne teste pas encore la classe. Le dépôt ne doit donc pas être présenté comme une calculatrice réseau achevée.

## Ouvrir et compiler

Les deux fichiers `.pro` définissent des applications console **C++17**, sans modules Qt (`CONFIG -= qt`). Ils peuvent être ouverts dans Qt Creator avec un kit C++ configuré. Avec un compilateur compatible, compiler les sources de chaque dossier séparément ; les exemples commentés doivent être activés un par un selon l’exercice.

La compilation n’a pas été effectuée pendant cet audit. Les chemins de fichiers locaux utilisés dans certains exercices doivent être adaptés à la machine et les données de test conservées.

## Prochaines étapes utiles

1. Confirmer les parties écrites personnellement, l’énoncé et les aides utilisées dans [AI_USAGE.md](AI_USAGE.md).
2. Terminer les méthodes réseau/diffusion et ajouter des exemples expliqués avec résultats attendus.
3. Séparer progressivement les exercices commentés pour faciliter leur lecture et leur exécution.

Le binaire et le fichier `.qmake.stash` déjà suivis sont conservés dans cette PR : leur nettoyage peut être traité séparément. Le nom du dépôt est conservé pour préserver son URL.
