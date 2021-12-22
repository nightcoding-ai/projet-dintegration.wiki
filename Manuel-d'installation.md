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

# Installation du projet sur un hébergeur Heroku

## Etape 1 : Prérequis

Pour que l'installation puisse se faire, il nous faut quelques prérequis : 
- Tout d'abord il faut que le projet soit posté sur GitHub.
- Deuxièmement, le backend doit se situer dans le dossier courant (```/mondossier/```) du projet tandis que le frontend doit être enfant de ce dossier (```/mondossier/frontend```).
- Ajouté à cela, votre fichier ```package.json``` (dans le dossier courant) doit contenir les lignes suivantes : 
```
"scripts": { 
"heroku-prebuild": "npm install",
"heroku-postbuild": "cd frontend && npm install && npm run build" }
```
et votre ```server.js``` doit contenir les lignes : 
```
const path = require('path')
app.use(express.static(path.resolve(__dirname, "./frontend/build")));
```
- Ensuite, il faut se connecter à l'application Heroku avec un compte que vous aurez créé.
- Il faut créer une application dans votre ```Dashboard``` Heroku.
- Finalement, vous devez connecter votre compte GitHub avec votre application Heroku au chemin ```Dashboard>monApplication>Deploy>Deployement method```.

## Etape 2 : Installation

Pour installer ce projet, il faut référencer le nom de votre projet dans la recherche dans vos "repository" GitHub afin de lier les deux projets. Par la suite vous pouvez décider d'appliquer un déploiement automatique d'une branche en particulier. Et finalement, vous pouvez lancer le déploiement via le bouton ```Deploy Branch```.

## Etape 3 : Logs

Le débogage est indispensable pour l'installation d'un projet donc pour accéder à ceux-ci, voici les chemins à savoir : 
- Dans l'onglet ```Overview``` de votre projet Heroku, vous pouvez voir vos ```Latest activity``` (dernière activité en français) vous permettant de voir les derniers déploiements qui ont été réalisé sur votre projet. Grâce à cela, vous pouvez accéder aux logs du déploiement que vous souhaitez.
- Sur le bouton ```More```, vous pouvez appuyer sur l'onglet ```View logs``` qui vous permettra d'accéder au logs généraux de la machine de votre projet.

Maintenant vous savez tous sur l'installation d'un projet avec l'hébergeur Heroku.