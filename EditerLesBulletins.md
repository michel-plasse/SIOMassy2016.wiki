# Scénario utilisateur:

Editer les bulletins de notes :
En tant que formateur ou administration
Je peux éditer les bulletins de notes
Si bien que je n’ai pas à le faire manuellement


# Tests fonctionnels:
<ul>
<li>Je dois être connecté pour pouvoir visualiser les notes</li>

•	
•	Pour chaque stagiaire, il faut autant de lignes que de modules qu’il suit
•	La moyenne de la classe doit être inscrite pour chaque stagiaire (moyenne + notes max + note min
•	Les modules sont affichés par ordre alphabétique avec le nom des formateurs qui les enseignent
•	Un formateur ne peut rajouter un commentaire seulement pour les modules qu’il enseigne.
•	Un bulletin fait suite à la création d’un bilan
•	L’administration peut visualiser le bulletin de chaque stagiaire
•	Pour chaque stagiaire, le nom, le prénom, l’adresse postale, la session de formation, le bilan ainsi que l’adresse                   du lieu de formation doit être indiqué



# Tâches à faire pour EDITER LES BULLETINS :

•	Création Jsp : - saisir les commentaires
                       -éditer les bulletins

•	Création servlet « bulletinServlet »
•	Création DAO « bulletinDAO » 
•	Création bean :
•	Nom
•	Prénom
•	Adresse
•	Module
•	Formateur
•	Notes
•	Commentaires
•	Moyenne de l’élève
•	Moyenne de la classe
•	Moyenne min de la classe
•	Moyenne max de la classe
•	Création de la table « commentaire », « moyenne par élève et par module », « moyenne min de la classe » et « moyenne max de la classe ».

