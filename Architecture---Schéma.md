# Explication de la construction du projet

<details>

Le projet est scindé en 2 parties : Backend et frontend. 
La partie backend regroupe les différents fichiers faits pour la construction/ modification des données nécessaires à l'application.
La partie frontend regroupe l'ensemble des fichiers pour le visuel du site web.

Le projet en lui même utilise 4 technologies différentes:
-MongoDB : comme base de données non relationnelle.
-Express : framework  de NodeJS pour démarrer un serveur de développement facilement.
-React : framework frontend de Javascript pour construire le visuel du site web. (Accompagné de Bootstrap pour le style)
-NodeJS : Environnement de développement avec une bibliothèque riche de module et librairies.

</details>

# Les bonnes pratiques

<details>

Comme appris lors de notre projet de bloc 2, nous utilisons les mêmes outils de gestions du temps et des tâches : 

-Clockify : Gestion du temps, permet de visualiser les toutes les parties sur lesquelles les membres du groupe ont travaillé. 

-Trello : Gestion des tâches, choisir les quelles sont prioritaires dans le temps.

-GitHub : Plateforme de partage du code.

Au niveau du code, les noms des fonctions, fichiers respectent les bonnes pratiques du développement.

</details>

# Structure du Backend

<details>

La base de données est une base de données "no sql" c'est-à-dire qu'elle ne repose pas sur des tables et des liaisons de tables. Elle se repose sur le principe de documents JSON, une table est appelée collection et un élément de la table est un document.


</details>



# Structure et conception de la base de données

<details>


[[https://github.com/nightcoding-ai/projet-dintegration/blob/develop/database/bangoo_db_final.png]]

## La conception

Divisée en 3 collections, la collection products est utilisé pour l'affichage des produits proposés et aussi pour les mettre dans le panier de l'utilisateur décrite comme "command", ainsi une liste des produits et commandes seront directement liés à l'utilisateur.

</details>

# Présentation de l'API

<details>

L'API (Application Programming Interface) de notre projet va nous permettre de mettre en place une liaison entre notre base de données et la partie apparente du client ("_front-end_").

Nous avons donc besoin d'une liaison via une route définie dans les fichiers de configuration du "_backend_". Chaque route possède un nom unique afin de mener une ou plusieurs actions, c'est-à-dire que sur une même route possède (pas nécessairement) plusieurs requête différentes (GET, POST, PUT et/ou DELETE). Une fois la route appelé via la partie client, la requête choisie est réalisée sur la base de données.

</details>

# Fonctionnement intéressant au sein du projet

<details>
Projet en connexion directe avec un client réel, ici Carrefour. Le projet pourra être utilisé directement par la société.
</details>
