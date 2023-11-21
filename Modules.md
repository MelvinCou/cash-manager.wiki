Les noms des modules commencent par : com.tupay.\
**Exemple** : Pour le module account -> **com.tupay.account**

## api
Ce module sert de point d'entrée à la gestion du serveur bancaire.\
Il permet de rediriger dans l'application les demandes venant de l’extérieur.

**Fonctionnalités** : 
- Rediriger les requêtes,
- Assurer la conformité de la demande,
-

## account
Ce module sert à gérer la partie compte des clients de la banque.
Il définit le profil d'un client et gère les différents comptes qu'il peut avoir.

**Fonctionnalités** : 
- CRUD des comptes,
- Vérifier la véracité d'un compte,
- Bloquer un compte (si fraude)

## log
Ce module sert à la gestion des logs, il gère l'état des historiques de transactions et aide à la décision d'une action bancaire.

**Fonctionnalités** : 
- Créer des logs,
- Comparer des logs,
- 

## transaction
Ce module sert de décisionnaire lors d'un mouvement d'argent, il effectue les transactions d'argent entre les comptes.
Il sert aussi de point de sortie de l'application pour prévenir un service extérieur du bon fonctionnement ou non de la transaction.

**Fonctionnalités** :  
- Créditer un compte,
- Décréditer un compte,
- Prévenir lors d'un mouvement,
- 

## common
Ce module permet de regrouper les parties communes de l'application, il peut-être appelé mais n'a pas de dépendances à d'autres modules en son sein.

**Fonctionnalités** : 
- Modèles communs,
- Fonctions services globalisées,
- etc ..