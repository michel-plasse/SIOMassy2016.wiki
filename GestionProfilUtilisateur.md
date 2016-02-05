##  Scenario utlisateur 
En tant que membre, je peux gérer mes informations personnelles et accéder à celle liées à mes activités chez Agriotes.

## Tests fonctionnels
1. A chaque membre inscrit, un profil.
2. Un membre ne peut accéder à son profil que s'il est connecté. 
3. S'il ne l'est pas, un lien vers la connexion lui est proposé
4. La mise à jour du profil après modification est immédiate.
5. Le profil diffère selon le statut du membre
6. Pour les candidats, les états des candidatures sont garantis à jour.
7. Pour les candidats les candidatures sont triées du plus récent au plus ancien.
8. Pour les candidats, une candidature non traitée est par défaut sur « en attente de traitement ».
9. Le membre peut modifier un ou plusieurs informations à la fois.
10. Après chaque modification, le membre est redirigé vers son profil à jour.

## Liste des tâches
1. Créer une procédure stockée qui crée et initialise les tables membre, session, formation et candidature
Créer 4 classes de DAO (membre,formation, session, candidature)
Créer les classes de test des DAO
Créer 4 beans (personne,formation, session, candidature)
Créer la servlet GestionProfil
Créer les jsp : MonProfil et ModifierProfil