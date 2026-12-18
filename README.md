# Le Barista Invisible : soundboard

Soundboard pour la démo du distributeur vocal (univers du Père Noël).

## Utilisation
- Cliquer sur une case pour jouer le son (ou touches 1 à 9, puis A, B, C, D, F).
- M : musique de fond on/off. Espace : stop. R : remettre à zéro.

## Mode écoute (le barista répond tout seul)
- E ou le bouton « Mode écoute » : le micro écoute et le barista enchaîne les répliques.
- Navigateur : Google Chrome (le plus fiable) ou Safari. Firefox ne fait pas la reconnaissance vocale.
- Il faut internet (Chrome envoie la voix à Google pour la reconnaître).
- La page doit être ouverte en https (GitHub Pages) ou en local avec `python3 -m http.server` puis http://localhost:8000. En double-cliquant sur le fichier, Chrome peut bloquer le micro.
- Le micro se coupe pendant que le barista parle, pour qu'il ne s'entende pas lui-même.
- Un clic sur une case reprend la main à tout moment, et le mode écoute continue à partir de là.

Déroulé :
1. Une voix est entendue : Accroche.
2. 2 s de silence ou phrase non comprise : Question guidée.
3. « café », « thé », « chocolat » : la boisson (qui demande la taille).
   « Une tasse de lutin » (petit) ou « de père Noël » (grand) : Options. Réponse pas comprise : on rejoue la boisson.
4. Options : « non » : Autre boisson ? « Oui » : Sucre ?
   Sucre : « oui » : 1 ou 2 doses ?, puis Lait ? « Non » : Lait ? directement.
   Lait : « oui » ou « non » : Autre boisson ?
5. Une boisson : on recommence au 3. « Oui » : on attend la boisson. « Non, c'est tout » : Paiement.
6. « Ça ne passe pas » : Paiement refusé. « Voilà, c'est payé », « ok », « merci » : Paiement reçu, puis Au revoir.
7. Après l'au revoir, 5 s de pause puis on attend le client suivant.

Les mots reconnus et les délais se règlent dans `AUTO`, en haut du script de `index.html`.

## Ajouter un son
1. Mettre le fichier .mp3 dans le dossier `sons` (nom sans accent ni espace).
2. Ajouter une ligne dans la liste `SONS` en haut du script de `index.html`.
