# Exercices — Comprendre le parcours

L’arbre syntaxique abstrait (AST) d’une expression arithmétique est représenté par des objets. Chaque opération est un nœud qui contient ses opérandes.

Par exemple, l’expression `1 + 2 * 3` est représentée par l’arbre suivant :

```text
    +
   / \
  1   *
     / \
    2   3
```

Pour générer du code à partir de l’AST, il faut parcourir l’arbre et produire une séquence d’instructions. Le code généré pour chaque nœud dépend du code produit pour ses enfants.

## Parcours en profondeur d’abord

Pour chaque nœud, procédez ainsi :

1. Générez le code de ses enfants.
2. Générez le code du nœud lui-même.

Ce parcours est appelé **parcours en post-ordre** : un nœud est traité après ses enfants.

## Exercice

Pour chacun des AST précédents, écrivez à la main la séquence d’instructions correspondante. Utilisez les instructions abstraites de la machine à pile.

Pour chaque nœud de l’AST :

* générez d’abord le code de ses opérandes ;
* ajoutez ensuite l’instruction qui effectue l’opération ;
* indiquez le contenu de la pile après chaque instruction.

Par exemple, une traduction possible de `1 + 2 * 3` est :

```text
PUSH 1
PUSH 2
PUSH 3
MUL
ADD
```

Suivez la pile pour vérifier que le résultat final est bien `7`.
