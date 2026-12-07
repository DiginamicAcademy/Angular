# Syllabus - Angular

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé | Angular |
| Titre RNCP 1 | RNCP37674 - TP - Développeur web et web mobile (niveau 5, ministère du Travail et des Solidarités) |
| Titre RNCP 2 | RNCP37873 - TP - Concepteur développeur d'applications (niveau 6, ministère du Travail et des Solidarités) |
| Blocs optionnels visés | Aucun |
| Durée | 5 journées, soit 35 heures |
| Mode de déroulement | Mixte : présentiel, distanciel ou les deux selon la session |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Langue | Français |
| Version du cours | v1.3.3 |
| Date du document | 7 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux personnes inscrites à une formation préparant au titre professionnel **Développeur web et web mobile (RNCP37674, niveau 5)** ou au titre professionnel **Concepteur développeur d'applications (RNCP37873, niveau 6)**. Aucun bloc optionnel n'est visé : le module s'adresse aux candidats de ces deux titres.

## 3. Prérequis

- Node.js 22.22.3 ou plus, ou 24.15 ou plus. La CLI Angular 22 refuse les versions antérieures.
- Git et un compte GitHub.
- VS Code avec l'extension *Angular Language Service*, ou WebStorm, qui intègre le support Angular.
- Un navigateur Chromium ou Firefox avec l'extension *Angular DevTools*.
- Pour le projet de démonstration et le TP noté, dont le serveur est en Java : un JDK 21 ou plus récent. Maven n'est pas nécessaire, chaque serveur le télécharge au premier lancement.

Aucune connaissance préalable d'Angular n'est exigée : le cours part des fondamentaux.

## 4. Objectifs pédagogiques et contribution aux blocs

### Objectifs pédagogiques

À l'issue du module, l'apprenant sait :

1. Distinguer une bibliothèque d'un framework, expliquer les principes d'Angular et le situer face à React, Vue et Svelte.
2. Typer du code TypeScript : types, interfaces, unions, narrowing, génériques, classes et *type guards*.
3. Installer et configurer son environnement de travail, créer un projet avec la CLI Angular et connaître les commandes et outils d'aide, dont un serveur MCP.
4. Découper une maquette en composants, définir les entrées et sorties, rédiger des user stories et des critères d'acceptation en Gherkin.
5. Construire des interfaces avec les templates, les liaisons, le control flow, les signaux `signal` et `computed`, `input()` et `output()`, et la projection de contenu.
6. Créer des services, utiliser l'injection de dépendances, charger des données avec `httpResource`, valider les réponses, écrire un intercepteur et un `InjectionToken`.
7. Écrire des directives d'attribut, utiliser `hostDirectives`, créer des pipes et configurer la locale française.
8. Mettre en place le routing : routes, chargement différé, paramètres, gardes, resolver, `linkedSignal` et `@defer`.
9. Choisir l'emplacement de l'état, le persister dans `localStorage` de manière défensive et organiser le code en couches avec des fonctions pures.
10. Construire des formulaires avec Signal Forms : validation, validation croisée, `debounce()`, `viewChild` et garde de sortie.
11. Écrire des tests Vitest pour le domaine, les services, les requêtes HTTP et les composants, mesurer la couverture et rédiger un plan de tests.
12. Sécuriser une application front-end (XSS, CSP), produire une build de production, mettre en place une CI/CD et publier sur GitHub Pages, puis lire du code Angular historique et ses migrations.
13. Réinvestir ces notions dans un projet complet, du cahier des charges à la mise en ligne, avec le projet facultatif Time To.

### Contribution aux blocs RNCP

Le module travaille les compétences suivantes.

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP37674 | BC01 - Développer la partie front-end d'une application web ou web mobile sécurisée | Installer et configurer son environnement de travail |
| RNCP37674 | BC01 - Développer la partie front-end d'une application web ou web mobile sécurisée | Réaliser des interfaces utilisateur statiques |
| RNCP37674 | BC01 - Développer la partie front-end d'une application web ou web mobile sécurisée | Développer la partie dynamique des interfaces utilisateur |
| RNCP37873 | BC01 - Développer une application sécurisée | Installer et configurer son environnement de travail |
| RNCP37873 | BC01 - Développer une application sécurisée | Développer des interfaces utilisateur |
| RNCP37873 | BC01 - Développer une application sécurisée | Développer des composants métier |
| RNCP37873 | BC01 - Développer une application sécurisée | Contribuer à la gestion d'un projet informatique |
| RNCP37873 | BC02 - Concevoir et développer une application sécurisée organisée en couches | Définir l'architecture logicielle d'une application |
| RNCP37873 | BC03 - Préparer le déploiement d'une application sécurisée | Préparer et exécuter les plans de tests d'une application |
| RNCP37873 | BC03 - Préparer le déploiement d'une application sécurisée | Préparer et documenter le déploiement d'une application |
| RNCP37873 | BC03 - Préparer le déploiement d'une application sécurisée | Contribuer à la mise en production dans une démarche DevOps |

Les compétences non listées dans ce tableau ne sont pas travaillées par ce module.

## 5. Programme

Le programme est prévu sur 5 journées de 7 heures, soit 35 heures. Chaque journée va de 9h00 à 12h30 et de 13h30 à 17h00. La pause déjeuner a lieu de 12h30 à 13h30.

### Journée 1 : 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00-10:00 | 1 h | Introduction aux frameworks front-end : bibliothèque et framework, principes d'Angular, historique, comparaison avec React, Vue et Svelte | 01 |
| 10:00-12:30 | 2 h 30 | TypeScript : types, interfaces, unions, narrowing, génériques, *type guards* et classes | 02 |
| 13:30-15:30 | 2 h | Outils et création du projet : installation du poste, CLI Angular, structure du projet, tests, lint, versionnement et ressources d'aide, dont un serveur MCP | 03 |
| 15:30-17:00 | 1 h 30 | Conception : découpage d'une maquette en composants, entrées et sorties, user stories et critères d'acceptation en Gherkin | 04 |

### Journée 2 : 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00-12:30 | 3 h 30 | Composants, templates et signaux : liaisons, control flow, `signal` et `computed`, `input()` et `output()`, projection de contenu | 05 |
| 13:30-17:00 | 3 h 30 | Services, injection de dépendances et HTTP : `@Service()`, `inject()`, `InjectionToken`, `httpResource`, validation, intercepteur | 06 |

### Journée 3 : 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00-11:00 | 2 h | Directives et pipes : directive d'attribut, liaisons d'hôte, `hostDirectives`, pipes personnalisés et intégrés, locale | 07 |
| 11:00-12:30 | 1 h 30 | Routing, première partie : routes, chargement différé, navigation et paramètres | 08 |
| 13:30-15:00 | 1 h 30 | Routing, seconde partie : gardes, resolver, `linkedSignal`, `@defer`, page 404 | 08 |
| 15:00-17:00 | 2 h | État, persistance et architecture : emplacement de l'état, `effect`, `localStorage`, architecture en couches, fonctions pures | 09 |

### Journée 4 : 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00-11:30 | 2 h 30 | Formulaires Signal Forms : `form()`, `[formField]`, validation, validation croisée, `debounce()`, `viewChild`, garde de sortie | 10 |
| 11:30-12:30 | 1 h | Tests, première partie : Vitest, tests unitaires du domaine et de la validation | 11 |
| 13:30-15:30 | 2 h | Tests, seconde partie : tests de composants, requêtes HTTP, couverture et plan de tests | 11 |
| 15:30-17:00 | 1 h 30 | Sécurité, build et déploiement, première partie : XSS, CSP et build de production | 12 |

### Journée 5 : 7 heures

| Horaire | Durée | Contenu | Chapitre |
|---|---|---|---|
| 09:00-10:00 | 1 h | Sécurité, build et déploiement, seconde partie : hébergement d'une SPA, CI/CD, GitHub Pages et lecture de code historique | 12 |
| 10:00-12:30 | 2 h 30 | TP noté, première partie : analyse du sujet de la caisse enregistreuse, conception et début d'implémentation | TP noté |
| 13:30-16:00 | 2 h 30 | TP noté, seconde partie : implémentation, tests et build | TP noté |
| 16:00-17:00 | 1 h | Bilan, revue de code et présentation du projet facultatif Time To | 13 |

Le projet Time To (chapitre 13) est facultatif et non noté. Il s'adresse aux apprenants qui souhaitent s'exercer en autonomie après la formation.

## 6. Méthodes pédagogiques

Les chapitres 01 à 12 suivent la même progression : "On théorise" pour les apports et les exemples, "On fait ensemble" pour la mise en œuvre guidée sur le projet Pokedev, "Vous faites" pour les exercices en autonomie, puis une check-list d'auto-évaluation.

Le projet Pokedev sert de fil rouge : il est créé puis complété pas à pas, chapitre après chapitre. Les corrigés sont fournis pour les phases qui produisent du code. Le projet de démonstration angular22-zero et le projet facultatif Time To permettent de réinvestir les notions sur d'autres exemples. L'évaluation certificative prend la forme d'un TP noté.

Le formateur ou la formatrice anime les apports, guide la mise en œuvre sur le projet et corrige les exercices. Selon la session, l'animation a lieu en présentiel, à distance ou en mode mixte. Les apprenants travaillent sur leur propre poste et peuvent poser leurs questions à tout moment.

## 7. Moyens

- Mode de déroulement : présentiel, distanciel ou mixte selon la session.
- Encadrement : un formateur ou une formatrice anime le module. En distanciel, il ou elle intervient par visioconférence et partage d'écran.
- Environnement technique : Angular 22.1, Angular CLI 22.1, TypeScript 6.0, Vitest 4, Node.js 24 LTS (24.15 ou plus) ou Node.js 22.22.3 ou plus.
- Poste de travail avec Node.js, Git, VS Code ou WebStorm, et un navigateur Chromium ou Firefox avec Angular DevTools.
- JDK 21 ou plus récent pour les serveurs Java fournis avec le projet de démonstration et le TP noté.
- Dépôt du cours, boîte à outils Angular 22, projet de démonstration angular22-zero et dépôt du TP noté.
- Corrigés pokedev-corriges.zip et time-to-corrige.zip, fournis avec le cours.
- Playgrounds TypeScript et Angular pour les exercices sans installation.
- Pour le distanciel : une connexion internet, un microphone et, si possible, une webcam.

## 8. Modalités d'évaluation

- **Évaluation formative** : exercices "Vous faites" et check-lists de chaque chapitre, plan de tests du chapitre 11. Ces travaux servent d'auto-évaluation.
- **Évaluation certificative** : TP noté. L'apprenant réalise l'application Angular de la caisse enregistreuse d'un food truck, à partir du serveur Java fourni. Le sujet est distribué dans le dépôt https://github.com/DiginamicAcademy/TP-Angular22. Le TP occupe cinq heures du programme.
- **Projet Time To** : facultatif et non noté.

## 9. Accessibilité

Le module peut se dérouler en présentiel, en distanciel ou en mode mixte. Les supports sont des fichiers Markdown et du code source textuel, fournis avec le cours et dans des archives ZIP. Ils peuvent être consultés hors ligne après clonage du dépôt. Aucun contenu obligatoire n'est diffusé uniquement en audio ou en vidéo. Les exemples de code peuvent être copiés dans un éditeur ou exécutés dans les playgrounds indiqués.

En distanciel, une connexion internet et un navigateur récent sont nécessaires. Le formateur ou la formatrice adapte le rythme et les modalités aux besoins des apprenants.

## 10. Ressources

### Chapitres du cours

**Chapitre 01 : Introduction aux frameworks front-end.**
Résumé : le chapitre distingue une bibliothèque d'un framework, expose les principes d'Angular, son historique et le compare à React, Vue et Svelte.
Portée : il contribue à l'objectif 1 et fournit le vocabulaire commun pour lire le reste du cours.

**Chapitre 02 : TypeScript.**
Résumé : il couvre les types de base, les interfaces, les unions et le narrowing, les génériques, `Record`, `Omit`, les *type guards* et les classes, avec des exercices dans le playground TypeScript.
Portée : il contribue à l'objectif 2 et donne les bases de typage nécessaires à tous les chapitres de code.

**Chapitre 03 : Les outils et la création du projet.**
Résumé : il présente les outils du poste, la CLI Angular et les ressources d'aide, dont le serveur MCP, puis fait créer et découvrir le projet Pokedev, avec les tests, le lint et le versionnement.
Portée : il contribue à l'objectif 3 et installe l'environnement de travail ainsi que le projet fil rouge.

**Chapitre 04 : Conception : découpage et user stories.**
Résumé : il explique comment découper une maquette en arbre de composants, définir les entrées et les sorties, rédiger des user stories et des critères d'acceptation en Gherkin.
Portée : il contribue à l'objectif 4 et prépare les décisions d'architecture et les tests des chapitres suivants.

**Chapitre 05 : Composants, templates et signaux.**
Résumé : il traite l'anatomie d'un composant, les liaisons de template, le control flow, `signal` et `computed`, `input()` et `output()`, la projection de contenu, et construit la liste des devs.
Portée : il contribue aux objectifs 5 et 13 en construisant les premiers composants et la liste des devs du projet Pokedev.

**Chapitre 06 : Services, injection de dépendances et HTTP.**
Résumé : il crée des services avec `@Service()`, utilise `inject()`, partage un état, charge des données avec `httpResource`, valide les réponses, écrit un intercepteur et un `InjectionToken`.
Portée : il contribue aux objectifs 6 et 13 en faisant charger les données du pokédex et en partageant l'équipe entre composants.

**Chapitre 07 : Directives et pipes.**
Résumé : il écrit une directive d'attribut, utilise `hostDirectives`, crée des pipes personnalisés, emploie les pipes intégrés et configure la locale française.
Portée : il contribue à l'objectif 7 en transformant l'affichage des cartes, avec des couleurs, des numéros, des libellés et des avatars.

**Chapitre 08 : Routing.**
Résumé : il déclare des routes avec chargement différé, navigation, paramètres, gardes, resolver, `linkedSignal` et `@defer`, et ajoute une page 404.
Portée : il contribue à l'objectif 8 en donnant à l'application plusieurs pages et des URL partageables.

**Chapitre 09 : État, persistance et architecture.**
Résumé : il guide le choix de l'emplacement de l'état, l'usage d'`effect`, la persistance défensive dans `localStorage`, l'architecture en couches et les fonctions pures.
Portée : il contribue aux objectifs 9 et 13 en conservant l'équipe et les devs créés après rechargement.

**Chapitre 10 : Formulaires avec Signal Forms.**
Résumé : il présente les Signal Forms avec `form()` et `[formField]`, la validation, la validation croisée, `debounce()`, `viewChild` et la garde de sortie.
Portée : il contribue à l'objectif 10 en ajoutant la recherche instantanée et le formulaire de création d'un dev.

**Chapitre 11 : Tests.**
Résumé : il couvre Vitest, les tests unitaires, les tests de services, les tests de requêtes HTTP et les tests de composants, la couverture et le plan de tests.
Portée : il contribue à l'objectif 11 en outillant la vérification du domaine, des services, des requêtes HTTP et des composants.

**Chapitre 12 : Sécurité, build et déploiement.**
Résumé : il traite du XSS et de la CSP, de la build de production, de l'hébergement d'une SPA, de la CI/CD vers GitHub Pages et de la lecture de code Angular historique.
Portée : il contribue à l'objectif 12 en mettant l'application en ligne et en documentant son déploiement.

**Chapitre 13 : Projet Time To (facultatif).**
Résumé : il propose un cahier des charges complet, avec user stories, règles métier et API Open-Meteo, ainsi que des jalons pour réaliser seul une application Angular de bout en bout.
Portée : il contribue à l'objectif 13 en servant de situation de réinvestissement des objectifs 2 à 12.

### TP noté

**TP noté : Caisse enregistreuse d'un food truck.**
Résumé : l'apprenant réalise l'application Angular d'une caisse enregistreuse à partir d'un serveur Java fourni et du sujet distribué dans le dépôt TP-Angular22.
Portée : il mobilise les objectifs 5 à 12 en faisant réaliser une application complète et sert d'évaluation certificative.

### Autres ressources

- Cours Angular, version v1.3.3 : https://github.com/DiginamicAcademy/Angular
- Boîte à outils Angular 22, douze fiches de synthèse et un mémo des commandes de la CLI : https://github.com/DiginamicAcademy/Angular22-toolbox
- Projet de démonstration angular22-zero, application de listes de tâches construite en douze étapes : https://github.com/DiginamicFormation/angular22-zero
- TP noté, caisse enregistreuse d'un food truck : https://github.com/DiginamicAcademy/TP-Angular22
- Documentation Angular : https://angular.dev
- Guide de migration : https://angular.dev/update-guide
- Guide de style : https://angular.dev/style-guide
- Playground TypeScript : https://www.typescriptlang.org/play
- Playground Angular : https://angular.dev/playground
- API Open-Meteo, utilisée par le projet Time To : https://open-meteo.com

## 11. Mise à jour

- Dernière mise à jour : 7 décembre 2026.
- Version du cours : v1.3.3.
- Référentiel RNCP consulté le 7 décembre 2026 : RNCP37674 (https://www.francecompetences.fr/recherche/rncp/37674/), RNCP37873 (https://www.francecompetences.fr/recherche/rncp/37873/).
