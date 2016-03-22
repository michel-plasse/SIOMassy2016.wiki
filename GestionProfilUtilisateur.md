##  Scenario utlisateur 
En tant que membre, je peux gérer mes informations personnelles de sorte que l'administration n'aura pas à s'en occuper.

## Tests fonctionnels
1. Tout utilisateur inscrit dispose d'un espace de gestion de ses informations personnelles.
2. L'utilisateur ne peut accéder à ses informations personnelles que s'il est connecté. 
3. La mise à jour du profil après modification est immédiate.
4. Le membre peut choisir de modifier un ou plusieurs informations à la fois.
5. Toute information nouvelle saisie est contrôlée. Exemple : le nouveau login ne sera validée que si sa syntaxe
   correspond à l'expression régulière associée dans la classe de contrôle.
6. A chaque fois qu'une donnée est invalide, un message notifiant la nature de l'erreur apparaît en bas du champ
   du champ de saisie concerné. Exemple: Si le champ login est vide, sera affiché "ce champ est obligatoire". Si
   la donnée entrée n'est pas une adresse mail, sera affiché "Veuillez saisir une adresse mail valide".             
7. Après chaque modification, le membre est redirigé vers son profil mis à jour.


## Liste des tâches
1. Créer une procédure stockée qui crée et initialise les tables membre, session, formation et candidature
2. Créer une classe de DAO (personne)
3. Créer la classe de test de la DAO
4. Créer 2 beans (personne et adresse). Une personne a une adresse(agrégation).
5. Créer 3 classes de contrôle: une pour le bean Personne, une autre pour Adresse, une Générale dans laquelle 
    seront instanciées les deux précédentes en static.     
5. Créer la servlet modifierProfil
6. Créer la JSP : Modifier mes informations personnelles