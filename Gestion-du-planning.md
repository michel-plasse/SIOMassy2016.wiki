# Un administrateur peut gérer la planification des séances

## Scénario
_En tant que administrateur
Je peux ajouter, modifier ou retirer les séances des différentes sessions du planning
Si bien que les membres peuvent consulter à tout moment un planning à jour._

## Tests fonctionnels

### Affichage du planning :
*	Prise en compte des années bissextiles et jours fériés.

	Affichage d'une semaine (visions sur toutes les promotions) :
*	5 colonnes(Lundi-Vendredi) n lignes.
*	Jour et date en en-tête de chaque colonne.
*	Colonne grisé si jour féries.
*	Chaque ligne correspond à une session déjà planifié.
*	Si aucune session n'est planifié une ligne vierge sera présente.
*	Chaque planification d’un évènement rajoute une ligne avec l'intitulé de la formation en en-tête si elle n'est pas déjà listée
*	Nom des modules et du formateur dans chaque case.
*	En cliquant sur une case, on est accédé au détail du module planifié.

	Affichage annuel de la session :
*	Si aucune session choisi affiche un message "Sélectionner une session de formation".
*	Case grisé si jour féries ou si jours hors de la période de session.
*	Rempli les cases vides avec :
*	Les jours de la même semaine du mois précédant dans la première ligne.
*	Les premiers jours du mois suivant afin de compléter les dernières cases.
*	Les cases vides sont foncées. 
*	En cliquant sur une case, on est accédé au détail du module planifié.

	Bouton de navigation :
*	En haut : Choix de l'affichage (semaine/année).
*	À gauche : semaine précédant.
*	À droite : semaine suivant.


### Affichage des formations:
*    Affichage des sessions en cours, à venir et terminées
*    Sélectionner une session fait dérouler la liste des modules de cette session.
*    Afficher pour chaque module nombre d'heures planifiés/heures totales.
*    Code couleur pour différencier rapidement les modules.

### Planification d'un module
*    Drag and Drop d'un module sur une case pour le planifier.
*    Si toutes les journées sont planifiées, on ne peut plus les Drag.
*    Saisie d'une heure de début et d’une durée.
*    Saisir un nombre de semaine afin d'appliquer une récurrence (prise en compte des jours fériés)

    Gestion des conflits, affiche un message d’erreur :
*    Si le professeur ou la promotion sont indisponibles.
*    Si le module est planifié hors de la période de la session.
*    S’il annule la récurrence, seul la date de base est planifiée.
*    S’il valide la récurrence, seul les dates valides sont planifiées.


### Modification d'un module
*    Affiche le nom du module, du formateur et de la session ainsi que les dates planifiées de ce module
*    Un bouton permet de supprimer une séance, avec confirmation. 
*    Un bouton permet de modifier la date :

Gestion des conflits :
*    Si le module est déplacé à une date hors de la période de la session, message d'erreur.
*    Si le module rentre en conflit avec un autre, même formateur ou même session, une permutation est proposée.


### Gestion de l'historique
*    Chaque opération (création, modification ou suppression de planification) provoque une sauvegarde du planning dans la base de données et dans la mémoire.
*    Création de récurrence compte comme une opération à part.

    CTRL-Z :
*    Annule la dernière opération apportée au planning (sauvegarde en amont).
*    Sauvegarde en mémoire toutes les opérations annulées de cette manière.
*    Si une opération est effectuée, la mémoire des opérations, en aval, sauvegardées est vidée

    CTRL-Y :
*    Ré-effectue l'opération annulée (sauvegarde en aval)


### Affichage du planning 
*    Affiche uniquement les éléments concernant le membre depuis son profil
*    Affichage au semaine/année
*    Exportation du calendrier au format iCal ?

## Tâches à réaliser
1. Faire le programme.
2. Boire une mousse.
3. Mettre son string leopard
4. sculpter la fumée
3. Se reposer.