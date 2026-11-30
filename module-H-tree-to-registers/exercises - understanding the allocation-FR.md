# Exercice 1 — Générer du code pour les registres

Ces exercices prolongent les exercices précédents sur l’analyse syntaxique et les AST. Les AST de programmes écrits dans le langage défini par la grammaire de `SmiParser class >> definitionComment` vous sont fournis.

Pour cet exercice, supposez que le nombre de registres est illimité :

```text
T1, T2, T3, ...
```

Vous pouvez ainsi vous concentrer sur le parcours et la génération de code sans vous préoccuper du manque de registres.

## Génération de code pour les registres

Le générateur de code effectue un simple **parcours de l’AST en post-ordre**. Pour chaque nœud :

1. Générez le code de ses opérandes.
2. Attribuez un nouveau registre au résultat.
3. Générez l’instruction qui réalise l’opération.
4. Le résultat reste dans son registre.

Par exemple, pour l’arbre suivant :

```text
       *
      / \
     +   3
    / \
   1   2
```

une traduction possible est :

```text
MoveCq: 1 T1
MoveCq: 2 T2
Add: T1 T2 T3
MoveCq: 3 T4
Mul: T3 T4 T5
```

Le résultat final se trouve dans `T5`.

## Travail demandé

Pour chacun des AST des exercices précédents, générez à la main le code correspondant pour une machine à registres.

Utilisez les registres `T1`, `T2`, `T3`, ... et suivez un parcours en post-ordre.

Pour chaque nœud de l’AST :

* générez d’abord ses opérandes ;
* attribuez un nouveau registre au résultat ;
* générez l’instruction correspondante ;
* indiquez clairement le registre qui contient le résultat de chaque expression.

N’essayez pas de minimiser le nombre de registres.

Faites attention à la durée de vie de chaque registre : après l’exécution d’une instruction, les registres qui contenaient ses opérandes ne sont plus nécessaires à cette instruction.

L’objectif est de comprendre comment traduire un AST en instructions pour une machine à registres à l’aide d’un parcours en post-ordre.
