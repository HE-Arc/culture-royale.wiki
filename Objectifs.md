# Cahier de charges

## Contexte

Objectif du Projet :

L'objectif est de concevoir un jeu de quiz de culture générale ayant un aspect compétitif. L'utilisateur est invité à répondre à une série de questions afin de déterminer son score. Ce score est ensuite positionné dans un classement mondial, permettant de déterminer le niveau de culture générale de l'utilisateur à l'échelle mondiale.

Mode Multijoueur :

Idéalement, nous envisageons d'implémenter un aspect multijoueur avec un format "Battle Royale". En bref, les joueurs créent des lobbies et participent au quiz simultanément. La durée de vie des joueurs dans le jeu est déterminée par un système de vies. Une vie est perdue à chaque mauvaise réponse. Le dernier survivant est couronné "Culture King".

Types de Questions :

Initialement, les questions seront à réponse libre ou à choix multiples. À terme, nous souhaitons introduire des types de questions plus complexes, comme par exemple placer des éléments sur une carte.

## Objectifs Primaires
- Gestion code QR.
- Vérification & traitement des mesures.
- Communication & collecte dans la DB.
- Authentification & gestion compte utilisateur.

## Objectifs Secondaires
- Calcul & affichage de statistiques sur la ronde effectuée.
- Suggestion de la dernière valeur mesurée & Mini-grid affichant les 3 dernières valeurs saisies.
- Authentification biométrique pour empecher l'utilisation de l'application par un membre non-autorisé.