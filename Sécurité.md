# Sécurité de salement de mot de passe
Le hashage de mot de passe est une pratique utilisée dans chacun des projets afin de rendre le mot de passe crypté. C'est un algorithme complexe qui modifie la valeur afin que la donnée sensible n'apparaisse pas dans la base de données de manière brut.

Nous utiliserons un algorithme du nom de "<a href="https://openbase.com/js/argon2/documentation">argon-2</a>" qui nous est conseillé par le site openbase*. Parmi la liste présente, celui-ci était le mieux coté grâce à sa bonne documentation, sa simplicité de mise en place et son efficacité. Cet algorithme présente des mise à jour fréquentes (9 par an en moyenne). Il est récent (2015) et cela permet une fiabilité grâce aux peu d'années d'existence qu'il présente. Il est loin d'égaler le nombre d'utilisation de Bcrypt et de part cette raison ça ne le rend pas la première cible des hacker, donc plus sûr.

<br>*: Site internet permettant de retrouver un ensemble de "package" différents et utile dans différents contextes. Il est utile dans la recherche de package spécifique répondant à un besoin demandé.

Voici un comparatif avec d'autres algorithme de hashage : 

| Nom | Avantages | Désavantages |
|-----|-----------|--------------|
| Bcrypt | Il est réputé depuis longtemps. Il est utilisé dans de nombreux languages. Il est revu régulièrement. Il permet un ralentissement de la recherche du mot de passe réalisé par un hacker. (<a href="https://openbase.com/js/bcrypt">1</a>) | Il existe depuis 1999 donc les possibilités de contrer le hashage est probablement plus fréquent qu'un algorithme récent. Le fait qu'il soit fort utilisé offre une plus grande chance de devenir la cible d'une attaque étant donné qu'il vaut mieux éviter les éléments les plus utilisés. Sa dernière mise à jour commence à dater (8 mois). Son système possède beaucoup de redondance dans le salement ce qui permet une grande facilité de retrouver les informations cachée via ce système. |
| MD5 | Une bonne documentation. Malgré le fait qu'il soit dépassé, il est encore très utilisé. | Il existe depuis 1991 et est dépassé depuis 2004. Il est plus considéré comme "_impropre à toute utilisation en cryptographie ou en sécurité_" (<a href="https://fr.wikipedia.org/wiki/MD5">2</a>). Il possède très peu de version (une par an). |
| Object-hash | Il est très populaire et supporte sha1 (par défaut), MD5, passthrough. Il possède de nombreuses mise à jour et une documentation complète (<a href="https://openbase.com/js/object-hash">3</a>) | Sa forte utilisation fait de lui une plus grande cible. |


# Sécurité de l'API
L'API est une partie importante dans la gestion des données car elle permet le transfert de données entre le client et la base de données. Si celle-ci n'est pas sécurisée, les hackers potentiels peuvent avoir plus facilement accès à des données sensibles.


Afin de sécuriser notre API, nous allons utiliser JWT (<a href="https://jwt.io/">JSON Web Tokens</a>) qui nous permet de transférer de manière sécurisée des objets JSON. "_Les JWT peuvent être signés à l'aide d'un secret (avec l' algorithme HMAC ) ou d'une paire de clés publique/privée utilisant RSA ou ECDSA._"


# Sécurité de la base de données
La base de données est le stockage des données relatives à notre plateforme et celle-ci contient l'ensemble des données utile à notre "business". Celle-ci doit être sécurisé de quelque manière que ce soit.


- Nous utilisons <a href="https://mongoosejs.com/">mongoose</a> qui est un ODM (Object Document Mapper) et permet donc le traitement de requête (de document) à la base de données. "_Vous utiliseriez un ODM pour effectuer la traduction entre vos objets en code et la représentation des données par le document_" (<a href="https://www.it-swarm-fr.com/fr/database/quelle-est-la-difference-entre-un-orm-et-un-odm/1069467906/">4</a>). Cet ODM possède une grande quantité de version et donc de révisions. Il possède une forte note et est très fréquent dans l'utilisation d'un MERN (MongoDB Express React NodeJS). Sa documentation est riche et facile d'utilisation.

- Pour sécuriser la DB, nous devons limiter l'accès afin de réduire les risques d'utilisation de personne malveillantes. Nous utilisons donc une personne unique ayant les droits de lecture et d'écriture dans la base de données. 

- Il existe des injections en NoSQL et aussi exécuter du code mais des solutions existent pour éviter cela :
  - Utiliser des méthodes de l'API n'utilisant pas le principe des requêtes dynamiques.
  - Activer l'authentification MongoDB et gérer de manière stricte les rôles utilisateurs sur les documents
  - Désactiver l'API REST (par défaut) afin de privilégier l'accès via un client BSON (Binary JSON) (<a href="https://www.advens.fr/fr/ressources/blog/nosql-no-security">5</a>)
  - Vérifier les entrées utilisateurs (<a href="https://www.netsparker.com/blog/web-security/what-is-nosql-injection/">6</a>)


# Sécurité HTTP

Pour sécuriser l'utilisation de la surface web nous utiliserons en production un certificat HTTPS afin de limiter les risques et limiter les attaques de l'homme du milieu (fait de se placer entre le client et le serveur afin de récupérer les données du client). Etant donné que nous utilisons l'hébergeur Heroku, le certificat de sécurité est valide et est délivré par Amazon. Le certificat utilise la technique de chiffrement "sha256RSA".

Afin de s'assurer l'utilisation d'HTTPS, nous forçons les requêtes à se faire en HTTPS via notre Backend et ce malgré une requête HTTP. Ce phénomène a pour but d'éviter toute tentatives des hackers d'outre passer les sécurités mises en place via simplement une réécriture de l'url.

![Certificat HTTPS](https://cdn.discordapp.com/attachments/888019915175497809/923314105899692122/unknown.png)

# Sécurité backend

Afin de trouver les vulnérabilités et de les résoudre, nous allons utiliser <a href="https://snyk.io/">Snyk</a> qui s'intègre directement à GitHub. C'est un outil efficace et facile d'utilisation qui devient de plus en plus populaire aujourd'hui. C'est un programme open source et utilisé par beaucoup de développeurs. Il est utilisé notamment par Google.

# Temps de session

Le temps d'expiration d'une session inactive est un petit point dans la sécurité d'un site mais important tout de même. Nous avons un site n'ayant peu d'informations sensibles donc pour faciliter l'utilisation de notre site par les clients et les commerçant, nous accordons un temps d'expiration après inactivité d'une journée pour la partie web. Pour l'application mobile, le temps d'expiration est de 30 jours car dans le cas d'une application, l'utilisateur ne dois pas se reconnecter tous les jours sinon il sera vite découragé de son utilisation.

# Chiffrement des communications

Le chiffrement de nos communications via SSL se fait grâce à Heroku qui prend en charge dans notre contrat ce dispositif afin de limiter la visibilité des échanges avec le client et/ou notre base de données.

# GDPR

Afin de mettre en place la lecture et l'adhésion de nos clients et partenaires, nous gérons cette étape lors de l'inscription. Un onglet est constamment disponible dans notre "footer" dans "Mentions légales" reprenant nos règles d'utilisation. Si quelqu'un refuse d'accepter ce que dis nos règles, il ne pourra simplement pas s'inscrire et donc utiliser nos fonctionnalités avancées. Toutes informations supplémentaires concernant le GDPR se trouve au lien <a href="https://github.com/nightcoding-ai/projet-dintegration/wiki/GDPR">suivant</a>.

# Redondance

MongoDB utilise du RAID 10 (ou 1+0) qui permet une répartition d'un disque sur 4. Deux disques sont utilisés pour le stockage initial et les deux autres sont des copies des deux premiers. En bref, ce système peut perdre au maximum 1 disque sinon les données sont inutilisable si un deuxième est perdu.

<a href="https://www.mongodb.com/blog/post/performance-best-practices-hardware-and-os-configuration">Source MongoDB</a>, <a href="https://fr.wikipedia.org/wiki/RAID_(informatique)">RAID 10</a>

# DRP, RTO, RPO

Nous utilisons une base de données MongoDB hébergée chez AWS (Amazon Web Services). Le DRP (Disaster Recovery Plan), RTO (Recovery Time Objective) et RPO (Recovery Point Objective) sont définis en fonction de nos paramètres de nos clusters. Ici, nous avons activé le backup automatique permettant une récupération de la DB toutes les 6 heures. 

<a href="https://www.mongodb.com/backup-and-its-role-disaster-recovery">Source MongoDB</a>

# Isolation des services et réseaux

## Firewall 

Heroku possède un firewall automatique qui ne donne accès qu'aux ports dont on a besoin pour nos produits. Pour notre produit, nous avons un projet NodeJS donc il possède deux ports : l'un pour le "frontend" et un autre pour le "backend". 

## Le réseau

Les réseaux (et leur système) utilisés par Heroku et MongoDB sont propres à leur architecture. Ils ne sont donc pas disponibles au grand publique mais ce sont des entreprises sérieuses en qui nous avons confiance. 