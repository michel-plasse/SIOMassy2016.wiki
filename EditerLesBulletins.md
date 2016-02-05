# Scénario utilisateur:

En tant que formateur ou administration<br>
Je peux éditer les bulletins de notes<br>
Si bien que je n’ai pas à le faire manuellement<br>
<br>

# Tests fonctionnels:
<ul>
<li>Je dois être connecté pour pouvoir visualiser les notes</li>	
<li>	Pour chaque stagiaire, il faut autant de lignes que de modules qu’il suit</li>
<li>	La moyenne de la classe doit être inscrite pour chaque stagiaire (moyenne + notes max + note min</li>
<li>	Les modules sont affichés par ordre alphabétique avec le nom des formateurs qui les enseignent</li>
<li>	Un formateur ne peut rajouter un commentaire seulement pour les modules qu’il enseigne.</li>
<li>	Un bulletin fait suite à la création d’un bilan</li>
<li>	L’administration peut visualiser le bulletin de chaque stagiaire</li>
<li>	Pour chaque stagiaire, le nom, le prénom, l’adresse postale, la session de formation, le bilan ainsi que l’adresse                    du lieu de formation doit être indiqué</li>
<li>	Les notes proviennent des évaluations</li>
</ul>
<br>



# Tâches à faire pour EDITER LES BULLETINS :

<ul><li>Création Jsp : <li>saisir les commentaires</li>
                       <li>éditer les bulletins</li></li>
<br>

<li>Création servlet « bulletinServlet »</li>
<li>Création DAO « bulletinDAO » </li>



<br>
<li>Création bean :</li>
<li>•	Nom</li>
<li>•	Prénom</li>
<li>•	Adresse</li>
<li>•	Module</li>
<li>•	Formateur</li>
<li>•	Notes</li>
<li>•	Commentaires</li>
<li>•	Moyenne de l’élève</li>
<li>•	Moyenne de la classe</li>
<li>•	Moyenne min de la classe</li>
<li>•	Moyenne max de la classe</li>
<br>
<li>Création de la table « commentaire », « moyenne par élève et par module », « moyenne min de la classe » et « moyenne max de la classe ».</li>
</ul>

