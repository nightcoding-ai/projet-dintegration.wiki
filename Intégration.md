# Aspects intégration du projets
Nous avons plusieurs intégrations dans notre projet qui sont : 

- L'intégration d'un service de paiement tel que Paypal ou via carte bancaire : 
> Via le server et SDK de Paypal (il s'agit d'un support de paiement qui nous permet d'avoir des boutons et des actions personnalisés pour notre application ou notre site), nous pouvons intégrer les paiements de Paypal sur notre application et notre site web. Et donc le paiement se fera sur une page de commande de Paypal. 

> Nous avons décidé aussi, après discussion avec le client, d'intégrer un moyen de paiement plus classique donc avec une carte bancaire et son code de sécurité. Pour cela, nous utilisons Stripe qui est une plateforme de paiement pour les professionnels. Stripe assure un niveau de sécurité très important et propose des solutions déjà bien imbriquées. Plusieurs site utilisent Stripe comme par exemple Booking.com ou Deliveroo. 
Grâce à sa plateforme pour les développeurs qui permet de réaliser des tests avec de l'argent fictif ou réel, Stripe est devenu une référence pour les paiements en ligne et c'est pour cela que nous l'avons choisi. 

- L'intégration d'un scanner de code barre. 
> Intégration d'un lecteur de code barre via la caméra de notre téléphone grâce à des librairies déjà existantes de code barre pour React Native qui est notre langage de programmation pour l'application mobile. 
 
- L'intégration pour mobile. 
> Création d'une application mobile et son installation via son apk sur le Google Play Store. 