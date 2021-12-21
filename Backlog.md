# Liste et description des différents types d'utilisateurs
- Utilisateur connecté : client ou commerçant possédant un compte et étant connecté à notre base de données.
- Utilisateur non-connecté : visiteur ne possédant pas de compte dans notre base de données ou déconnecté.
- Commerçant : utilisateur commerçant identifié en tant que vendeur et disposant d'options différentes de celles d'un utilisateur connecté.

# Liste ordonnées de toutes les User Stories
## US 1 : Liste des produits
En tant qu'utilisateur non connecté ou connecté je souhaite avoir accès à la liste des produits proposés sur le site.

### User Story 1.4 : bannière de notification
En tant que client connecté, je souhaite avoir une notification qui me confirme l'ajout de l'article dans mon panier.

Lorsque l'article sera ajouté avec succès, une petite banderole verte apparaitra en haut à droite de l'écran pour indiquer que l'article a été ajouté.

### Durée estimée :4h
Cette fonction est utilisée afin d'afficher une liste des produits disponibles sur le marché du site et donc "faire son marché".

## US 2 : Le panier utilisateur

En tant qu'utilisateur connecté, je souhaite avoir un panier pour y mettre mes achats afin de sélectionner les produits que je souhaite payer.

<u>Critères d'acceptation :</u>

- Le panier affiche les articles avec leur photo, nom et prix

- L'icone de panier indiquera le nombre d'articles en suspens

- Le panier permet de cocher les articles que l'on désire payer/retirer

- Le panier indique le temps restant avant péremption/date de fin de chaque produit

Afin de réaliser correctement cette User Story, elle sera divisée en plusieurs parties triées par ordre d'importance.
Les US suivantes sont écrites en supposant que l'ajout d'articles au panier est fonctionnel (afficher les noms, prix et photos).

### Durée estimée : 6h

### User Story 2.1 : nombre d'articles dans le panier
En tant qu'utilisateur, je souhaite avoir un icone de panier avec le nombre d'articles ajoutés afin de surveiller mes achats.

Le client connecté disposant d'un panier vide ou rempli pourra voir d'un simple coup d'oeil la taille de son panier. Il s'agira d'un icone de caddy, avec une pastille ronde composée d'une police blanche et un fond rouge pour afficher le nombre d'articles.

![Maquette panier avec pastille](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/US%206/panier.png)

### Durée estimée : une journée

### User Story 2.2 : sélectionner les articles
En tant que client, je souhaite sélectionner les articles que je désire acheter ou retirer de mon panier afin de modifier facilement mes achats.

Lorsque le client ira dans l'onglet panier, il verra une liste des articles ajoutés et il aura la possibilité de les cocher avec une case à gauche de leur description. Une fois le ou les article(s) sélectionné(s), 2 boutons seront disponibles : Supprimer du panier / Payer maintenant.
Par défaut, s'il ne sélectionne rien, un bouton "Passer au paiement du panier" sera affiché et il comptabilisera la totalité du panier.

![Maquette Paiement panier](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/US%206/panier_paiement.png)

### Durée estimée : 12 heures

### User Story 2.3 : date de fin du produit
En tant que client désirant acheter un produit en fin de vie, je souhaite connaitre le temps restant avant qu'il ne soit périmé.

Une indication du temps restant avant la date de fin fournie par le vendeur sera affichée à droite du produit avec une police rouge pour attirer l'attention.
![Maquette péremption](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/US%206/article.png)

### Durée estimée : 4h

## US 3 : Inscription
En tant qu'utilisateur non connecté, je souhaite m'inscrire sur le site.

Le but de cette US est d'inscrire toutes les données d'un nouvel utilisateur dans la base de données afin qu'il soit reconnu dans la phase de connexion et ainsi lier d'autres informations à cette même personne.

## US 4 : Connexion
En tant qu'utilisateur non connecté, je souhaite me connecter à mon compte utilisateur sur le site.

L'utilisateur doit s'authentifier avec les informations données à l'inscription afin d'informer et de vérifier que l'utilisateur soit bien lui et d'accéder aux fonctionnalités du site réservés aux utilisateurs connectés.

## US 5 : Paiement en ligne

En tant qu'utilisateur, je souhaite avoir la possibilité de payer en ligne mon panier via les moyens connus de paiement comme Bancontact, Paypal, Google pay.

Cette User Story sera considérée comme terminée et validée lorsque l'utilisateur pourra payer en ligne sans problème et lorsqu'il reçoit un email après la validation du paiement de sa commande.

Au niveau des tâches technique il y a :

- L'implémentation du service de paiement.
- L'implémentation du service de mail

C'est pour cela que nous pouvons diviser cette US en plusieurs US qui permettra d'alleger le travail de cette grosse US :

### US 5.1 : Le paiement

En tant qu'utilisateur, je souhaite avoir la possibilité de payer en ligne via les services de paiement en ligne actuels et courants.

Dans ces services, il y a la possibilité de payer avec Bancontact / Mastercard qui sera sous forme de formulaire à envoyer, dans ce formulaire se trouvera les données de la carte bancaire, le nom de l'acheteur et le code CVV optionnel.

Il y a également le souhait de pouvoir payer avec les moyens de paiement modernes qui sont Google Pay ou Apple pay, et Paypal. Cela sous fera sous forme du service même avec adresse mail et mot de passe du compte soit Google, soit Apple, soit Paypal. L'utilisateur souhaite également pouvoir sauvegarder ces données de paiement afin de ne pas les réintroduire.

Et enfin, l'utilisateur souhaite avoir la possibilité de choisir le paiement sur place dans les options de paiement afin de ne pas devoir introduire ces données bancaires en cas de doutes ou de craintes des paiements en ligne.


Cette US sera validée lorsque le service de paiement fonctionnera sans bug ou problème pour l'utilisateur et le marchand qui recevra sa part.

### Maquette provisoire
![Maquette paiement](https://github.com/nightcoding-ai/projet-dintegration/blob/745259107fcac75ec5c547d3910079cb3cc4cfe6/Maquette%20Wiki/Screenshot%202021-09-30%20at%2010.45.13%20AM.png)
### US 5.2 : Le service de mail

En tant qu'utilisateur, je souhaite recevoir un mail récapitulant le montant de ma commande et le contenu de ma commande à la suite de mon paiement en ligne.

Nous devons donc, en terme de tâches techniques, implémenter un service de mail automatique qui enverra un mail à chaque confirmation de paiement d'un client. Créer le template, le corps du mail qui sera complété automatiquement avec les informations de la commande du client ainsi que les données du client afin de lui soumettre une facture de qualité et de qui respecte le côté légal du marchand.

Cette US sera validée lorsque un mail sera envoyé automatiquement et de manière complété après le paiement de la commande par le client.

<u>Tâches techniques :</u>

- Formulaire de carte Bancontact qui sera transmis vers les banques pour effectuer la transaction.
- Connexion vers le compte Apple ou Google Pay ou Paypal qui fera le paiement de la commande
- Création du service de mail
- Création du template de mail
- Complétion automatique du mail
- Envoie du mail après paiement
- Envoie du mail de recap de commande
- Page de paiement

<u>Les cas d'erreurs qui feront parti des tests sont :</u>

- Le paiement en ligne échoue mais le mail de confirmation s'envoie tout de même
- Le paiement en ligne échoue tout court
- Le paiement en ligne réussi mais le mail de confirmation ne s'envoie pas
- Le paiement en ligne réussi, le mail s'envoie mais celui-ci est erroné ou incomplet

### Temps de réalisation
La durée estimée est de 15h ne connaissant pas l'implémentation du service mail


## US 6 : Ajout des points clients

En tant qu'utilisateur, je souhaite que lors de la fin d'un paiement d'une commande, recevoir un quantité de points afin de les utiliser dans la boutique de Bangoo.

### Terminée lorsque : 

Les points sont ajoutés au compte de l'utilisateur lorsque le paiement de sa commande a été fait et que la commande est terminée, que le nombre de de points est calculés suivant cette règle : Prix total / 100 * 6 = Nombre de points à attribuer.

### Tâches : 

Backend :
 
-Création du modèle pour les différents offres.

-Création des méthodes sur les OFFRES (Create, Delete, Put, Read).

-Création des routes pour utiliser les méthodes.

Frontend : 

-Affichage du nombre de Points lors de la commande.

-Notification pour afficher le nombre de points ajoutés au compte.

-Ajout des points sur le compte de l'utilisateur.

### Durée : 

-Implémentation : 10 heures

-Testing : 2 heures


### Critères d'acceptation / de validation : 

Backend : 

-Les routes marchent correctement.

-les méthodes demandant un rôle spécifique, respecte cette distinction.

-Les tests ont été faits.

-les points ne peuvent pas être ajoutés si le paiement est refusé.


Frontend : 

-La notification est affichée correctement.

-Les points sont calculés en respectant la règle et sont affichés à la fin de la commande et de nouveau avec la notification.

-Les points sont affichés sur la page de la boutique.

### Maquettes 

![Maquette boutique affichage des points](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/bangoo_boutique_points.png)
![Maquette calcul des points](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/bangoo_panier_points.png)
![Maquette notifications](hthttps://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/bangoo_panier_notification.png)



## US 7 : Boutique des points clients

En tant qu'utilisateur connecté, je souhaite dépenser mes points clients afin d'être récompensé par mes achats sur le site. 

### Description
Un onglet boutique sera disponible et permettra d'échanger ses points contre un code promo applicable sur un ou plusieurs produits.

## US 8 : Historique de commande

En tant qu'utilisateur, je souhaite avoir accès mon historique de toutes les commandes que j'ai passé auparavant.

### Durée : 10h

### Description
L'utilisateur doit être inscrit et connecté afin d'utiliser cette fonctionnalité, nous sommes dans ce cas pour cette US. La partie historique se présentera sous forme de liste avec comme en-tête de chaque commande le numéro des commande. L'utilisateur aura la possibilité de cliquer sur le bouton 'Détail' afin d'avoir accès aux informations complètes de la commande. Il pourra dérouler la liste afin de voir la suite des commandes antérieurs. L'utilisateur aura accès à un bouton retour pour revenir à l'accueil.

### Critères d'acceptation
- Les informations doivent être conformes à la commande
- La colorimétrie décrite doit être respecté
- L'historique doit s'afficher de façon clair et précise

![Maquette historique des commandes](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/US8/Historique.png)

### US 8.1 : Détail dans l'historique
En tant qu'utilisateur, je souhaite avoir accès au détail de toutes mes commandes.

Une fois que vous arrivez dans l'onglet historique de commande, vous avez la possibilité d'accéder aux détails de chaque commande. Les informations qui y figureront sont :
- Le numéro de commande
- Les produits achetés
- La date de la commande
- Le mode de paiement
- Le total

![Maquette historique des commandes](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/US8/Détail.png)

### US 8.2 : Pas d'historique
En tant qu'utilisateur, j'aimerai avoir accès à l'historique malgré que je n'ai pas encore fait de commande.

Dans ce cas là il ne figure pas de liste des commandes, il y a un un affichage où il est écrit 'Aucunes commandes passées'. L'utilisateur aura accès à un bouton retour pour revenir à l'accueil.

![Maquette historique des commandes](https://github.com/nightcoding-ai/projet-dintegration/blob/develop/Maquette%20Wiki/US8/Pas%20d'historique.png)

## US 9 : Ajout d'un nouveau produit

En tant que commerçant, je souhaites enregistrer les données relatives au produit dans la base de données
### Description
Le commerçant a la possibilité d'enregistrer un nouveau produit pour son commerce en y ajoutant différentes données (nom du produit, date de péremption, image, prix). Cette US consiste à récupérer ces données entrées dans les différents champs du formulaire et de les envoyer dans la base de données. Cette opération à pour but de le publier la proposition du produit à tous les clients potentiels du produit afin qu'ils puissent en commander. J'estime que cette US a un poids de 15 heures au total en comprenant toutes les sous-tâches.

### Prérequis
- L'utilisateur doit être connecté à son compte commerçant

### Critères d'acceptation
- S'il y a une erreur lié à un manque ou un certains problèmes, un message d'erreur doit s'afficher pour le signaler
- Dès que les données sont enregistrées, l'utilisateur doit savoir que c'est fait et être redirigé vers sa liste de produits

### Scénarios
#### Scénario : Réussite du processus
L'utilisateur commerçant et connecté à son compte et rempli tous les champs afin d'ajouter un produit. Il envoie les données et le serveur les remplis correctement dans la base de données. Un message indiquant la réussite du processus s'affiche en vert sur l'écran afin que le commerçant soit au courant de la réussite et la pop-up disparaît afin de retrouver la liste des produits du commerçant.

#### Scénario : Echec du processus #1
L'utilisateur n'est pas connecté. Il ne peut pas accéder à sa page de produits donc doit se connecter afin d'y accéder.

#### Scénario : Echec du processus #2
Le commerçant est connecté et rentre certaines données dans les champs afin d'ajouter un produit à la DB mais il manque un champ n'étant pas rempli. Dans ce cas, un message d'erreur est affiché afin d'avertir du problème rencontré (ici manque d'information).

#### Scénario : Echec du processus #3
Le commerçant est connecté et rentre toutes les données nécessaires dans les champs afin d'ajouter un produit à la DB. Il envoie les données mais le serveur ayant un soucis quelconque ne prend pas en compte la requête et donc un échec de la requête est envoyé au commerçant afin de lui signaler que la requête n'a pas pu être traitée.

### Début et fin
L'utilisateur entre sur l'interface d'ajout de produit et entre les données relative au produit souhaité. Lorsque cela fait, il appuie sur le bouton d'envoie afin d'ajouter les données dans la base de données. Enfin, dès que les données sont envoyées, un message signalant la réussite de l'ajout est affiché sur l'écran et l'utilisateur est redirigé vers la page contenant la liste des produits du commerce de l'utilisateur.

### Maquettes
Version web
![Web](https://cdn.discordapp.com/attachments/888019915175497809/893058754403242004/Schema_PC.png)
Version mobile
![Mobile](https://cdn.discordapp.com/attachments/888019915175497809/893058748426379265/Schema_GSM.png)

### US 9.1 : Ajout des données dans les champs
En tant que commerçant, je souhaites pouvoir ajouter les informations écrites nécessaire à l'inscription du produit.

Les champs écrits disponibles doivent correspondre au nom du produit, sa date de péremption et son prix.

### US 9.2 : En tant que commerçant, je souhaites pouvoir être dirigé vers la caméra du téléphone afin de prendre une photographie du produit
Un bouton sur le programme mobile doit exister afin de rediriger l'utilisateur vers la caméra du téléphone de l'utilisateur afin de pouvoir prendre la photo voulue à mettre en valeur pour le produit.

### US 9.3 : En tant que commerçant, je souhaites récupérer l'image prise en photo dans la US 9.2 afin de remplir le champ nécessaire à l'envoie des données.
Dès que la photographie prise est bonne, le programme doit rediriger l'utilisateur vers la page de création précédente avec les données déjà enregistrées précédemment. Durant la redirection, le programme doit récupérer l'image afin de l'enregistrer dans le modules stockant l'image.

### US 9.4 : En tant que commerçant, je souhaites pouvoir récupérer un fichier image afin de le compter comme l'image de présentation du produit
L'objectif de cette US est d'avoir un bouton permettant la recherche d'une image dans les fichiers de l'appareil (ordinateur ou téléphone) afin de retrouver l'image voulue pour présenter le produit.

### US 9.5 : En tant que commerçant, je souhaites pouvoir envoyer les données des champs du formulaire afin de les enregistrer dans la base de données
Un bouton sur lequel appuyer est présent sur la page d'ajout d'un produit afin de sélectionner les données des champs et les envoyer au format adéquat de la base de données afin qu'elle les reçoivent correctement.

## US 10 : Déconnexion
En tant qu'utilisateur connecté, je souhaite me déconnecter de mon compte utilisateur.

L'utilisateur connecté doit pouvoir se déconnecter du site afin d'empêcher les personnes malveillantes d'entrer en possession d'informations lui concernant. Cette fonctionnalité est aussi utile afin de fermer la session de l'utilisateur.

## US 11 : Lecteur de codes barres

## US 12 : Application téléphone 
En tant qu'utilisateur, je souhaite pouvoir accéder facilement et partout à mon compte Bangoo afin d'acheter des produits en déplacement.

### Description
L'application React Native permettra de télécharger l'application sur un store mobile (Google Play Store ou App Store) pour optimiser l'affichage et l'utilisation du site par rapport à sa version web.

## US 13 : CGU

En tant qu'utilisateur, je souhaiterais avoir des Conditions Générales d'Utilisation afin de savoir ce que le site prends de mes données et de connaitre mes droits sur le site et l'application.

En tant que client, je souhaiterais avoir des Conditions Générales d'Utilisation afin de me protéger en cas de non conciliation avec un utilisateur.

Durée estimée : 2h
Durée de réalisation : 1h57


# Lien Trello des User Stories

[Lien](https://trello.com/c/h1geF76H/70-us-07-paiement-en-ligne)


