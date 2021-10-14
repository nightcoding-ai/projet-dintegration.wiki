# Choix et explications des technologies 

## Backend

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