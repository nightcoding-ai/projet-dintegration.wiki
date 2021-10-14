# Choix et explications des technologies 

## Backend

![logo Node](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Node.js_logo.svg/langfr-440px-Node.js_logo.svg.png)
## Utilisation de Node.js 
> Source : https://fr.wikipedia.org/wiki/Node.js

Node.js est une plateforme logicielle libre en JavaScript, orientée vers les applications réseau événementielles hautement concurrentes qui doivent pouvoir monter en charge.

Elle utilise la machine virtuelle V8, la librairie libuv pour sa boucle d'évènements, et implémente sous licence MIT les spécifications CommonJS.

Parmi les modules natifs de Node.js, on retrouve http qui permet le développement de serveur HTTP. Il est donc possible de se passer de serveurs web tels que Nginx ou Apache lors du déploiement de sites et d'applications web développés avec Node.js.

Concrètement, Node.js est un environnement bas niveau permettant l’exécution de JavaScript côté serveur.

Node.js est utilisé notamment comme plateforme de serveur Web, elle est utilisée par Groupon, Vivaldi, SAP, LinkedIn, Microsoft, Yahoo!, Walmart, Rakuten, Sage et PayPal.

## Premières impressions 
Durant le cours de développement informatique, nous avons pu assister à plusieurs WorkShop durant les premières semaines de cours. Ces WorkShop nous ont servi pour découvrir rapidement les différents langages qui s'ouvraient à nous pour la réalisation de notre projet. 
Lors de ces séances, nous avons tous été attiré par Node.js qui tourne sous Javascript. C'est pour ce critère principale que nous avons choisi ce langage, ayant travaillé et réalisé des projets dans ce langage, nous somme habitués et nous trouvions que de travailler sur un langage connu de tous serait plus facile pour nous d'apprendre un langage qui l'utilise.

### Avantages
Les avantages de Node.js sont nombreux et font un contre poids par rapports au désavantages qui ne sont pas tant des désavantages pour nous, c'est grâce à ça que nous avons choisis Node.js. 

- La communauté Node.js semble très présente, ce qui implique que les informations seraient bien plus facile et rapide à trouver. C'est un des éléments principaux que nous recherchons en tant qu'étudiants, car la découverte et la manière d'apprentissage sont très importantes dans le développement.

- La communauté Node.js semble très présente, ce qui implique que les informations seraient bien plus facile et rapide à trouver. C'est un des éléments principaux que nous recherchons en tant qu'étudiants, car la découverte et la manière d'apprentissage sont très importantes dans le développement.

- Node.js est également utilisé par un grand nombre de noms connus (tels que Netflix, Trello ou encore Paypal). Cela nous semble donc plus intéressant de nous familiariser avec ce dernier qu'avec d'autres application de back-end car à première vue, un back-end bien plus répandu sous-entend un gage de qualité, et ces grandes marques nous prouvent que de grands projets peuvent largement être basé sur un back-end Node.js.

- Node.js est également très stable dans le sens où les créateurs ne souhaitent pas faire de conséquentes mises à jour qui "casseraient" les codes déjà créé ou changeraient trop les habitudes des développeurs.

### Inconvénients

- Node.js est réputé assez difficile. En effet, la simplicité n'est pas le fort de ce back-end, et cela peut rapidement se faire ressentir si on ne s'informe pas profondément sur ce qu'on compte utiliser comme package.

- Il est assez difficile d'être rapide lorsqu'on code en Node.js. En effet, beaucoup de développeurs affirment trouver ce langage assez lent contrairement à d'autre langages pour avoir le même résultat, souvent comparé à PHP.

***

![logo MongoDB](https://upload.wikimedia.org/wikipedia/fr/thumb/4/45/MongoDB-Logo.svg/langfr-440px-MongoDB-Logo.svg.png)

## Utilisation de MongoDB

> Source : https://fr.wikipedia.org/wiki/MongoDB

MongoDB (de l'anglais humongous qui peut être traduit par « énorme ») est un système de gestion de base de données orienté documents, répartissable sur un nombre quelconque d'ordinateurs et ne nécessitant pas de schéma prédéfini des données. Il est écrit en C++. Le serveur et les outils sont distribués sous licence SSPL, les pilotes sous licence Apache et la documentation sous licence Creative Commons. Il fait partie de la mouvance NoSQL.

## Premières impressions 
Les premières impressions qu'on a eu au sujet de MongoDB étaient très bonnes. Nous trouvons que l'interface est simple et clair et que le langage NoSQL utilisé ne s'éloigne pas trop voire de ce qu'on connaissait et suffit juste d'apprendre les différences entre le NoSQL et le SQL.

### Avantages
Les avantages de MongoDB sont très nombreux, ce qui nous a aidé à le choisir pour notre base de données. Premièrement, et ce que ce nous avons essayé de suivre pour toutes les technologies de notre projet, il est gratuit et Open Source. Ensuite il y un accès simple aux données, saisies et récupération. Le langage NoSQL ne s'éloigne pas trop de ce que nous avons appris, ce qui est un plus de rapidité dans la prise en main de l'outil. Il est également compatible avec d'autres systèmes de gestion et les données sont redistribuées sur un cluster donc une plus grande rapidité des données. 
### Inconvénients
Malheureusement MongoDB connait quelques défauts, inconvénients qui feraient fuir n'importe qui. Ces inconvénients sont les suivants : 

- Consommation de mémoire interne et baisse de performances des applications.

- Insécurité des données.

-  Processus compliqué à interpréter dans d'autres langages de requête.

## Les autres systèmes de base de données

|         | Différences                                                                                            | Avantages                                                                                                                                                                                                                                                                | Inconvénients                                                                                                                                                                     |
|---------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MySQL   | - Système de gestion le plus populaire<br>- Pilier des logiciels LAMP<br>- Fonctionne sous tout les OS | - Édition communautaire gratuite de MySQL parfaite pour apprendre et commencer une petite entreprise<br>- Syntaxe simple et complexité faible, le style et la structure sont clairs.<br>- Compatible avec le Cloud                                                       | - Pas d'évolutions rapides et définies<br>- Sous license Oracle, donc pas totalement Open Source<br>- Les normes strictes de SQL peuvent être un frein                            |
| MariaDB | - Similaire à MySQL mais totalement Open Source                                                        | - Sécurité et fonctionnalité de sécurité comme Kerberos<br>- Beaucoup d'outils et de nouveaux outils pour faciliter l'utilisation<br>- Très performant                                                                                                                   | - Communauté pas encore grandi donc risque de manque d'informations<br>- Plusieurs lacunes entre les versions de de mise à jour de MariaDB et MySQL                               |
| PostGreSQL | - Gratuit, Open Source <br>- Hautement extensible | - SQL, donc ce que nous connaissons déjà <br> - Bon support de langage avec Python, Java, Perl, PHP, ...  | - Documentation généralement en anglais, donc pour les personnes ne parlant pas bien anglais cela peut être un frein<br>- Pas disponible par défaut sur tous les hébergeurs<br>- Vitesse de lecture faible |

***
![Logo Express](https://expressjs.com/images/express-facebook-share.png)
## Utilisation d'Express JS
> https://expressjs.com/

### Raisons de l'utilisation 

> Au niveau des application web : 
```
Express est une infrastructure d'applications Web Node.js minimaliste et flexible qui fournit 
un ensemble de fonctionnalités robuste pour les applications Web et mobiles.
```
> Au niveau des API
```
Grâce à une foule de méthodes utilitaires HTTP et de middleware mise à votre disposition, 
la création d'une API robuste est simple et rapide.
```
> Au niveau des performances


```
Express apporte une couche fine de fonctionnalités d'application Web fondamentales, 
sans masquer les fonctionnalités de Node.js que vous connaissez et appréciez.
```

***

## Frontend

<img src="https://blog.wildix.com/wp-content/uploads/2020/06/react-logo.jpg" alt="logo react" width=200>


## Utilisation de React.js
> Source : https://fr.wikipedia.org/wiki/React

React (aussi appelé React.js ou ReactJS) est une bibliothèque JavaScript libre développée par Facebook depuis 2013. Le but principal de cette bibliothèque est de faciliter la création d'application web monopage, via la création de composants dépendant d'un état et générant une page (ou portion) HTML à chaque changement d'état.

React est une bibliothèque qui ne gère que l'interface de l'application, considéré comme la vue dans le modèle MVC. Elle peut ainsi être utilisée avec une autre bibliothèque ou un framework MVC comme AngularJS. La bibliothèque se démarque de ses concurrents par sa flexibilité et ses performances, en travaillant avec un DOM virtuel et en ne mettant à jour le rendu dans le navigateur qu'en cas de nécessité.

La bibliothèque est utilisée par Netflix (côté serveur uniquement depuis le 25 octobre 2017 pour gagner 50 % de performance), Yahoo, Airbnb, Sony, Atlassian ainsi que par les équipes de Facebook, appliquant le dogfooding sur le réseau social éponyme, Instagram ou encore WhatsApp. À la fin de 2015, WordPress.com annonce Gutenberg, une interface pour les éditeurs de sites WordPress, développée en JavaScript avec Node.js et React.

## Premières impressions 
N'ayant ,pour la plupart du groupe, jamais travaillé sur React, nous avons beaucoup demandé à notre entourage et ami d'années supérieurs ce qu'ils pensaient de cette bibliothèque et nous ont tous fait un pour et un contre avec Angular. Lors de nos échanges beaucoup nous ont dit qu'Angular était très bien mais plus lent être assimilé et ce n'est pas ce que nous voulions donc la première impression de react a été son assimilation rapide et ça nous a directement séduit car une plus vite assimilation de cette bibliothèque nous permettra de réaliser plus d'outils sur notre site par la suite.

### Avantages
- Il est facile à à apprendre en raison de sa simplicité au niveau de la syntaxe et que nous avons eu une année complète d'apprentissage en Javascript. 
- Il a un haut niveau de flexibilité et réactivité. 
- Intégration pour mobile est très rapide grâce à react native
- Il est 100% Open Source, il a donc beaucoup de contributions et de mises à jour. 
- Il a également une réduction du nombre d'opérations sur le DOM (Document Model Object), ce qui optimise et accélère le processus des mises à jour. 
### Inconvénients
Les inconvénients pour react sont peu nombreux et ça fait parti d'un de ses grand atouts malgré que ses inconvénients peuvent être lourd. 
- Il y a très peu de documentation officielle, donc quand nous devrons faire des recherches nous devrons bien vérifier où s'appuient les dires et explications que l'on trouvent.
- React est dit unopinionated, ce qui signifie que nous aurons parfois trop de choix. 
- Il est long à maitriser, react nécessite une connaissance approfondie de la façon d'intégrer l'interface utilisateur dans le framework MVC.

## Les autres technologies
|         | **Différences**                                                                                                                                                                         | **Avantages**                                                                                                                                                                                       | **Inconvénients**                                                                                   |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| **Angular** | - Créer par Google<br>- TypeScript<br>- Changements instantannées entre le modèle et la vue finale<br>- Pas facile à apprendre                                                      | - Grande communauté pour apprendre, réparer ses erreurs, ...<br>- Réduction de lignes de codes grâce aux fonctionnalités par défaut<br>- Les dépendances jouent un poids fort dans le framework | - Difficultés et besoin de beaucoup d'apprentissage pour les applications dynamiques            |
| **VueJs**   | - Framework le plus populaire de nos jours<br>- Application web et applications web progressives<br>- Moins populaires chez les grands développeurs (Silicon Valley)                | - Grande documentation complète<br>- Syntaxe simple<br>- Grande flexibilité<br>- TypeScript                                                                                                     | - Manque de stabilité dans les composants<br>- Barrière de langues avec les plugins(chinois)    |
| **JQuery**  | - Un des premiers framework pour le frontend<br>- Manipule l'interactivité du site, le css et la DOM<br>- Pas d'application dans le mobile (ça commence à venir avec JQery Mobile)  | - "Vieux" donc grande communauté et beaucoup de connaisseurs du framework<br>- DOM flexible<br>- Requêtes HTTP simplifiées<br>- Facilite le contenu dynamique                                   | - Capacité de travail relativement lente<br>- Les API du modèle objet de document sont obsolète |