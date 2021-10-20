# Sécurité de hashage de mot de passe
Le hashage de mot de passe est une pratique utilisée dans chacun des projets afin de rendre le mot de passe crypté. C'est un algorithme complexe qui modifie la valeur afin que la donnée sensible n'apparaisse pas dans la base de données de manière brut.

<Details>
Nous utiliserons un algorithme du nom de "<a href="https://openbase.com/js/argon2/documentation">argon-2</a>" qui nous est conseillé par le site openbase*. Parmi la liste présente, celui-ci était le mieux coté grâce à sa bonne documentation, sa simplicité de mise en place et son efficacité. Un autre argument qui nous a fait pencher pour ce choix est la date du dernier "commit" qui est récent contrairement à d'autres qui date de plus de 3 ans.

<br>*: Site internet permettant de retrouver un ensemble de "package" différents et utile dans différents contextes. Il est utile dans la recherche de package spécifique répondant à un besoin demandé.

Voici un comparatif avec d'autres algorithme de hashage : 

</Details>

# Sécurité de l'API
https://openbase.com/categories/js/best-javascript-security-apis-libraries