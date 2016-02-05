Scénario

En tant qu'administrateur je peux gérer les candidatures si bien que j'en ai une vision globale à tout moment.

Tests fonctionnels

A l'affichage, la liste des sessions et des candidatures associées sont ordonnées et garanties à jour.
Pour chaque session, le nombre de candidats déjà admis est affiché. A défaut, « aucun stagiaire admis dans cette session ».
Pour chaque session, les candidatures sont triées du plus ancien au plus récent.
Pour chaque candidat sera affiché, le nom, le prénom, et l’état de la candidature pour une formation donnée.
Une candidature non encore traitée est par défaut « en attente de traitement ».
Il est possible de valider ou de refuser plusieurs candidatures à la fois.
Si à la validation des candidatures, le nombre d'inscrits dépasse le nombre de places maximum de la session, l'inscription est bloquée.
Un message d'alerte s'affiche et informe l'administrateur du nombre d’inscriptions en excès et de leur basculement sur liste d'attente.
Après chaque traitement, l’administrateur est redirigé vers la liste des sessions avec le nombre d’admis à jour.
Pour chaque session, les candidats qui se sont désistés sont encore dans la liste, mais grisés. Il est impossible de les traiter.
A chaque désistement, le premier de la liste d’attente est automatiquement accepté dans la session.
Tâches à réaliser

Créer une procédure stockée
Créer 3 classes de DAO (personne, session, candidature)
Créer 3 classes de test des DAO
Créer 3 beans (personne, session, candidature)
Créer la servlet GestionCandidature
Créer les jsp : ListeSessions (chaque session est un lien vers la jsp de liste des candidatures associées) ListeCandidats(avec pour chaque candidat, la possibilité de valider ou refuser la candidature)
