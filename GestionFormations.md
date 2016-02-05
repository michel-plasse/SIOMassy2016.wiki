# La gestion des formations

## Scénario
  	En tant qu’administrateur je peux gérer les formations si bien que l’administration gère les offres de formation : ajout, suppression, contenu ( des modules) et choix de mise en ligne


## Tests fonctionnels
1. Toutes les formations sont affichées, avec leur titre et leur durée (il y en a un nombre raisonnable).
2. Chaque formation affiche son titre, sa durée, son objectif, ses modules.
3. La durée des modules s'exprime en nombre de jours.
4. La saisie d'une nouvelle formation avec ses infos l'ajoute à la liste. Toutes sont obligatoires.
5. Seuls les modules non présents dans la formation sont listés parmi les modules à ajouter



## Tâches à réaliser
1. Créer une procédure stockée
2. Créer 3 classes de DAO (personne, session, candidature)
3. Créer 3 classes de test des DAO
4. Créer 3 beans (personne, session, candidature)
5. Créer la servlet GestionCandidature
6. Créer les jsp : ListeSessions (chaque session est un lien vers la jsp de liste des candidatures associées)
                   ListeCandidats(avec pour chaque candidat, la possibilité de valider ou refuser la candidature) 
                                         