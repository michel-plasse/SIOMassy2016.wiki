# permettre à l'administration de gérer les candidatures 

## Scénario
  En tant qu'administrateur je peux gérer les candidatures si bien que j'en ai une vision globale à tout moment.

## Tests fonctionnels
1. A l'affichage, la liste des sessions et des candidatures associées sont ordonnées et garanties à jour.
2. Pour chaque session, le nombre de candidats déjà admis est affiché. A défaut, « aucun stagiaire admis dans cette session ».
3. Pour chaque session, les candidatures sont triées du plus ancien au plus récent.
4. Pour chaque candidat sera affiché, le nom, le prénom, et l’état de la candidature pour une formation donnée.
5. Une candidature non encore traitée est par défaut « en attente de traitement ».
6. Il est possible de valider ou de refuser plusieurs candidatures à la fois.
7. Si à la validation des candidatures, le nombre d'inscrits dépasse le nombre de places maximum de la session, l'inscription est bloquée.
8. Un message d'alerte s'affiche et informe l'administrateur du nombre d’inscriptions en excès et de leur basculement sur liste d'attente.
9. Après chaque traitement, l’administrateur est redirigé vers la liste des sessions avec le nombre d’admis à jour.
10. Pour chaque session, les candidats qui se sont désistés sont encore dans la liste, mais grisés. Il est impossible de les traiter.
11. A chaque désistement, le premier de la liste d’attente est automatiquement accepté dans la session.



## Tâches à réaliser
1. Créer une procédure stockée
2. Créer 3 classes de DAO (personne, session, candidature)
3. Créer 3 classes de test des DAO
4. Créer 3 beans (personne, session, candidature)
5. Créer la servlet GestionCandidature
6. Créer les jsp : ListeSessions (chaque session est un lien vers la jsp de liste des candidatures associées)
                   ListeCandidats(avec pour chaque candidat, la possibilité de valider ou refuser la candidature) 
                                         