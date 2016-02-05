# L'Administration peut créer un formateur
## Scénario
En tant qu'Administration je peux créer et enregistrer un formateur si bien que je peux gérer les membres qualifiés pour cette fonction.

# Tests fonctionnels
	1. Le nom, le prénom et l'email sont obligatoires
	2. Les compétences peuvent être renseignées sous forme libre (champ texte)
	3. Mail de confirmation avec lien vers le profil qui donne le login et le mot passe pour la consultation et la validation du profil créé.
	4. Lien vers son site personnel optionnel.

# Tâches à réaliser
- Ajouter une table Formateur à la Bdd (champs: **prénom**/**nom**/**email**/téléphone/compétences/url site personnel)
- Si le formateur est déjà un membre alors il faut l'ajouter.
