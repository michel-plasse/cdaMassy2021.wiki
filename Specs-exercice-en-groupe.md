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
1. Quand il reste plus qu'un membre en reliquat, alors le formateur doit choisir entre deux options de répartition.
   1. Le reliquat est mis dans un groupe supplémentaire.
   1. Les membres qui restent sont ajoutés un par un selon le nombre de groupes.
1. La composition de la répartition est affichée.
1. Quand il reste un membre en reliquat, un groupe aura un membre de plus.
1. L'exercice apparaît ensuite dans la liste des exercices du canal.

## A voir...
1. Le formateur a plusieurs droits sur l’exercice en cours.
   1. Le formateur peut modifier les paramètres (nom, consigne, nombre de personnes) de son exercice.
   1. Le formateur peut supprimer les paramètres (nom, consigne, nombre de personnes) de son exercice.
1. Une fois l’exercice fini, le formateur peut le noter comme terminé.
1. L’exercice terminé peut être archivé par le formateur.


## Niveau fonctionnel

Lors de la création de l'EFG, le créateur choisit le nombre de personnes souhaité par groupe. L'application (en JS) calcule le nombre de groupes complets et le nombre de personnes restantes.

Par exemple pour une promotion de 14 et des groupes de 3, nous avons 4 groupes complets + 2 personnes restantes. L'application propose alors une répartition 3,3,3,3,2 (le reliquat forme un groupe) ou 3,3,4,4 (les personnes restantes sont distribuées dans les groupes existants). L'utilisateur peut choisir l'un ou l'autre. Idéalement, il pourrait modifier directement cette répartition, l'application vérifiant qu'elle donne le bon total de membres de la promotion.
Conception

Dans le tableau efg, nous stockons les effectifs voulus des groupes (colonne 'groupes') sous la forme d'une chaine de caractères (ex : '4,4,3,3'). Il est important que les valeurs soient en **ordre décroissant**. Le contrôleur qui assure la création de l'EFG doit le garantir.

Ensuite, quand l'utilisateur crée un groupe ou ajoute un membre à un groupe, nous pouvons écrire un déclencheur dans la base de données. En fait, 2 déclencheurs, un sur insert de groupe_efg, et un sur insert de membre_groupe_efg.

Ces 2 déclencheurs vont vérifier que :

1. Il n'y a pas plus de groupes prévus.
1. Chaque groupe n'a pas plus de membres que le nombre prévu. 

La 1ere condition se vérifie en fabriquant un tableau JSON : en supposant que la liste des effectifs des groupes soit list, il faut que `JSON_LENGTH(CONCAT('[', list, ']')) < JSON_LENGTH(CONCAT('[', groupes, ']'))`.

La 2de condition se vérifie via `groupes_fabriques < groupes`, où groupes_fabriques est obtenu ainsi :

<pre>SELECT GROUP_CONCAT(nb) AS nbs
FROM (
    SELECT id_createur, count(*) AS nb
    FROM membre_groupe_efg
    WHERE id_efg = NEW.id_efg
    GROUP BY id_createur
    ORDER BY nb DESC
) t;</pre>

Lors de la création de l'EFG, cette chaîne de caractères vaut NULL. Quand un utilisateur crée un groupe puis qu'un membre y est ajouté, la chaîne vaut '1'. Ensuite cette chaîne évolue et prend la forme 'n1,n2...,nk', avec n1 <= n2 <= ... nk. Si la répartition est correcte, tant que les groupes ne sont pas au complet, chaque groupe formé a au plus le nombre de membres du groupe prévu correspondant.

C'est pourquoi il faut que dans la colonne groupes, les valeurs soient triées par ordre croissant. De même, pour avoir la même forme que le résultat de GROUP_CONCAT, il faut qu'il n'y ait pas d'espace après le séparateur (la virgule).
Tout ça a sans doute l'air compliqué, mais c'est qu'en fait il s'agit d'une fonctionnalité sophistiquée malgré une apparente simplicité d'usage. Donc, c'est intéressant, pas vrai ?

