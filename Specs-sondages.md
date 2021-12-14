# Creation d'un sondage 
_Permet un retour rapide des élèves au formateur._

En tant que formateur:

0. Lorsque dans un canal de conversation, je dois cliquer sur un bouton: créer sondage, 
   qui m'ouvre la fenêtre création sondage.
1. Je dois choisir un type de sondage. 
  (pouce,Y/N,choix-multiples,saisie-libre)
2. Je dois éditer la question (champs à remplir)
3. Si choix multiples: Je dois ajouter au moins deux choix 
  (champs à remplir avec bouton "add")
4. Je peux annuler la création du sondage et revenir au canal conversation.
5. Je dois valider le sondage

## Tests d'acceptation:
0. Lorsque je clique sur le bouton nouveau sondage, une fenêtre "création sondage" s'ouvre par dessus le canal de conversation.
1. Le sondage ne peut être validé si type non défini.
2. Le sondage ne peut être validé si question non définie. 
3. Si question à choix multiples: validation impossible si au moins deux choix n'ont pas été définis
4. Si je clique sue le bouton annuler, je suis redirigé vers le canal de conversation.
5. Après validation, je suis redirigé dans le canal conversation, où le sondage est affiché
