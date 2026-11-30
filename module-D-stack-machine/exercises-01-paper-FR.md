# Machine à pile abstraite — Jeu d’instructions et exercices

Pour chaque exercice :

* le contenu initial de la pile d’opérandes est indiqué explicitement ;
* le programme doit fonctionner pour **toutes les piles initiales valides**, et pas seulement pour l’exemple ;
* le résultat final doit se trouver sur la pile ;
* pour les variables, empiler la valeur d’une variable `a` peut s’écrire avec l’instruction `PUSH a`. Vous ne pouvez utiliser que les variables indiquées dans chaque exercice ; elles sont en lecture seule.

---

# Machine abstraite

La machine se compose d’une **pile d’opérandes** unique et d’un compteur de programme.

Elle ne possède **pas de mémoire** ; il n’y a donc pas d’instructions `LOAD` ou `STORE`.

La pile est représentée avec son **sommet à droite**.

Par exemple :

```text
[3, 5, 7]
```

signifie que `7` se trouve au sommet de la pile.

Sauf indication contraire, un programme doit laisser son résultat sur la pile.

Les booléens sont représentés ainsi :

* `0` = faux ;
* `1` = vrai.

## Jeu d’instructions complet

La machine possède les instructions suivantes, décrites ci-dessous :

```text
PUSH k
POP
DUP
SWAP

ADD
SUB
MUL
MOD

EQ
LT

LABEL L
JUMP L
JUMP_IF_ZERO L
```

## Manipulation de la pile

| Instruction | Effet sur la pile | Description |
|---|---|---|
| `PUSH k` | `S → S, k` | Empile la constante `k`. |
| `POP` | `S, x → S` | Retire et abandonne l’élément au sommet. |
| `DUP` | `S, x → S, x, x` | Duplique l’élément au sommet. |
| `SWAP` | `S, x, y → S, y, x` | Échange les deux éléments du sommet. |

### Exemple

En partant de :

```text
[2, 5]
```

Après :

```text
PUSH 17
```

la pile devient `[2, 5, 17]`.

Après `POP`, elle devient `[2, 5]`.

Après `SWAP`, elle devient `[5, 2]`.

Après `DUP`, la pile est `[5, 2, 2]`.

---

## Arithmétique

Toutes les instructions arithmétiques binaires consomment les deux éléments au sommet.

| Instruction | Effet sur la pile | Description |
|---|---|---|
| `ADD` | `S, a, b → S, a+b` | Addition |
| `SUB` | `S, a, b → S, a-b` | Soustraction |
| `MUL` | `S, a, b → S, a×b` | Multiplication |
| `MOD` | `S, a, b → S, a mod b` | Reste de la division entière |

L’ordre est important pour `SUB` et `MOD`.

Par exemple :

```text
[10, 3]
SUB
```

produit `[7]`.

---

## Comparaison

| Instruction | Effet sur la pile | Description |
|---|---|---|
| `EQ` | `S, a, b → S, a=b` | Empile `1` si `a = b`, sinon `0`. |
| `LT` | `S, a, b → S, a<b` | Empile `1` si `a < b`, sinon `0`. |

Par exemple :

```text
PUSH 3
PUSH 7
LT
```

laisse `[1]` sur la pile.

On peut exprimer `a > b` par `b < a` : une instruction `GT` distincte est donc inutile.

---

## Contrôle de flux

### `LABEL L`

Définit une position nommée dans le programme. La notation `loop:` est un raccourci pour `LABEL loop`. Les étiquettes ne modifient pas la pile.

### `JUMP L`

Transfère inconditionnellement l’exécution vers l’étiquette `L`.

### `JUMP_IF_ZERO L`

Retire l’élément au sommet de la pile.

* Si sa valeur est `0`, l’exécution saute à `L`.
* Si sa valeur est non nulle, l’exécution continue avec l’instruction suivante.

Par exemple :

```text
PUSH condition
PUSH 0
EQ
JUMP_IF_ZERO else
PUSH 1
else:
...
```

implémente l’équivalent de :

```text
if (condition == 0){
    1
}
...
```

# Comprendre le sujet

## Niveau 1 — Programmation de base sur la pile

### Exercice 1 — Expression arithmétique

Écrivez un programme qui calcule :

```text
(a+b) * (c-2)
```

La pile initiale est vide : `[]`. `a`, `b` et `c` sont des variables.

```text
Données :

a = 1
b = 4
c = 3
INITIAL_STACK = []

RESULT = [5]
```

---

### Exercice 2 — Expression avec opérandes répétés

Écrivez un programme qui calcule :

```text
x^2+x
```

`x` se trouve au sommet de la pile.

Exemple :

```text
Données :

INITIAL_STACK = [5]

RESULT = [30]
```

---

### Exercice 3 — Expression plus complexe

Écrivez un programme qui calcule :

```text
(b-a)*(c+d)
```

`a` se trouve au sommet de la pile ; `b`, `c` et `d` sont des variables.

Exemple :

```text
Données :

b = 10
c = 4
d = 2
INITIAL_STACK = [3]

RESULT = [42]
```

---

### Exercice 4 — Expression booléenne

Écrivez un programme qui calcule :

```text
(a < b) AND (b < c)
```

`a`, `b` et `c` sont des variables.

N’utilisez que `EQ`, `LT` et les instructions de contrôle de flux. La pile finale doit contenir `0` ou `1`.

Exemples :

```text
[2, 5, 8] → [1]
[2, 8, 5] → [0]
```

```text
Données :
a = 2
b = 5
c = 8
INITIAL_STACK = []
RESULT = [1]
```

```text
Données :
a = 2
b = 8
c = 5
INITIAL_STACK = []
RESULT = [0]
```

---

## Niveau 2 — Conditionnelles

### Exercice 5 — Valeur absolue

Écrivez un programme qui calcule `|x|`, où `x` se trouve au sommet de la pile.

```text
INITIAL_STACK = [-7]   RESULT = [7]
INITIAL_STACK = [3]    RESULT = [3]
INITIAL_STACK = [0]    RESULT = [0]
```

**Pour rendre l’exercice plus intéressant :** pouvez-vous le faire sans multiplication ?

---

### Exercice 6 — Maximum de deux valeurs

Écrivez un programme qui calcule `max(a, b)`, où `a` se trouve au sommet de la pile et `b` est une variable.

```text
b = 17
INITIAL_STACK = [5]
RESULT = [17]
```

```text
b = 5
INITIAL_STACK = [17]
RESULT = [17]
```

---

### Exercice 7 — Fonction signe

Écrivez un programme qui calcule `signof(a)`, où `a` se trouve au sommet de la pile. Le résultat vaut `1` si `a` est positif, `-1` s’il est négatif et `0` s’il est nul.

```text
INITIAL_STACK = [5]   RESULT = [1]
INITIAL_STACK = [0]   RESULT = [0]
INITIAL_STACK = [-5]  RESULT = [-1]
```

---

### Exercice 8 — Calcul conditionnel

Écrivez un programme qui calcule :

```text
a+b si a < b
a-b sinon
```

`a` se trouve au sommet de la pile et `b` est une variable.

```text
b = 17
INITIAL_STACK = [5]
RESULT = [22]
```

```text
b = 5
INITIAL_STACK = [17]
RESULT = [12]
```

# Maîtrise — Pour les curieux

## Niveau 3 — Boucles

Les exercices suivants nécessitent de véritables boucles utilisant `LABEL`, `JUMP` et `JUMP_IF_ZERO`.

### Exercice 9 — Empiler les valeurs de N à 1

Écrivez un programme qui empile toutes les valeurs de N à 1, où `N` se trouve au sommet de la pile.

```text
INITIAL_STACK = [5]
RESULT = [5, 4, 3, 2, 1]
```

---

### Exercice 10 — Somme de 1 à n

Écrivez un programme qui calcule la somme de 1 à N, où `N` se trouve au sommet de la pile.

```text
INITIAL_STACK = [5]
RESULT = [15]
```

Car `1+2+3+4+5 = 15`.

**Conseil :** pouvez-vous réutiliser la solution de l’exercice précédent et placer un marqueur sur la pile ?

---

### Exercice 11 — Factorielle

Écrivez un programme qui calcule `N!`, où `N` se trouve au sommet de la pile et est toujours supérieur à 1 pour cet exercice.

```text
INITIAL_STACK = [5]
RESULT = [120]
```

Rappelez-vous que `N! = N*(N-1)!` et que `1! = 0`.

**Conseil :** pouvez-vous réutiliser la solution de l’exercice précédent ?

---

### Exercice 12 — Compter les zéros

Écrivez un programme qui calcule le nombre de zéros dans la pile.

Considérez qu’en bas de la pile se trouve une valeur non nulle `marker`, qui vous permet de savoir quand vous avez terminé.

```text
INITIAL_STACK = [marker, 0, 1, 12, 0, 27]
RESULT = [2]
```

**Conseil :** le marqueur au fond de la pile est utile. Comment pouvez-vous conserver le compteur ?
