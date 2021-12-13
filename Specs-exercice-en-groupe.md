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
# Je dois saisir le nom, les consignes, et le nombre de membres par groupe.
# Si le nombre de membres est 