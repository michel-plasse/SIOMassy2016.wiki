# Un membre peut se connecter via son login et mot de passe

## Scénario
_En tant que membre
je peux m’identifier pour accéder à mon espace personnel
si bien que mes données sont sécurisées._

## Tests fonctionnels
1. Si le membre est connecté, un bouton « se déconnecter » est présent
1. Si le membre est déconnecté, un formulaire de connexion est visible
1. Le membre peut saisir un login et un mot de passe dans le formulaire de connexion
1. Une fois connecté, une page s’affiche avec son login
1. Si le login ou le mot de passe est invalide, un message d’erreur s’affiche. Le formulaire de connexion reste affiché avec le login appelé
1. Le mot de passe est masqué


## Tâches à réaliser
1. Création Jsp : connexion, profil
1. Création servlet "ConnexionServlet"
1. Création DAO  "ConnexionDAO" 
1. Création bean : login, password, nom, prenom, adresse, codePostal, mail, tel

## Dans la base de données
#### Table Personne : 
1. Vérification de l’existence du login
1. Vérification du mot de passe associé au login

