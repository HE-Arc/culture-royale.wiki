# Manuel du Développeur

## Table des Matières

1. [Introduction](#introduction)
2. [Architecture du Projet](#architecture-du-projet)
3. [Contrôleurs](#contrôleurs)
   - [QuizController](#quizcontroller)
   - [LobbyController](#lobbycontroller)
   - [PlayerController](#playercontroller)
   - [QuestionController](#questioncontroller)
   - [ScoreController](#scorecontroller)
4. [Script Front-End (`quiz.js`)](#script-front-end-quizjs)
5. [Conventions de Codage](#conventions-de-codage)
6. [Déploiement et Maintenance](#déploiement-et-maintenance)

## Introduction

Ce manuel est destiné aux développeurs travaillant sur Culture Royale, un jeu de quiz en ligne interactif. Il vise à fournir une vue d'ensemble des composants clés du projet, en se concentrant sur les contrôleurs et le script front-end `quiz.js`.

## Architecture du Projet

Le projet est structuré selon le modèle MVC (Modèle-Vue-Contrôleur), typique des applications Laravel. Les composants principaux sont:

- **Modèles**: Représentent la couche d'accès aux données.
- **Vues**: Fournissent l'interface utilisateur.
- **Contrôleurs**: Gèrent la logique métier.

## Contrôleurs

### QuizController

`QuizController` gère la logique du jeu de quiz.

#### Méthodes Clés

- `index()`: Affiche la page initiale du quiz, et renvoie une question au hasard.
- `submitAnswer(Request $request)`: Traite les réponses soumises et sélectionne la question suivante.
- `end(Request $request)`: Gère la fin du quiz et affiche les résultats.
- `submitAnswer(Request $request)`: validation de la réponse (avec un split, tout en lowercase). S'occupe aussi de chercher la prochaine question.

##

### LobbyController

`LobbyController` s'occupe de la gestion des lobbies de joueurs.

#### Méthodes Clés

- `store(Request $request)`: Crée un nouveau lobby ou rejoint un lobby existant.
- `waiting(int $id)`: Affiche la page d'attente du lobby.$
- `join(Request $request)`: Permet de rejoindre un lobby existant (store a en quelque sorte repris cette fonctionnalité, consultez les commentaires de code pour plus de details).

##

### PlayerController

`PlayerController` est responsable de la gestion des joueurs.

#### Méthodes Clés

- `create()`: Affiche le formulaire de création d'un joueur.

##

### QuestionController

`QuestionController` est responsable de la gestion des questions.

#### Méthodes Clés

- `store(Request $request)`: Permet de créer une question, si la requête contient tout les champs obligatoires.
- `show(int $id), destroy(int $id), edit(int $id), update(Request $request, $id)`: Fonctions CRUD.

##

### ScoreController

`ScoreController` est responsable de l'affichage et du stockage des scores.

#### Méthodes Clés

- `store(Request $request)`: permet de stocker le score d'un joueur.
- `index()`: Recupère les 100 meilleurs scores pour l'affichage du top mondial.

##

## Script Front-End (`quiz.js`)

Le fichier `quiz.js` est le script principal du front-end pour le jeu de quiz. Il gère la logique du côté client, y compris l'interaction utilisateur et la mise à jour dynamique de l'interface. L'envoi de la réponse au serveur est effectuée avec une requete AJAX (axios), ou l'on envoie la réponse, et on attend le retour du serveur pour la valider.

### Fonctionnalités Clés

- **Gestion des Réponses**: Envoie les réponses au serveur et traite les réponses retournées. (fonction `submitAnswer`)
- **Chronomètre**: Gère le compte à rebours pour chaque question. (fonction `startCountdown` et `resetTimer`)
- **Mise à jour des Scores**: Affiche et met à jour le score du joueur.

## Conventions de Codage

- Utilisez des noms de variables et de fonctions clairs et descriptifs.
- Idealement camelCase.
