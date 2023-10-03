# Spécifications détaillées

## Objectifs Primaires

### Routine question-réponse (libre, QCM)

L'utilisateur est confronté à une série de questions qu'il doit répondre. Ces questions peuvent être sous forme de réponse libre ou de questions à choix multiples (QCM). Cette routine est le cœur du jeu, fournissant l'interaction principale pour l'utilisateur.

### Classement mondial

Une fois que l'utilisateur a terminé le quiz, son score est comparé à celui des autres joueurs du monde entier. Un classement mondial est affiché, permettant aux joueurs de voir où ils se situent par rapport aux autres en termes de connaissances générales.

###  Gestion d'utilisateurs anonymes

Pour faciliter l'accès au jeu et encourager la participation, les utilisateurs peuvent jouer sans avoir à créer un compte. Toutefois, ces joueurs anonymes devraient avoir des limitations pour garantir la sécurité et la qualité du jeu.

###  Attribution du score (% questions réussies)

Le score d'un utilisateur est basé sur le pourcentage de questions auxquelles il a correctement répondu. Par exemple, si un utilisateur répond correctement à 8 questions sur 10, son score serait de 80%.

###  Contenu renseigné par la communauté

Les utilisateurs ont la possibilité de soumettre leurs propres questions pour enrichir la base de données du jeu. Cela encourage l'engagement de la communauté et assure un flux constant de nouvelles questions.

## Objectifs Secondaires

###  Mécanique multi-joueur avec format Battle Royale (nécessite web socket)

Au-delà du jeu solo, une mécanique multijoueur peut être introduite, où les joueurs peuvent concourir en temps réel les uns contre les autres dans un format "Battle Royale". Cela nécessiterait l'utilisation de websockets pour gérer les communications en temps réel.

###  Système de vie

Dans le mode Battle Royale, chaque joueur débute avec un certain nombre de vies. Une vie est perdue pour chaque mauvaise réponse. Les joueurs sont éliminés lorsqu'ils n'ont plus de vies, et le dernier joueur restant est le gagnant.

###  Vérification de réponse avancées

Pour des questions plus complexes, des mécanismes de vérification avancés peuvent être nécessaires. Cela pourrait inclure des réponses sous forme de glisser-déposer, des zones interactives ou d'autres formats non traditionnels.

###  Modération pour contenu communauté

Avec la capacité pour la communauté de soumettre du contenu, un système de modération est essentiel pour s'assurer que le contenu est approprié, exact, et de qualité. Les modérateurs peuvent examiner, approuver, modifier ou refuser les soumissions.