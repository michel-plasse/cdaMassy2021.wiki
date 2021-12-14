# (fct 2) Organiser le travail à faire en groupe - spécifications

## En tant que participant, je peux afficher un exercice en groupe, pour savoir qui travaille avec qui
### Tests d'acceptation
1. Sont affichés le id, le nom et les consignes de l'exercice, et le prénom/nom du formateur l'ayant donné.
1. Les groupes sont listés.
1. Chaque groupe affiche la liste des membres.
1. Chaque membre affiche son prénom et son nom.
1. Les membres qui ne sont pas encore dans un groupe sont listés à part.
1. Chaque groupe a au minimum 2 personnes.
1. Aucun groupe n'a plus de membres que le nombre de membres existants / nombre de groupe + 1.
1. Quand tous les membres sont dans un groupe, le nombre de groupes est celui défini lors de la création de l'exercice.
1. Tant qu'il y a moins de groupes que celui prévu, un membre peut créer un groupe.
1. Tant que je ne suis dans aucun groupe, je peux m'ajouter à un groupe qui n'est pas complet.
1. Tout membre ne peut être que dans un groupe au plus.


## En tant que formateur, je peux créer un exercice en groupe
### Tests d'acceptation

1. Le formateur peut saisir le nom, les consignes et le nombre souhaité de personnes par groupe.
1. Un nombre de groupes est calculé en fonction du nombre souhaité de personnes.
1. Quand il reste des membres en reliquat, alors le formateur peut choisir plusieurs options de répartition.
   1. * Le formateur peut créer un groupe avec le reliquat.
   1. * Le formation peut répartir le reliquat dans les autres groupes.
1. L’exercice est le même pour tous les groupes.
1. Le formateur a plusieurs droits sur l’exercice en cours.
1. * Le formateur peut modifier les paramètres (nom, consigne, nombre de personnes) de son exercice.
1. * Le formateur peut supprimer les paramètres (nom, consigne, nombre de personnes) de son exercice.
1. Une fois l’exercice fini, le formateur peut le noter comme terminé.
1. L’exercice terminé peut être archivé par le formateur.

# Si le nombre de membres est 