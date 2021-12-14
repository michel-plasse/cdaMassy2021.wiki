# Tâches
Les fonctionnalités ci-dessous vont donner lieu à plusieurs tâches : écriture du contrôleur, de la dao, du bean, de la vue, du JS éventuel, de la CSS et aussi de mise à jour de la procédure stockée réinitialisant la base.

1. Créer la coquille /canaux/{idCanal} qui contient les liens vers toutes les actions et informations disponibles sur le canal (questionnaires, exercices, sondages, membres). Il y a des droits différents selon qu'on est formateur ou étudiant (gérer les membres).
1. Lister les canaux de l'utilisateur (dans le menu) /canaux. Contrôleur + dao + vue. Classique.
1. Lister les sondages (/canaux/{idCanal}/sondages). Un peu compliqué dans le dao et la vue car imbrications, et peut-être pagination (plus tard).
1. Répondre à un sondage (POST sur /sondages/{idSondage}). Abordable.
1. Lister les membres (/canaux/{idCanal}/membres). Abordable.
1. Ajouter un membre (POST sur /canaux/{idCanal}/membres). La suggestion de saisie est dans lister les membres, demande du boulot, sinon abordable.
1. Supprimer un membre. POST ou DELETE avec Ajax => soit abordable soit un peu plus sioux.
1. Lister les exercices en groupe (/canaux/{idCanal}/EGs). 2 imbrications, soit complexe au niveau dao, soit au niveau JS.
1. Créer un exercice en groupe (/canaux/{idCanal}/creerEG). Du boulot en JS (sans Ajax) et algorithmique.
1. Afficher un exercice en groupe avec ses groupes (/EGs/{idEG}). Imbrication de données, soit au niveau dao, soit en JS avec appel d'un JSON.
1. Créer un groupe (POST sur /EGs/{idEG}). Un peu de complexité algo.
1. Le formateur lister ses questionnaires (/questionnaires). Abordable.
1. Le formateur affiche un questionnaire (sa définition). Imbrication => dao ou JS avec JSON.
1. Le formateur lance un questionnaire dans un canal. Simple.
1. L'étudiant démarre un questionnaire. Simple.
1. L'étudiant répond à une question.