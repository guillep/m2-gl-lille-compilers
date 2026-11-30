# Générer du code abstrait pour une machine à pile à partir d’un AST

Dans cet exercice, vous allez implémenter un générateur de code qui traduit l’AST d’un programme en code pour une machine à pile abstraite.

L’analyseur syntaxique est déjà implémenté. Vous n’avez pas à le modifier.

Vous pouvez obtenir un AST ainsi :

```smalltalk
SmiParser parse: 'aSmiProgram'
```

Le langage n’autorise **que des fonctions au niveau supérieur**. Le résultat de la génération de code n’est donc pas une seule séquence d’instructions.

Votre générateur doit produire une liste de fonctions générées, avec une séquence d’instructions par fonction :

```text
Program
   │
   ├── Function ──→ séquence d’instructions
   ├── Function ──→ séquence d’instructions
   └── Function ──→ séquence d’instructions
```

Votre objectif est de traduire l’AST arborescent en code linéaire pour la machine à pile abstraite, tout en préservant la structure des fonctions. Ajoutez les instructions manquantes dont vous pourriez avoir besoin (par exemple, pour affecter des valeurs à des variables), mais vérifiez avec les enseignants !

# Comprendre le sujet

## 1. Comprendre la représentation cible

Avant d’implémenter le générateur, examinez l’AST produit pour un programme comportant plusieurs fonctions.

Par exemple :

```text
function add(a, b) {
    return a + b;
}

function main() {
    return add(1, 2);
}
```

Déterminez :

* comment le programme représente ses fonctions ;
* comment chaque fonction représente son nom ;
* comment les paramètres sont représentés ;
* comment le corps de la fonction est représenté ;
* où stocker les instructions générées pour chaque fonction.

Dessinez le résultat attendu :

```text
Program
  │
  ├── add
  │     └── instructions
  │
  └── main
        └── instructions
```

Le générateur de code doit préserver cette structure par fonction.

## 2. Générer du code pour une fonction

Commencez par une fonction dont le corps est très simple.

Par exemple :

```text
function answer() {
    return 42;
}
```

Générez la séquence d’instructions de cette fonction.

Déterminez :

1. quelle instruction représente la constante `42` ;
2. quelle instruction représente le renvoi de la valeur ;
3. ce que contient la pile juste avant le retour ;
4. quelle doit être la séquence d’instructions générée.

Essayez ensuite :

```text
function answer() {
    return 1 + 2;
}
```

Suivez la pile pendant l’exécution des instructions générées.

## 3. Générer le code des expressions

Implémentez la génération de code pour les nœuds d’expression de base :

* les littéraux entiers ;
* la lecture de variables ;
* l’affectation de variables ;
* les opérateurs binaires.

Pour chaque nœud de l’AST, déterminez :

1. quelles instructions émettre ;
2. l’état de la pile avant le code généré ;
3. l’état de la pile après ce code.

Par exemple, pour :

```text
a + b
```

le code généré doit évaluer `a` et `b`, puis laisser leur résultat sur la pile.

Essayez avec :

```text
1 + 2
```

Puis essayez des expressions imbriquées. Servez-vous de la structure de l’AST pour déterminer l’ordre de génération des sous-expressions.

## 4. Variables et paramètres

Les fonctions peuvent avoir des paramètres. Considérez :

```text
function add(a, b) {
    return a + b;
}
```

Déterminez comment le code généré accède à `a` et à `b`. Implémentez la génération de code nécessaire pour lire des variables.

## 5. Instructions

Implémentez la génération de code pour :

* les instructions d’expression ;
* `return` ;
* `Print` ;
* les blocs.

Pour chaque instruction, déterminez si le code généré laisse une valeur sur la pile ou consomme la valeur qu’il produit.

Testez ensuite des fonctions qui comportent plusieurs instructions.

## 6. Opérateurs binaires

Implémentez la génération de code pour tous les opérateurs binaires pris en charge par le langage.

Commencez par tester ces expressions simples :

```text
1 + 2
1 - 2
2 * 3
6 / 2
1 < 2
1 <= 2
1 = 2
1 > 2
1 >= 2
```

Testez ensuite des expressions imbriquées. Pour chaque opérateur, vérifiez la transformation attendue de la pile.

## 7. Affectations

Implémentez l’affectation de variables. Déterminez comment les variables doivent être représentées par la machine à pile abstraite et comment les affectations influent sur le code généré.

Essayez par exemple :

```text
function f() {
    a := 1;
    return a;
}
```

et :

```text
function f() {
    a := 1;
    a := a + 2;
    return a;
}
```

Suivez l’état de la pile et des variables pendant l’exécution des instructions générées.

# Maîtrise

## 8. Contrôle de flux

Implémentez la génération de code pour :

```text
if expression then {
    ...
}
```

Le code généré doit évaluer la condition et n’exécuter le corps que lorsque la condition a la valeur appropriée.

Représentez le contrôle de flux à l’aide des instructions de saut conditionnel et inconditionnel de la machine abstraite.

Avant l’implémentation, dessinez la séquence d’instructions d’un petit exemple, par exemple :

```text
function positive(a) {
    if a > 0 then {
        Print "positive";
    }
}
```

Faites attention à l’emplacement nécessaire des étiquettes et des cibles de saut.
