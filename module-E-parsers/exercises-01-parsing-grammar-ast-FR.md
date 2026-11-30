# Exercices d’analyse syntaxique : dessiner des AST

Dans ces exercices, vous vous entraînerez à analyser du code en construisant à la main des arbres syntaxiques abstraits (AST).

Une grammaire décrivant un petit sous-ensemble de la syntaxe de Pharo vous est fournie. Pour chaque programme, analysez-le selon la grammaire et **dessinez son AST sur papier**.

N’évaluez pas les expressions. Le but est de déterminer la structure imposée par la grammaire.

## Lire la grammaire

La grammaire utilise une notation proche de la **BNF (Backus–Naur Form)**. Chaque règle définit la manière de former une construction syntaxique.

Par exemple :

```text
Assignment ::= Variable ':=' Expression
```

Cela signifie qu’une `Assignment` est composée d’une `Variable`, suivie du jeton `:=`, puis d’une `Expression`.

Dans cette grammaire :

```text
A ::= B C
```

signifie que `A` est composé de `B` suivi de `C`.

```text
A ::= B | C
```

signifie que `A` peut être `B` ou `C`.

```text
A+
```

signifie **une occurrence ou plus** de `A`.

```text
A?
```

signifie que `A` est **facultatif**.

Les parenthèses regroupent des éléments. Par exemple, `(KeywordPart Binary)+` signifie une ou plusieurs paires formées d’un `KeywordPart` suivi d’un `Binary`.

Les noms tels que `Expression` et `Binary` renvoient à d’autres règles de la grammaire. Les symboles entre guillemets, tels que `':='`, `'('` et `'['`, désignent directement ces jetons dans le programme source.

Certaines règles se référencent elles-mêmes. Par exemple :

```text
Unary ::= Unary UnarySelector
        | Primary
```

signifie qu’un `Unary` est soit un `Primary`, soit un `Unary` plus petit suivi d’un sélecteur supplémentaire. Ainsi, `3 factorial factorial` est le message unaire `3 factorial`, suivi de `factorial`.

## Grammaire

La grammaire suivante décrit le sous-ensemble de Pharo utilisé dans ces exercices. Elle comporte une règle pour chaque niveau de priorité, de la priorité la plus faible à la plus forte : affectation, messages à mots-clés, messages binaires, messages unaires, puis expressions primaires.

```text
Expression ::= Assignment
             | Keyword

Assignment ::= Variable ':=' Expression

Keyword    ::= Binary (KeywordPart Binary)+
             | Binary

Binary     ::= Binary BinarySelector Unary
             | Unary

Unary      ::= Unary UnarySelector
             | Primary

Primary    ::= Variable
             | Literal
             | Block
             | '(' Expression ')'

Block      ::= '[' (BlockArgument+ '|')? Expression? ']'

BlockArgument ::= ':' Variable

Literal    ::= Integer | String | 'true' | 'false' | 'nil'
```

Les jetons sont :

```text
Variable       ::= identifier            e.g. answer, x
UnarySelector  ::= identifier            e.g. factorial, size
KeywordPart    ::= identifier ':'        e.g. at:, put:
BinarySelector ::= '+' | '-' | '*' | '/' | '=' | '<' | '>' | '<=' | '>='
```

Chaque règle précise les éléments de son niveau de priorité :

* le récepteur d’un message unaire est une expression primaire ou un autre message unaire ;
* le récepteur et l’argument d’un message binaire sont des messages unaires ; le récepteur peut aussi être un autre message binaire ;
* le récepteur et les arguments d’un message à mots-clés sont des messages binaires ;
* les parenthèses repartent de `Expression` : c’est le seul moyen d’insérer une expression de priorité plus faible dans une expression de priorité plus forte.

## Nœuds de l’AST

Chaque règle de la grammaire construit un nœud de l’AST :

| Règle | Nœud AST |
|---|---|
| `Assignment` | `Assignment(variable, value)` |
| `Keyword` avec des parties à mots-clés | `Message(receiver, selector, arguments)` |
| `Binary` avec un sélecteur | `Message(receiver, selector, [argument])` |
| `Unary` avec un sélecteur | `Message(receiver, selector, [])` |
| `Block` | `Block(arguments, body)` |
| `Variable` | `Variable(name)` |
| `Integer`, `String` | `Integer(value)`, `String(value)` |
| `true`, `false`, `nil` | `Boolean(value)`, `Nil` |

Les alternatives `Keyword ::= Binary`, `Binary ::= Unary`, `Unary ::= Primary` et `Primary ::= '(' Expression ')'` ne créent pas de nœud : elles renvoient le nœud de la règle interne.

Les trois types de messages construisent le même nœud `Message` :

```text
Message
    receiver
    selector
    arguments
```

Par exemple, `array at: 3 put: 42` construit un seul message dont le sélecteur est `at:put:` et qui possède deux arguments.

# Comprendre le sujet

## Exercice 1 — Littéraux

Dessinez la dérivation de la grammaire et l’AST de :

```smalltalk
42
```

---

## Exercice 2 — Variables et messages unaires

Dessinez la dérivation et l’AST de :

```smalltalk
answer factorial
```

---

## Exercice 3 — Messages binaires

Dessinez la dérivation et l’AST de :

```smalltalk
3 + 4
```

Notez que `+` est un **message binaire**, et non une opération arithmétique intégrée à la grammaire.

---

## Exercice 4 — Messages unaires et binaires

Dessinez la dérivation et l’AST de :

```smalltalk
3 factorial + 2
```

Déterminez quelle expression est le récepteur de `+`.

---

## Exercice 5 — Messages à mots-clés

Dessinez la dérivation et l’AST de :

```smalltalk
array at: 3
```

Identifiez le récepteur, le sélecteur et l’argument du message.

---

## Exercice 6 — Plusieurs arguments à mots-clés

Dessinez la dérivation et l’AST de :

```smalltalk
array at: 3 put: 42
```

Le sélecteur du message est :

```text
at:put:
```

Le message possède deux arguments.

---

## Exercice 7 — Priorité des messages

Dessinez la dérivation et l’AST de :

```smalltalk
object size + 1
```

À l’aide de la grammaire, déterminez si l’expression est analysée comme `object size` suivi de `+ 1`, ou autrement.

---

## Exercice 8 — Parenthèses

Dessinez la dérivation et l’AST de :

```smalltalk
(1 + 2) * 3
```

Comparez cette structure à celle de :

```smalltalk
1 + 2 * 3
```

C’est la grammaire, et non les règles habituelles de priorité arithmétique, qui détermine la structure.

---

## Exercice 9 — Affectation

Dessinez la dérivation et l’AST de :

```smalltalk
result := 3 + 4
```

Le membre gauche est une variable, et le membre droit est une expression.

# Pour les curieux

## Exercice 10 — Blocs

Dessinez la dérivation et l’AST de :

```smalltalk
[ 1 + 2 ]
```

L’expression entre crochets constitue le corps du bloc.

---

## Exercice 11 — Blocs avec arguments

Dessinez la dérivation et l’AST de :

```smalltalk
[ :x | x + 1 ]
```

Votre AST doit représenter :

* l’argument du bloc `x` ;
* le corps du bloc ;
* le message binaire `+`.
