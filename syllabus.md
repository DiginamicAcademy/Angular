# Syllabus — Angular

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé | Angular |
| Titre RNCP 1 | RNCP37674 — TP Développeur web et web mobile |
| Titre RNCP 2 | RNCP37873 — TP Concepteur développeur d'applications |
| Blocs optionnels visés | Aucun |
| Durée | 5 journées, soit 35 heures |
| Langue | Français |
| Version du cours | v1.3.1 |
| Date du document | 3 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux personnes inscrites à une formation préparant au titre professionnel **Développeur web et web mobile (RNCP37674)** ou au titre professionnel **Concepteur développeur d'applications (RNCP37873)**. Aucun bloc optionnel n'est visé : le module s'adresse aux candidats de ces deux titres.

## 3. Prérequis

- Node.js 22.22.3 ou plus, ou 24.15 ou plus.
- Git et un compte GitHub.
- VS Code avec l'extension *Angular Language Service*, ou WebStorm, qui intègre le support Angular.
- Un navigateur Chromium ou Firefox avec l'extension *Angular DevTools*.
- Pour le projet de démo et le TP noté, dont le serveur est en Java : un JDK 21 ou plus récent. Maven n'est pas nécessaire, chaque serveur le télécharge au premier lancement.

Aucune connaissance préalable d'Angular n'est exigée : le cours part des fondamentaux.

## 4. Objectifs pédagogiques et contribution aux blocs

### Objectifs pédagogiques

À l'issue du module, l'apprenant sait :

- distinguer une bibliothèque d'un framework, expliquer les principes d'Angular et le situer face à React, Vue et Svelte ;
- typer du code TypeScript : types, interfaces, unions, narrowing, génériques, classes et *type guards* ;
- installer et configurer son environnement de travail, créer un projet avec la CLI Angular et connaître les commandes et outils d'aide ;
- découper une maquette en composants, définir les entrées et sorties, rédiger des user stories et des critères d'acceptation en Gherkin ;
- construire des interfaces avec les templates, les liaisons, le control flow, les signaux `signal` et `computed`, `input()` et `output()`, et la projection de contenu ;
- créer des services, utiliser l'injection de dépendances, charger des données avec `httpResource`, valider les réponses, écrire un intercepteur et un `InjectionToken` ;
- écrire des directives d'attribut, utiliser `hostDirectives`, créer des pipes et configurer la locale française ;
- mettre en place le routing : routes, chargement différé, paramètres, gardes, resolver, `linkedSignal` et `@defer` ;
- choisir l'emplacement de l'état, le persister dans `localStorage` de manière défensive et organiser le code en couches avec des fonctions pures ;
- construire des formulaires avec Signal Forms : validation, validation croisée, `debounce()`, `viewChild` et garde de sortie ;
- écrire des tests Vitest pour le domaine, les services, les requêtes HTTP et les composants, mesurer la couverture et rédiger un plan de tests ;
- sécuriser une application front-end (XSS, CSP), produire une build de production, mettre en place une CI/CD et publier sur GitHub Pages, puis lire du code Angular historique et ses migrations ;
- réinvestir ces notions dans un projet complet, du cahier des charges à la mise en ligne, avec le projet facultatif Time To.

### Contribution aux blocs RNCP

Le module travaille les compétences suivantes, recensées dans `RNCP.yaml`.

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP37674 | BC01 — Développer la partie front-end d'une application web ou web mobile sécurisée | Installer et configurer son environnement de travail |
| RNCP37674 | BC01 — Développer la partie front-end d'une application web ou web mobile sécurisée | Réaliser des interfaces utilisateur statiques |
| RNCP37674 | BC01 — Développer la partie front-end d'une application web ou web mobile sécurisée | Développer la partie dynamique des interfaces utilisateur |
| RNCP37873 | BC01 — Développer une application sécurisée | Installer et configurer son environnement de travail |
| RNCP37873 | BC01 — Développer une application sécurisée | Développer des interfaces utilisateur |
| RNCP37873 | BC01 — Développer une application sécurisée | Développer des composants métier |
| RNCP37873 | BC01 — Développer une application sécurisée | Contribuer à la gestion d'un projet informatique |
| RNCP37873 | BC02 — Concevoir et développer une application sécurisée organisée en couches | Définir l'architecture logicielle d'une application |
| RNCP37873 | BC03 — Préparer le déploiement d'une application sécurisée | Préparer et exécuter les plans de tests d'une application |
| RNCP37873 | BC03 — Préparer le déploiement d'une application sécurisée | Préparer et documenter le déploiement d'une application |
| RNCP37873 | BC03 — Préparer le déploiement d'une application sécurisée | Contribuer à la mise en production dans une démarche DevOps |

Les compétences non listées dans ce tableau ne sont pas travaillées par ce module.

## 5. Programme

Le programme est prévu sur 5 journées de 7 heures, soit 35 heures.

### Journée 1 — 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00–10:00 | 1 h | Introduction aux frameworks front-end : bibliothèque et framework, principes d'Angular, historique, comparaison avec React, Vue et Svelte | 01 |
| 10:00–12:30 | 2 h 30 | TypeScript : types, interfaces, unions, narrowing, génériques, *type guards* et classes | 02 |
| 13:30–15:30 | 2 h | Outils et création du projet : installation du poste, CLI Angular, structure du projet, tests, lint et versionnement | 03 |
| 15:30–17:00 | 1 h 30 | Conception : découpage d'une maquette en composants, entrées et sorties, user stories et critères d'acceptation en Gherkin | 04 |

### Journée 2 — 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00–12:30 | 3 h 30 | Composants, templates et signaux : liaisons, control flow, `signal` et `computed`, `input()` et `output()`, projection de contenu | 05 |
| 13:30–17:00 | 3 h 30 | Services, injection et HTTP : `@Service()`, `inject()`, `InjectionToken`, `httpResource`, validation, intercepteur | 06 |

### Journée 3 — 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00–11:00 | 2 h | Directives et pipes : directive d'attribut, liaisons d'hôte, `hostDirectives`, pipes personnalisés et intégrés, locale | 07 |
| 11:00–12:30 | 1 h 30 | Routing, première partie : routes, chargement différé, navigation et paramètres | 08 |
| 13:30–15:00 | 1 h 30 | Routing, seconde partie : gardes, resolver, `linkedSignal`, `@defer`, page 404 | 08 |
| 15:00–17:00 | 2 h | État, persistance et architecture : emplacement de l'état, `effect`, `localStorage`, architecture en couches, fonctions pures | 09 |

### Journée 4 — 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00–11:30 | 2 h 30 | Formulaires Signal Forms : `form()`, `[formField]`, validation, validation croisée, `debounce()`, `viewChild`, garde de sortie | 10 |
| 11:30–12:30 | 1 h | Tests, première partie : Vitest, tests unitaires du domaine et de la validation | 11 |
| 13:30–15:30 | 2 h | Tests, seconde partie : tests de composants, requêtes HTTP, couverture et plan de tests | 11 |
| 15:30–17:00 | 1 h 30 | Sécurité, build et déploiement, première partie : XSS, CSP et build de production | 12 |

### Journée 5 — 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00–10:00 | 1 h | Sécurité, build et déploiement, seconde partie : hébergement d'une SPA, CI/CD, GitHub Pages et lecture de code historique | 12 |
| 10:00–12:30 | 2 h 30 | TP noté, première partie : analyse du sujet de la caisse enregistreuse, conception et début d'implémentation | TP noté |
| 13:30–16:00 | 2 h 30 | TP noté, seconde partie : implémentation, tests et build | TP noté |
| 16:00–17:00 | 1 h | Bilan, revue de code et présentation du projet facultatif Time To | 13 |

Le projet Time To (chapitre 13) est facultatif et non noté. Il s'adresse aux apprenants qui souhaitent s'exercer en autonomie après la formation.

## 6. Méthodes pédagogiques

Les chapitres 01 à 12 suivent la même progression : « On théorise » pour les apports et les exemples, « On fait ensemble » pour la mise en œuvre guidée sur le projet Pokedev, « Vous faites » pour les exercices en autonomie, puis une check-list d'auto-évaluation.

Le projet Pokedev sert de fil rouge : il est créé puis complété pas à pas, chapitre après chapitre. Les corrigés sont fournis pour les phases qui produisent du code. Le projet de démo `angular22-zero` et le projet facultatif Time To permettent de réinvestir les notions sur d'autres exemples. L'évaluation certificative prend la forme d'un TP noté.

## 7. Moyens

- Environnement technique : Angular 22.1, Angular CLI 22.1, TypeScript 6.0, Vitest 4, Node.js 24 LTS (24.15 ou plus) ou Node.js 22.22.3 ou plus.
- Poste de travail avec Node.js, Git, VS Code ou WebStorm, et un navigateur Chromium ou Firefox avec Angular DevTools.
- JDK 21 ou plus récent pour les serveurs Java fournis avec le projet de démo et le TP noté.
- Dépôt du cours, boîte à outils Angular 22, projet de démo `angular22-zero` et dépôt du TP noté.
- Corrigés `pokedev-corriges.zip` et `time-to-corrige.zip`, fournis à la racine du dépôt du cours.
- Playgrounds TypeScript et Angular pour les exercices sans installation.

## 8. Modalités d'évaluation

- **Évaluation formative** : exercices « Vous faites » et check-lists de chaque chapitre, plan de tests du chapitre 11. Ces travaux servent d'auto-évaluation.
- **Évaluation certificative** : TP noté. L'apprenant réalise l'application Angular de la caisse enregistreuse d'un food truck, à partir du serveur Java fourni. Le sujet est dans le fichier `ENONCE.md` du dépôt [TP-Angular22](https://github.com/DiginamicAcademy/TP-Angular22).
- **Projet Time To** : facultatif et non noté.

## 9. Accessibilité

Les supports sont des fichiers Markdown et du code source textuel, fournis dans le dépôt du cours et dans des archives ZIP. Ils peuvent être consultés hors ligne après clonage du dépôt. Aucun contenu obligatoire n'est diffusé uniquement en audio ou en vidéo. Les exemples de code peuvent être copiés dans un éditeur ou exécutés dans les playgrounds indiqués.

## 10. Ressources

- Cours Angular, version v1.3.1 : [github.com/DiginamicAcademy/Angular](https://github.com/DiginamicAcademy/Angular)
- Boîte à outils Angular 22 : [github.com/DiginamicAcademy/Angular22-toolbox](https://github.com/DiginamicAcademy/Angular22-toolbox)
- Projet de démo pas à pas : [github.com/DiginamicFormation/angular22-zero](https://github.com/DiginamicFormation/angular22-zero)
- TP noté : [github.com/DiginamicAcademy/TP-Angular22](https://github.com/DiginamicAcademy/TP-Angular22)
- Documentation Angular : [angular.dev](https://angular.dev)
- Guide de migration : [angular.dev/update-guide](https://angular.dev/update-guide)
- Guide de style : [angular.dev/style-guide](https://angular.dev/style-guide)
- Playground TypeScript : [typescriptlang.org/play](https://www.typescriptlang.org/play)
- Playground Angular : [angular.dev/playground](https://angular.dev/playground)
- API Open-Meteo, utilisée par le projet Time To : [open-meteo.com](https://open-meteo.com)

## 11. Mise à jour

Ce syllabus a été généré le 3 décembre 2026 à partir de la version v1.3.1 du cours Angular. Il est régénéré à chaque version publiée du cours ; les compétences RNCP correspondantes sont consignées dans `RNCP.yaml`.
