# Spécifications
## Contexte
Pour la formation à distance, il faut adjoindre à des outils de visioconférence (audio + partage d'écran) un ensemble de fonctionnalités pour faciliter l'apprentissage et donner du retour aux formateurs et étudiants. D'autres fonctionnalités sont utiles tant à distance qu'en présence. Développer une partie de ces fonctionnalités est le but de ce projet.

Les étudiants s'abonnent à des _canaux_ de communication, comme sur discord ou framateam. Un canal peut rassembler une ou plusieurs _sessions de formation_, ou des étudiants indépendamment de sessions définies. Le travail se fait par _séance_.

## Rôles
* Formateurs : personnes qui animent une formation à distance.
* Etudiants : personnes qui participent à une formation à distance.
* Participants : formateurs ou étudiants.
* Gestionnaires : personnes qui gèrent la formation (administration).
* Administrateurs : personnes qui administrent la formation en ligne (gestionnaires ou formateurs)
* Membres : formateurs, étudiants, ou gestionnaires.

# Fonctionnalités

1. Organiser le travail par groupe, qui est efficace en apprentissage :
   1. Le _formateur_ crée un exercice à faire en groupe (EFG).
   1. Le participant crée un groupe et y ajoute des étudiants.
   1. Le participant liste les groupes de l'EFG.
   1. Le participant liste les EFG du canal.
1. Faire un sondage limité à une question, pour avoir un retour rapide (y compris les pouces) :
   1. Le formateur pose une question (oui/non, à choix multiples, à saisie libre)
   1. Le participant répond à une question
   1. Le participant affiche les réponses à une question
   1. Le participant liste les questions du canal
1. Questionnaires, pour que les étudiants et le formateur mesurent les acquis de chacun :
   1. Le _formateur_ liste ses questionnaires (toutes sessions confondues).
   1. Le _formateur_ affiche, crée, modifie, supprime un questionnaire.
   1. Le _formateur_ ajoute un questionnaire à une séance.
   1. L'_étudiant_ liste ses questionnaires (passés ou à passer).
   1. L'_étudiant_ répond à un questionnaire (à fusionner avec « liste ses »)
   1. Le _formateur_ lance un questionnaire dans une séance.
   1. Le _formateur_ liste les passages de questionnaire.
   1. Le _formateur_ affiche les résultats d'un passage de questionnaire.
1. Evaluations
   1. Le _formateur_ liste les évaluations qu'il a données ou va donner.
   1. L'_étudiant_ liste les évaluations qu'il a passées ou va passer.
   1. Le _formateur_ planifie une évaluation (et la modifier ou la supprimer).
   1. Le formateur liste les notes pour une évaluation.
   1. Le formateur saisit les notes d'une évaluation.
1. Suivi de qui a participé et beaucoup durant la séance (ou l'ensemble), pour équilibrer les interventions de chacun
   1. Le _formateur_ affiche les participations de chaque étudiant à la séance (et au total des séances), et met à jour celle courante (absent/aucune/un peu/beaucoup).
1. Feuille de présence, pour faciliter au maximum cette tâche administrative :
   1. L'_étudiant_ signale sa présence à la séance courante.
   1. Le _membre_ liste les présences à une séance.
   1. Le _membre_ liste la présence d'un étudiant donné à toutes les séances.
   1. Le _formateur_ démarre une séance.
1. Trombinoscope par session, pour mieux se connaître :
   1. Le _membre_ peut lister les sessions en cours (et en option les anciennes, pour se rappeler d'anciens étudiants).
   1. Le _membre_ peut afficher le trombinoscope d'une session.
1. Inscription des étudiants, pour soulager l'administration :
   1. L'_étudiant_ s'inscrit sur l'application (confirmation par email).
   1. Le _gestionnaire_ ou le _formateur_ l'accepte dans une session de formation (ou l'en retire, si erreur).
1. Gestion des canaux, pour organiser les « classes » et les matières
   1. L'administrateur gère les canaux (crud).
   1. L'administrateur gère les membres d'un canal.
   1. Le membre liste les membres d'un canal.
   1. Le membre liste les canaux dont il est membre.
1. Kanban, pour suivre le travail
   1. Le participant peut afficher le kanban (à faire, en cours, fait, bloquant)
   1. Le participant peut déplacer une tâche [1 simple, 2 par glisser/déposer]
1. _Distribution de tâches par consensus (votes, tirage au sort pour départager ?) : le kanban suffit ?_
1. Correction par ses pairs, pour passer à l'échelle et pour accroitre son niveau (corriger d'autres copies permet de mieux comprendre le sujet) :
   1. Attribuer automatiquement chaque copie à 3 autres étudiants.
   1. L'_étudiant_ corrige une copie.
   1. L'_étudiant_ voit sa copie avec les corrections consolidées.
1. Planning ?
1. Ressources (liens, livres ...) = ajouter + lister
1. Stockage de documents (cours, ressources, etc) ?
1. Tableau de bord des étudiants (notes, présences) = par session
1. Progression pédagogique (consultation ? mise à jour)
1. Forum => à creuser

