# permettre à l'administration de gérer les candidatures 

## Scénario
  En tant qu'administrateur je peux gérer les candidatures si bien que j'en ai une vision globale à tout moment.

## Tests fonctionnels
1. A l'affichage, la liste des sessions et des candidatures associées sont garanties à jour.
2. Au moment de la validation ou du refus des candidatures, une mise à jour des sessions et des candidatures est effectuée (éviter d'inscrire un candidat dans une session qui n'existe plus, s'assurer que le candidat inscrit ne s'est pas désisté entre-temps.). 
3. Il n'est pas possible d'inscrire un candidat dans une session qui n'existe plus.
4. Il n'est pas possible d'inscrire un candidat qui s'est désisté.
5. Si à la validation des candidatures, le nombre d'inscrits dépasse le nombre de places maximum de la session, l'inscription est bloquée. Un message d'alerte s'affiche et informe l'administrateur que les inscriptions en excès sont basculées sur liste d'attente.


## Tâches à réaliser
1. Créer une procédure stockée
2. Créer 3 classes de DAO (personne, session, candidature)
3. Créer 3 classes de test des DAO
4. Créer 3 beans (personne, session, candidature)
5. Créer la servlet GestionCandidature
6. Créer les jsp : ListeSessions (chaque session est un lien vers la jsp de liste des candidatures associées)
                   ListeCandidats(avec pour chaque candidat un  
                                         