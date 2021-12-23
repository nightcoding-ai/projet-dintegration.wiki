# Réalisation dans la cadre du cours de Monsieur Castiaux
## A propos de notre Workflow : 

Nous avons décidé de travailler sur git un utilisant un workflow en branches.

Pour chaque sprint ou features nous créons une nouvelle branche qui est liée à notre branche principal qui est develop. A chaque fin de features ou de sprint nous mergons vers la branche develop pour qu'on puisse tout mettre en commun. Nous avons décidé de laisser la branche main non utilisée pour l'instant car nous voulons que cette branche soit utilisée qu'à la fin du projet ou quand on a fini chaque version du site. 

A chaque fois qu'une feature, qu'une US était finie ou qu'une tâche était fini, on réalisait un merge sur notre branche principal qui était la branche develop. Nous avons pour chaque merge alors regardé si il n'y avait pas de conflits et si tout était bon avant de push le merge dans le branche. Donc une personne autre que le réalisation du merge devait vérifier cela. 



En résumé : 
- develop : sert a tout mettre en commun
- features/sprint : sert à chaque nouvelles fonctionnalités qui seront mises dans develop
- main : sert à chaque version finale du site

## À propos du DevOps : 

À propos de ça, nous développons en permanence mais surtout avant de développer nous communiquons au sein de groupe sur qui fait quoi. Un fois que quelqu'un a fini quelque chose, une fonctionnalité ou que le sprint est fini nous vérifions les codes de tout le monde afin déjà de connaitre le code et voir si il y a sujet à amélioration.  
Une suite de tests en backend est disponible dans GitHub Actions, les tests frontend sont à venir.