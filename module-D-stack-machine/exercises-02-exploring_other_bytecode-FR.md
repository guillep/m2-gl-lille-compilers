# TP : explorer le bytecode à pile avec Compiler Explorer

**Durée :** 2 heures  
**Outil :** [Compiler Explorer (Godbolt)](https://godbolt.org/)  
**Niveau :** Master — Construction de compilateurs

## Objectifs

À la fin du TP, vous devriez savoir reconnaître une VM à pile d’opérandes, lire du bytecode simple et raisonner sur la pile, relier les constructions source aux instructions, comparer le bytecode de plusieurs compilateurs et langages, rechercher des instructions inconnues dans la documentation officielle, comparer des VM à pile réelles, et comprendre que plusieurs langages peuvent cibler la même VM tout en produisant des bytecodes différents.

## 1. Contexte

Dans le TP précédent, vous avez étudié cette petite machine à pile abstraite :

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

Elle possède une pile d’opérandes et aucun registre. Plusieurs VM largement utilisées sont également fondées sur une **pile d’opérandes**. Vous en étudierez trois :

| Langage source | Cible | VM |
|---|---|---|
| Java | Bytecode JVM | Java Virtual Machine |
| Kotlin | Bytecode JVM | Java Virtual Machine |
| C# | CIL | Common Intermediate Language .NET |
| C / Rust | WebAssembly | Machine virtuelle WebAssembly |

Utilisez Compiler Explorer pour examiner le code produit par de vrais compilateurs.

> **Important :** ce TP porte sur l’exécution sur pile, et non sur LLVM IR, l’assembleur natif ou d’autres représentations intermédiaires fondées sur des registres.

## 2. Commencer avec Compiler Explorer

Ouvrez https://godbolt.org/. Pour chaque expérience : choisissez le langage source, un compilateur approprié et la cible correspondant à la VM ; gardez le programme court ; lisez le bytecode de haut en bas ; recherchez les instructions inconnues dans la **documentation officielle de la VM**. Lorsque c’est possible, activez les options qui rendent le code plus lisible.

## 3. Stratégie conseillée

N’essayez pas de comprendre chaque instruction. L’objectif est de savoir :

> **lire une séquence de bytecode à pile, reconstruire le comportement de la pile et étudier les instructions inconnues à l’aide de la spécification de la VM.**

Pour une séquence compliquée, commencez par isoler les opérations essentielles :

```text
charger une valeur
empiler une constante
effectuer une opération
sauter
appeler
retourner
```

# Comprendre le sujet

## Exercice 1 — Java → JVM : arithmétique

**Environ 20 minutes.** Compilez en bytecode JVM (JDK 25.0.1) :

```java
class Main {
    static int func(int x, int y) {
        return (x + 2) * y;
    }
}
```

### 1.1 Examiner le bytecode

Trouvez le bytecode de `func`. Identifiez comment accéder à `x` et `y`, empiler `2`, effectuer l’addition et la multiplication, puis renvoyer le résultat. Repérez les opérations de chargement, constante, addition, multiplication et retour. Les noms d’instructions peuvent d’abord vous être inconnus.

### 1.2 Suivre la pile

Avec `x = 3` et `y = 5`, dessinez la pile après chaque instruction pertinente, jusqu’au retour :

```text
initiale :       [...]
charger x :      [..., 3]
empiler 2 :      [..., 3, 2]
...
```

### 1.3 Comparer à la machine abstraite

Quelles instructions JVM jouent approximativement le rôle de `PUSH 2`, `ADD`, `MUL` et du retour ? Complétez :

| Machine abstraite | JVM |
|---|---|
| `PUSH 2` | ? |
| `ADD` | ? |
| `MUL` | ? |
| retour | ? |

### 1.4 Étudier les constantes

La JVM possède plusieurs instructions pour charger une constante entière. Étudiez celles utilisées pour les valeurs 0, 9, 100 et 9999. Pourquoi une VM réelle fournirait-elle plusieurs instructions plutôt qu’un unique `PUSH k` ?

### 1.5 Documentation

Consultez la **spécification officielle de la JVM** et vérifiez le comportement sur la pile d’au moins deux instructions. Pour chaque instruction, notez :

```text
Instruction :
Pile avant :
Pile après :
Rôle :
```

# Maîtrise

## Exercice 2 — Java → JVM : contrôle de flux et instructions spéciales

**Environ 25 minutes.** Étudiez :

```java
class Main {
    static int abs(int x) {
        if (x < 0)
            return -x;
        else
            return x;
    }
}
```

### 2.1 Structure de contrôle de flux

Trouvez le bytecode du `if (x < 0) ... else ...`. Identifiez la comparaison, le branchement conditionnel, les deux branches, les instructions de retour et les éventuels sauts inconditionnels. Dessinez un graphe simplifié :

```text
             [condition]
              /       \\
         négatif    non négatif
             |           |
             v           v
          retour       retour
```

### 2.2 Suivre les deux chemins

Suivez la pile pour `x = -5`, puis pour `x = 5`. À chaque branchement, quel élément se trouve au sommet de la pile quand la condition est évaluée ?

### 2.3 Cohérence de la pile aux jonctions

Pourquoi la pile doit-elle avoir une forme valide et compatible lorsque plusieurs chemins de contrôle rejoignent le même point ? Expliquez ce qui poserait problème si un chemin arrivait avec `[... , valeur]` et l’autre avec `[...]`.

### 2.4 Archéologie du bytecode : `new`, `dup` et appels de méthode

Compilez :

```java
class Main {
    static String hello() {
        return new String("hello");
    }
}
```

Vous pourriez voir des instructions moins évidentes que `iload`, `iadd`, `imul`, `ireturn`, par exemple `new`, `dup`, `invokespecial`, `areturn`. Choisissez **une instruction inconnue** et consultez la spécification JVM. Déterminez son rôle, ce qu’elle consomme et produit sur la pile, pourquoi elle est nécessaire ici et pourquoi `PUSH` ne suffit pas.

```text
Instruction :
Rôle :
Pile avant :
Pile après :
Pourquoi est-elle nécessaire ?
```

## Exercice 3 — Java et Kotlin : même JVM, compilations différentes

**Environ 20 minutes.** Question étudiée :

> **Deux langages ciblant la même VM génèrent-ils le même bytecode ?**

Comparez ces deux programmes compilés en bytecode JVM avec Compiler Explorer.

```java
class Main {
    static int f(int x, int y) {
        return (x + 2) * y;
    }
}
```

```kotlin
fun f(x: Int, y: Int): Int {
    return (x + 2) * y
}
```

### 3.1 Comparer le bytecode

Pour Java et Kotlin, comparez le chargement de `x`, de `y` et de `2`, l’addition, la multiplication et le retour. Les bytecodes sont-ils identiques ? Si ce n’est pas le cas, quelles parties diffèrent ?

### 3.2 Comparer l’ordre d’évaluation

Avec `x = 3`, `y = 5`, suivez l’évolution de la pile pour les deux compilateurs. L’ordre est-il le même ? Est-il conceptuellement de la forme suivante ?

```text
[... , x, 2]
[... , x + 2]
[... , x + 2, y]
[... , (x + 2) * y]
```

### 3.3 Exemple plus intéressant

Comparez les versions Java et Kotlin de `max` :

```java
class Main {
    static int max(int x, int y) {
        return x > y ? x : y;
    }
}
```

```kotlin
fun max(x: Int, y: Int): Int =
    if (x > y) x else y
```

Examinez les bytecodes et répondez : les sources ont-elles la même structure ? Le bytecode conserve-t-il cette différence ? Comment la condition est-elle représentée ? Quelles instructions font la comparaison et sélectionnent l’une des deux valeurs ?

### 3.4 Compilateur ou langage ?

Si Java et Kotlin produisent un bytecode différent, choisissez la meilleure explication et justifiez-la :

```text
A. La JVM exige un bytecode différent pour chaque langage.
B. Java et Kotlin utilisent des JVM différentes.
C. Des compilateurs différents peuvent traduire la même sémantique source
   en séquences d’instructions JVM valides différentes.
D. Le bytecode JVM représente directement le langage source.
```

# Pour les curieux

## Exercice 4 — Un langage JVM moins familier

Si vous terminez en avance, essayez **Clojure**, un autre langage JVM dont la compilation est différente. Implémentez l’équivalent de `(x + 2) * y` et examinez son bytecode.

Le code est-il aussi simple que celui de Java/Kotlin ? S’il est nettement plus complexe, recherchez si cela vient de l’environnement d’exécution, de la représentation des fonctions, des fonctionnalités dynamiques, du boxing, des appels de méthode ou de la stratégie du compilateur. N’étudiez pas chaque instruction : choisissez **une différence intéressante**.

## Exercice 5 — C → WebAssembly

**Environ 20 minutes. Utilisez C + WebAssembly clang.** WebAssembly suit un modèle d’exécution à pile, tout en proposant aussi des variables locales. Compilez :

```c
int f(int x, int y)
{
    return (x + 2) * y;
}
```

### 5.1 Identifier les instructions

Identifiez les instructions WebAssembly pour accéder à `x` et `y`, empiler `2`, additionner, multiplier et retourner. Vous pourriez voir `local.get`, `i32.const`, `i32.add`, `i32.mul`. Décrivez leur effet sur la pile.

### 5.2 Suivre la pile

Avec `x = 3`, `y = 5`, suivez la pile WebAssembly jusqu’au résultat. Par exemple, `local.get x` produit conceptuellement `[... , 3]`.

### 5.3 Comparer plusieurs VM

Comparez les instructions JVM et WebAssembly pour `(x + 2) * y` :

| Opération | JVM | WebAssembly |
|---|---|---|
| Charger `x` | | |
| Empiler `2` | | |
| Additionner | | |
| Charger `y` | | |
| Multiplier | | |
| Retourner | | |

### 5.4 Contrôle de flux WebAssembly

Étudiez la représentation des boucles à partir de :

```c
int sum_to(int n)
{
    int sum = 0;
    while (n > 0) {
        sum += n;
        n--;
    }
    return sum;
}
```

Compilez en WebAssembly et repérez `block`, `loop`, `br`, `br_if`. Vous n’avez pas besoin de comprendre tout le bytecode. Où se trouve la boucle ? Quelle instruction revient au début ? Laquelle sort ou continue conditionnellement ? En quoi cette représentation diffère-t-elle des sauts conditionnels JVM ?

## Exercice 6 — Archéologie du bytecode

**Environ 10 minutes.** Revenez à l’une des VM étudiées. Choisissez une instruction mal comprise ou dont la présence semble étrange, comme un `dup` ou un `pop` inattendu. Exemples :

```text
JVM : invokedynamic, invokespecial, checkcast, getstatic
WebAssembly : block, br_if, local.tee, i32.wrap_i64
```

À l’aide de la documentation officielle, choisissez une instruction et expliquez : son rôle ; ce qu’elle consomme et produit sur la pile ; pourquoi le compilateur l’a générée ; si notre petite machine abstraite pourrait la représenter, et sinon ce qu’il faudrait ajouter.

```text
Rôle :
Pile avant :
Pile après :
Pourquoi le compilateur l’a-t-il générée ?
Que faudrait-il ajouter à notre machine ?
```

## Discussion finale — Qu’avons-nous appris ?

**Environ 10 minutes.** Discutez des questions suivantes.

### 1. Pourquoi des machines à pile ?

Pourquoi concevoir une VM avec une pile d’opérandes ? Considérez l’encodage des instructions, la simplicité, la portabilité, l’implémentation du compilateur, l’interprétation, la vérification et l’exécution.

### 2. Même idée, jeux d’instructions différents

La JVM et WebAssembly reposent toutes deux sur une exécution à pile, mais leurs instructions diffèrent. Pourquoi n’existe-t-il pas un jeu universel unique d’instructions pour machines à pile ?

### 3. Même VM, langages différents

Java et Kotlin ciblent la JVM. Pourquoi leur bytecode n’est-il pas nécessairement identique ? Qu’est-ce que cela indique sur le rôle d’un compilateur ?

### 4. Informations sur le code source

Pour le programme `return (x + 2) * y;`, quelles informations restent visibles dans le bytecode JVM, et lesquelles ont disparu ? Pensez aux opérations arithmétiques, au contrôle de flux, aux types, à la mise en forme, aux noms de variables et à la structure source de l’expression.

### 5. Retour à notre machine abstraite

Comparez notre machine (`PUSH`, `POP`, `DUP`, `SWAP`, `ADD`, `SUB`, `MUL`, `MOD`, `EQ`, `LT`, `LABEL`, `JUMP`, `JUMP_IF_ZERO`) à une vraie VM comme la JVM. Pourquoi cette dernière a-t-elle besoin de bien plus d’instructions ? Quels types d’opérations manquent à notre machine ?
