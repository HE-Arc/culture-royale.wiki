# Manuel du Développeur

## Table des Matières

1. [Introduction](#introduction)
2. [Architecture du Projet](#architecture-du-projet)
3. [Contrôleurs](#contrôleurs)
   - [QuizController](#quizcontroller)
   - [LobbyController](#lobbycontroller)
   - [PlayerController](#playercontroller)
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

- `index()`: Affiche la page initiale du quiz.
- `submitAnswer(Request $request)`: Traite les réponses soumises et sélectionne la question suivante.
- `end(Request $request)`: Gère la fin du quiz et affiche les résultats.

### LobbyController

`LobbyController` s'occupe de la gestion des lobbies de joueurs.

#### Méthodes Clés

- `store(Request $request)`: Crée un nouveau lobby ou rejoint un lobby existant.
- `waiting(int $id)`: Affiche la page d'attente du lobby.

### PlayerController

`PlayerController` est responsable de la gestion des joueurs.

#### Méthodes Clés

- `create()`: Affiche le formulaire de création d'un joueur.
- `store(Request $request)`: Enregistre un nouveau joueur.

## Script Front-End (`quiz.js`)

Le fichier `quiz.js` est le script principal du front-end pour le jeu de quiz. Il gère la logique du côté client, y compris l'interaction utilisateur et la mise à jour dynamique de l'interface.

### Fonctionnalités Clés

- **Initialisation du Quiz**: Démarre le quiz et affiche la première question.
- **Gestion des Réponses**: Envoie les réponses au serveur et traite les réponses retournées.
- **Chronomètre**: Gère le compte à rebours pour chaque question.
- **Mise à jour des Scores**: Affiche et met à jour le score du joueur.

## Conventions de Codage

- Utilisez des noms de variables et de fonctions clairs et descriptifs.
- Idealement camelCase.
