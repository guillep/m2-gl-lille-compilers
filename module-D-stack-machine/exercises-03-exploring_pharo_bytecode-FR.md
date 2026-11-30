# Explorer le bytecode de Pharo 13

Dans cet exercice, nous allons découvrir comment Pharo 13 traduit le code source Pharo en bytecode.

Nous utiliserons directement `OpalCompiler` depuis un Playground, puis examinerons le code compilé obtenu.

## Compiler et examiner du code

`OpalCompiler` peut compiler une méthode ou, lorsque le mode script est activé, une expression.

### Compiler une expression

Par défaut, le mode script est **désactivé** :

```smalltalk
OpalCompiler new isScripting
```

renvoie `false`.

Pour compiler une expression, activez le mode script avec `isScripting: true`.

Par exemple, pour examiner le code généré pour l’expression `1 + 1`, exécutez :

```smalltalk
(OpalCompiler new
    isScripting: true;
    compile: '1 + 1') inspect
```

### Compiler une méthode

Lorsque le mode script est désactivé, le compilateur attend une définition de méthode. Comme `isScripting` vaut `false` par défaut, une méthode peut être compilée directement ainsi :

```smalltalk
(OpalCompiler new
    compile: 'answer
        ^42') inspect
```

Vous pouvez aussi désactiver explicitement le mode script :

```smalltalk
(OpalCompiler new
    isScripting: false;
    compile: 'answer
        ^42') inspect
```

Pour les exercices ci-dessous :

* utilisez `isScripting: true` pour compiler une expression ;
* utilisez directement `compile:` pour compiler une méthode.

Le résultat peut être examiné avec `inspect`.

L’inspecteur propose plusieurs vues utiles, notamment :

* le code source ;
* le bytecode ;
* la correspondance entre le bytecode et le code source ;
* les littéraux de la méthode ;
* les arguments et les variables temporaires.

Votre tâche consiste à explorer ces vues et à déduire comment les différentes constructions de Smalltalk sont représentées.

Observez en particulier :

* la représentation des constantes et des littéraux ;
* l’accès aux arguments et aux variables temporaires ;
* la représentation des affectations ;
* l’apparence des envois de messages dans le bytecode ;
* la création des blocs ;
* la façon dont les blocs accèdent aux variables de leur contexte englobant ;
* ce qui se passe avec des opérateurs tels que `+` et `*`.

L’objectif n’est pas de mémoriser les instructions du bytecode. Servez-vous plutôt du compilateur et de l’inspecteur pour découvrir le lien entre le **code source Smalltalk** et le **bytecode Pharo**.

---

# Comprendre le sujet

## 1. Une méthode minimale

Compilez et examinez :

```smalltalk
answer
    ^42
```

Puis compilez et examinez :

```smalltalk
answer
    ^self
```

Comparez les deux méthodes.

Répondez :

* Quel bytecode est généré dans chaque cas ? `returnSelf` | `returnTop`
* Où apparaît `42` ? `pushConstant 42`
* Comment `self` est-il représenté ? `returnSelf`
* Quelle est la différence entre accéder à `self` et accéder à un littéral ? `self` est chargé par une primitive et renvoyé directement au moyen d’un bytecode spécial.

---

## 2. Littéraux

Compilez et examinez chacun des exemples suivants :

```smalltalk
answer
    ^42
```
constante

```smalltalk
answer
    ^3.14
```
constante

```smalltalk
answer
    ^'hello'
```

constante

```smalltalk
answer
    ^#hello
```

constante

Observez en particulier la **table des littéraux**.

Répondez :

* Quelles valeurs apparaissent comme littéraux ? Elles y apparaissent toutes.
* Comment le bytecode y accède-t-il ? Avec `pushConstant <index>`.
* Les nombres, les chaînes et les symboles sont-ils représentés de la même façon ? Oui.

---

## 3. Variables temporaires

Compilez et examinez :

```smalltalk
answer
    | x |
    x := 42.
    ^x
```

Puis :

```smalltalk
answer
    | x y |
    x := 42.
    y := 23.
    ^x + y
```

Identifiez :

* les variables temporaires ;
* les bytecodes qui leur affectent une valeur ;
* les bytecodes qui lisent leur valeur.

Répondez :

* Les noms `x` et `y` apparaissent-ils dans le bytecode ?
* Comment le bytecode identifie-t-il chaque variable temporaire ?
* Quelle différence y a-t-il entre lire et écrire une variable temporaire ?

---

## 4. Arguments et variables temporaires

Compilez et examinez :

```smalltalk
copy: x
    | y |
    y := x.
    ^y
```

Puis :

```smalltalk
copy: x
    | y |
    y := 42.
    ^x
```

Comparez les représentations de `x` et de `y`.

Répondez :

* Comment les arguments sont-ils représentés ?
* Comment les variables temporaires sont-elles représentées ?
* Utilisent-ils des instructions de bytecode différentes ?
* Peut-on déterminer leur position à partir du bytecode ?

---

## 5. Affectations

Compilez et examinez :

```smalltalk
answer
    | x |
    x := 10.
    ^x
```

Puis :

```smalltalk
answer
    | x |
    x := 10.
    x := 20.
    ^x
```

Étudiez la correspondance entre le code source et le bytecode.

Répondez :

* Quelles instructions correspondent à chaque affectation ?
* Que devient `10` après l’affectation ?
* Que devient `20` ?
* Comment la valeur finale de `x` est-elle obtenue ?

Essayez de décrire, en termes de machine à pile, ce qui se passe lors de l’exécution de :

```smalltalk
x := 10
```

---

## 6. Les opérateurs sont des messages

Compilez et examinez :

```smalltalk
answer
    ^3 + 4
```

Puis :

```smalltalk
answer
    ^3 - 4
```

```smalltalk
answer
    ^3 * 4
```

```smalltalk
answer
    ^3 < 4
```

Enfin :

```smalltalk
answer
    ^3 + 4 * 5
```

À l’aide du bytecode et de la correspondance avec le code source, déterminez :

* Quelle instruction de bytecode représente `+` ?
* Laquelle représente `*` ?
* Où se trouvent les sélecteurs ?
* Existe-t-il une instruction de bytecode spécifiquement dédiée à l’addition ?
* Que se passe-t-il pour `3` et `4` avant l’envoi du message `#+` ?

Examinez ensuite la méthode existante :

```smalltalk
SmallInteger >> #+
```

Comparez-la au bytecode généré pour :

```smalltalk
3 + 4
```

L’objectif est de découvrir le lien entre :

```smalltalk
a + b
```

et l’envoi du message :

```text
#+
```

---

# Pour les curieux : défi supplémentaire — Trouver un exemple dans Pharo

Jusqu’ici, tous les exemples étaient volontairement très courts.

Trouvez maintenant une **méthode existante dans Pharo 13** qui contient :

1. au moins deux variables temporaires ;
2. un bloc ;
3. une variable de la méthode utilisée à l’intérieur du bloc ;
4. une opération arithmétique ;
5. au moins un message envoyé à `self`.

Utilisez les outils de recherche de méthodes de Pharo pour trouver un exemple adapté (Maj + Entrée).

Examinez la méthode et consignez :

* son code source ;
* ses variables temporaires ;
* ses littéraux ;
* ses envois de messages ;
* la création du bloc ;
* les accès aux variables capturées ;
* le retour.
