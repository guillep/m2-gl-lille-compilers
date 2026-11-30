# Explorer la grammaire et l’AST

Dans cet exercice, vous explorerez les grammaires et les arbres d’analyse syntaxique avec SmiLang. SmiLang est un petit langage de programmation qui prend principalement en charge les petits entiers. Il possède une grammaire GLR définie et un analyseur généré automatiquement à partir de cette grammaire.

La grammaire est disponible dans :

```smalltalk
SmiParser class >> #definitionComment
```

Lisez-la avant de commencer les exercices.

L’analyseur est accessible ainsi :

```smalltalk
SmiParser parse: 'aSmiProgram'
```

Il analyse un programme et renvoie son AST.

Votre objectif est de comprendre la relation entre :

```text
programme source → grammaire → AST
```

Vous n’implémenterez pas l’analyseur. Vous utiliserez plutôt la grammaire et l’analyseur généré pour étudier le langage et la représentation de son AST.

# Comprendre le sujet

## 1. Explorer la grammaire

Commencez par lire la grammaire dans `SmiParser class >> #definitionComment`.

Identifiez :

* la règle racine de la grammaire ;
* la règle qui décrit un programme complet ;
* les règles qui décrivent les fonctions ;
* les règles qui décrivent les paramètres et les blocs ;
* les différents types d’instructions ;
* les différents types d’expressions ;
* les règles utilisées pour les listes ;
* les opérateurs binaires et leur priorité.

Suivez en particulier la grammaire depuis :

```text
Program
```

jusqu’aux expressions.

Dessinez ces dépendances sous la forme d’une petite carte de grammaire. Par exemple :

```text
Program
  ↓
FunctionList
  ↓
Function
  ↓
ParameterList + Block
           ↓
      StatementList
           ↓
       Statement
           ↓
       Expression
```

Ne supposez pas que chaque règle de grammaire correspond à un nœud d’AST. Certaines règles organisent la syntaxe, tandis que les actions sémantiques déterminent les nœuds réellement créés. C’est, par exemple, ce qui se passe avec les messages dans la grammaire de Pharo étudiée dans l’exercice précédent.

### Que peut-on trouver au niveau supérieur ?

Examinez attentivement les règles `Program` et `FunctionList`.

Déterminez lesquels des éléments suivants sont des programmes complets valides :

```text
function foo() {
}
```

```text
function foo() {
    return 1;
}
```

```text
1;
```

```text
a := 1;
```

```text
foo();
```

Expliquez votre réponse en suivant les règles de la grammaire, sans commencer par essayer les exemples.

Identifiez en particulier la règle qui détermine ce qui peut se trouver au niveau supérieur d’un programme.

Utilisez ensuite l’analyseur pour vérifier vos prédictions.

## 2. Fonctions

Explorez maintenant la structure découverte dans la grammaire.

Écrivez des programmes comprenant :

* une fonction sans paramètre ;
* une fonction avec un paramètre ;
* une fonction avec plusieurs paramètres ;
* plusieurs fonctions.

Analysez chaque programme et examinez l’AST obtenu.

Identifiez la contribution des règles suivantes à l’AST :

```text
Program
FunctionList
Function
ParameterList
Block
StatementList
```

Observez les parties de l’AST qui contiennent des listes.

Pour chaque exemple, dessinez l’AST sur papier et comparez-le au code source.

## 3. Instructions

Explorez les différents types d’instructions pris en charge par le langage.

Écrivez des fonctions qui contiennent :

* une instruction composée d’une expression ;
* une instruction `return` ;
* une instruction `if` ;
* une instruction `Print` ;
* plusieurs instructions dans le même bloc.

Pour chaque programme, déterminez quelles constructions d’instruction produisent leur propre nœud AST.

Comparez en particulier les AST de :

```text
a;
```

```text
return a;
```

et :

```text
if a then {
    return b;
}
```

Reliez chaque construction à la production `Statement` correspondante dans la grammaire.

## 4. Expressions

Explorez les différentes formes d’expression.

Écrivez un exemple de chaque forme en utilisant :

* des littéraux entiers ;
* la lecture de variables ;
* l’affectation de variables ;
* des opérateurs binaires ;
* des appels de fonction ;
* la création de tableaux ;
* la lecture d’éléments d’un tableau ;
* l’écriture d’éléments dans un tableau ;
* la taille (`size`) d’un tableau.

Examinez l’AST de chaque exemple et identifiez la production grammaticale correspondante.

Pour chaque expression, prédisez d’abord quelle production s’appliquera, puis vérifiez votre prédiction avec l’analyseur.

## 5. Opérateurs binaires

Utilisez des expressions qui comportent plusieurs opérateurs, par exemple :

```text
1 + 2 * 3
```

et :

```text
1 * 2 + 3
```

Explorez ensuite des expressions contenant des opérateurs de comparaison.

Pour chaque expression :

1. dessinez l’AST ;
2. identifiez l’opérateur racine ;
3. identifiez ses sous-arbres gauche et droit ;
4. déterminez l’effet des déclarations de priorité dans la grammaire sur l’AST.

Étudiez aussi l’associativité avec des expressions telles que :

```text
1 + 2 + 3
```

et :

```text
1 - 2 - 3
```

Comparez vos prédictions aux AST générés.

# Pour les curieux

## 6. Tableaux

Explorez les constructions liées aux tableaux :

```text
Array[10];
a[3];
a[3] := 42;
a.size;
```

Dessinez les AST obtenus et identifiez les productions grammaticales correspondantes.

Combinez ensuite ces constructions dans des expressions plus grandes. Étudiez par exemple :

* un index de tableau qui est lui-même une expression ;
* l’affectation d’un tableau à une variable ;
* l’affectation du résultat d’une expression à un élément de tableau ;
* l’utilisation de `size` dans une expression plus grande.

## 7. Appels de fonction

Explorez les appels suivants :

```text
foo()
foo(a)
foo(a, b)
foo(1 + 2, a)
```

Déterminez comment `ExpressionList` est représentée dans l’AST.

Étudiez ensuite les appels imbriqués et ceux dont les arguments contiennent des expressions binaires.

## 8. Combiner les constructions

Écrivez plusieurs petites fonctions qui combinent les constructions précédentes.

Pour chaque programme :

1. prédisez la structure pertinente de l’AST à partir de la grammaire ;
2. analysez le programme ;
3. examinez l’AST généré ;
4. comparez le résultat à votre prédiction.

Ajoutez des exemples qui combinent :

* des affectations et des expressions binaires ;
* des appels de fonction et des expressions binaires ;
* des tableaux et des affectations ;
* des instructions `if` et des blocs ;
* des expressions imbriquées ;
* plusieurs fonctions dans un même programme.

## 9. Grammaire ↔ AST

Enfin, choisissez deux ou trois AST produits par vos programmes.

Pour chaque AST :

1. identifiez la construction source représentée par chaque nœud ;
2. identifiez la règle grammaticale qui a produit cette construction ;
3. identifiez les règles grammaticales qui ne correspondent pas directement à un nœud AST ;
4. identifiez comment les fonctions, paramètres, instructions et arguments sont représentés sous forme de listes ;
5. identifiez comment la priorité des opérateurs dans la grammaire se reflète dans la structure de l’arbre.

À la fin de l’exercice, vous devriez pouvoir parcourir les deux sens :

```text
code source → grammaire → AST
AST → construction grammaticale → code source
```

En particulier, vous devriez pouvoir déterminer **quels programmes sont syntaxiquement valides en lisant la grammaire**, plutôt que de découvrir le langage uniquement par essais et erreurs.
