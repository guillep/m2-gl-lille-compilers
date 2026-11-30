# Exercice 2 — Implémenter un traducteur pour une machine à registres

Créez un nouveau traducteur à partir de l’exercice de traduction précédent. Ce traducteur ne produira plus d’instructions abstraites pour une machine à pile. Il interagira directement avec `SmiCodeGenerator`, qui vous est fourni.

Le générateur de code s’utilise ainsi :

```smalltalk
program := SmiCodeGenerator aarch64
    assemble: [ :asm |
        asm MoveCq: 1 R: R0.
        asm PushR: R0.
        asm MoveCq: 1 R: R0.
        asm RetN: 0
    ].
```

Votre traducteur doit donc générer des instructions en envoyant des messages à l’assembleur, plutôt qu’en construisant une liste intermédiaire d’instructions pour une machine à pile.

À prendre en compte :

* une instruction de retour Smi doit placer la valeur de retour dans le registre R0 avant de revenir ;
* le runner considérera cette valeur comme le résultat du programme.

## Exemples de programmes Smi

Les programmes suivants sont valides selon la grammaire. Rappelez-vous que **seules les fonctions peuvent apparaître au niveau supérieur**. Pour ces exercices, supposez qu’il n’y a qu’une fonction `main` à traduire.

### Une fonction qui renvoie une constante

```text
function main() {
    return 1;
}
```

### Une fonction qui renvoie une expression arithmétique

```text
function main() {
    return 1 + 2;
}
```

### Une fonction avec une expression imbriquée

```text
function main() {
    return (1 + 2) * 3;
}
```

### Une fonction avec plusieurs opérations

```text
function main() {
    return 10 - 2 * 3;
}
```

Ces exemples illustrent différents aspects du traducteur :

* les constantes nécessitent de générer une valeur dans un registre ;
* les opérations binaires nécessitent plusieurs registres pour leurs opérandes ;
* les expressions imbriquées mettent en jeu le parcours en post-ordre ;
* les affectations nécessitent de conserver une valeur calculée ;
* plusieurs instructions mettent en jeu la durée de vie des registres entre elles.

## Pool de registres

Le traducteur utilise un ensemble fixe de registres :

```text
R0 R1 R2 R3 R4 R5 R6 R7 R8
```

Ce sont les registres exposés par l’interface de génération de code. `SmiCodeGenerator` les associe aux registres sous-jacents adaptés à l’architecture cible.

Le traducteur ne devrait pas avoir à connaître les registres physiques utilisés par l’architecture.

Un pool de registres se charge d’allouer et de libérer les registres. Il doit conceptuellement proposer des opérations telles que :

```smalltalk
registerPool takeRegister
registerPool returnRegister: aRegister
```

Le traducteur doit utiliser le pool de registres au lieu de choisir directement les registres.

## Algorithme de traduction

Pour chaque nœud de l’AST, le traducteur doit appliquer l’algorithme suivant :

```text
visit(node):
    traduire tous les opérandes
    obtenir un registre pour le résultat
    générer l’instruction
    libérer les registres des opérandes
    renvoyer le registre du résultat
```

Par exemple, voici la structure générale :

```smalltalk
visit: aNode
    | operands resultRegister |

    operands := aNode operands collect: [ :operand |
        self visit: operand
    ].

    resultRegister := registerPool takeRegister.

    self
        generateInstruction: aNode
        on: resultRegister
        ops: operands.

    operands do: [ :register |
        registerPool returnRegister: register
    ].

    ^ resultRegister
```

Implémentez les parties manquantes du traducteur afin que les AST des exercices précédents puissent être traduits en code réel avec `SmiCodeGenerator`.

## Fonctions

La grammaire du langage n’autorise **que des fonctions au niveau supérieur**.

Le traducteur ne traduit donc pas tout le programme en une seule séquence d’instructions. Il doit plutôt générer une séquence **pour chaque fonction**.

Le traducteur doit préserver la structure de l’AST par fonction.

Par exemple :

```text
function calculate() {
    x := 1 + 2;
    return x * 3;
}

function other() {
    return 10 - 4;
}
```

Le traducteur doit générer du code séparément pour `calculate` et `other`.

## Vérification

Utilisez l’architecture `SmiCodeGenerator` appropriée pour le code généré :

```smalltalk
SmiCodeGenerator aarch64
```

Vérifiez votre traducteur avec les programmes d’exemple ci-dessus ainsi qu’avec les AST des exercices précédents.

Pour chaque exemple, vérifiez que :

1. l’AST est parcouru en post-ordre ;
2. les registres sont obtenus depuis le pool ;
3. les instructions générées utilisent les registres `R0` à `R8` ;
4. les registres des opérandes sont libérés lorsqu’ils ne sont plus nécessaires ;
5. le registre qui contient le résultat d’une expression reste alloué ;
6. chaque fonction produit sa propre séquence d’instructions.

Les deux exercices ont des objectifs différents :

| Exercice | Registres | Génération de code |
|---|---|---|
| 1 | `T1`, `T2`, ... | À la main |
| 2 | `R0`–`R8` | Avec `SmiCodeGenerator` |

L’exercice 1 porte sur le **parcours en post-ordre et la représentation pour une machine à registres**.

L’exercice 2 ajoute **l’allocation de registres avec un pool de taille limitée** et relie le traducteur à l’interface réelle de génération de code RTL.
