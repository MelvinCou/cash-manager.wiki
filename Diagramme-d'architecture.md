Diagramme d'architecture du projet avec les conventions d'un diagramme de composants.

![architecture_diagram](https://github.com/MelvinCou/cash-manager/assets/78731713/48fb04d5-4cef-4401-9d50-4ed3c97a08e0)

# Terminal

C'est la partie représentant l'interface utilisateur du téléphone mobile.

Elle comporte le choix des produits, avec possibilité de les ajouter dans un panier et de valider ce panier pour procéder au paiement.
Deux choix de paiements s'offrent à l'utilisateur : 
- NFC (lecture de carte),
- QR code (simulation de chèque).

# Coordinator

Cette partie sert de point d'entrée au terminal et permet de rediriger les points d'API a appeler pour communiquer avec la partie **server**
