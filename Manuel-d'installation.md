# Installation du projet en local

Voici le manuel d'installation de notre projet de manière locale, c'est-à-dire qu'il n'est accessible uniquement par l'utilisateur ayant installé le projet sur sa machine.

## Etape 1 : Télécharger le projet

Afin de télécharger le projet, il faut se rendre sur le lien de notre <a href="https://github.com/nightcoding-ai/projet-dintegration">GitHub</a> et se situer dans la branche voulue afin de récupérer l'état du projet que l'on souhaite. La branche "main" est une version qui peut être déployée de manière complète et finie mais qui ne possède pas pour autant les dernières modification. Si l'on veut une version avancée mais en cours de développement, la branche "develop" sera celle que vous cherhez. 

Lorsque le choix est fait, vous pouvez appuyer sur le bouton "Code" et choisir le moyen de récupérer le projet. Soit vous pouvez télécharger le ".zip" du projet, soit "cloner" le projet grâce à la commande ```git clone https://github.com/nightcoding-ai/projet-dintegration``` dans le dossier de votre choix.

## Etape 2 : installation des prérequis

Il faut que votre ordinateur possède le gestionnaire de paquet "npm". Si non, vous pouvez l'installer depuis ce <a href="https://docs.npmjs.com/downloading-and-installing-node-js-and-npm">lien</a>. Cela va installer _NodeJS_ directement car il est intégré au gestionnaire.

Dès que cela fait, vous devrez faire deux étapes dans l'ordre de votre choix : 
- Vous situer dans le dossier ```projet-dintegration/frontend/``` et ensuite lancer la commande ```npm install``` dans le terminal afin d'installer et/ou de mettre à jour les "packages" du projet.
- Vous situer dans le dossier ```/projet-dintegration/backend/``` et ensuite lancer la commande ```npm install``` dans le terminal afin d'installer et/ou de mettre à jour les "packages" du projet.

Finalement, il vous faudra indiquer l'adresse de votre base de données _MongoDB_ dans le fichier ```/projet-dintegration/backend/.env``` à la ligne ```MONGODB_URL="Adresse de votre DB"```.

## Etape 3 : lancement du projet

Dans cette étape, il vous suffira de vous déplacer dans les dossier ```/projet-dintegration/frontend/``` et ```/projet-dintegration/backend/``` et de lancer la commande ```npm start``` dans chacun des dossiers. Cela va, d'une part lancer la partie "frontend" (partie client), et d'autre part lancer la partie "backend" (partie serveur).

Et voilà !