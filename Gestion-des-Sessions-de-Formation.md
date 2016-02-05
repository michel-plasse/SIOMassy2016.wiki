# L'administration peut gérer les sessions de formation

## Scénario
_En tant qu'administrateur,
je peux gérer les sessions de formation,
si bien qu'à tout moment je peux créer des sessions et vérifier le nombre de candidats par session._

## Tests fonctionnels
1. Création des sessions de formation avec intitulé de la formation, date de début et de fin de la session, et le nombre de places maximum par session
1. Impossibilité de créer une session si la formation n’existe pas dans la Base de donnée
1. Une page s’affiche pour valider l’enregistrement de la session de formation
1. Affichage de la liste de toutes les sessions avec pour chacune d’elles, l’intitulé de la formation, les dates de début et de fin des sessions, le nombre de places maximum et le nombre de candidats actuels

## Tâches à réaliser
1. Création Jsp : enregistrer une session, confirmation de l'enregistrement, éditer la liste des sessions
1. Création servlet "SessionFormationEnregistrementServlet", "SessionsFormationsListeServlet"
1. Création DAO  "SessionFormationDAO" 
1. Création bean : Intitulé, date de début, date de fin, nombre de places, nombre d'inscrits

## Dans la base de données
#### Table Formation :
1. l'intitulé de la session correspond à une formation existante

#### Table Session de formation : 
1. lors de la création d’une session : Ajout de l’intitulé de la formation, date de début et fin et nombre de places maximum. Initialisation du nombre de candidats à 0 
1. lors de l’affichage de la liste des sessions : lecture de tous les champs de la table
