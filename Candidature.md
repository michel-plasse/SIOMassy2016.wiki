# la candidature

## Scénario
En tant que candidat 
Je peux déposer une candidature en ligne à la formation de mon choix 
Si bien que Agriotes n’a pas à recevoir physiquement les candidats pour une candidature et je peux le faire à tout moment, je ne pas tributaire des horaires d’ouverture du centre de formation.


## Tests fonctionnels
1. Lorsque le membre valide sa candidature il reçoit un mail contenant un lien  pour confirmer.
2. le membre ne peut pas candidater à la même session de formation.
3. si la session de formation n’est plus ouverte aux candidatures le membre ne peut pas candidater
4. si la session de formation est complète la candidature et mis en attente.
5. lorsqu’il confirme a candidature il reçoit un mail contenant un lien vers son profil lui permettant de suivre l’état de ses candidatures. 



## Tâches à réaliser
1. Mon modele MVC pour la fonctionnalité Candidature :

Contrôleur : 
choix de formation (doGet),request=l’utilisateur souhaite avoir acces a la page html pour candidater. La servlet renvoie vers la page du choix de formation (choixFormation.jsp).
Choix de formation Dopost : le client envoie son choix de session de formation qui est alors traité:
si son choix ne contient pas d’erreur, la servlet il envoi un mail
si il a déjà envoyer une candidature la servlet le renvoie vers la jsp choixFormation.jsp avec un message d’erreur « vous avez déjà candidater ».





Vue :
ChoixFormation.jsp il s'agit de la page html contenant le formulaire pour envoyer sa candidature


Dao :
Daocandidature : connexion a la base de donnée pour ajouter un nouveau candidat

Bean:composant réutilisable. représente généralement des données du monde réel.
