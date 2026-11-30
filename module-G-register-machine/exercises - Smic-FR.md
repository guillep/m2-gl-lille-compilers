# Exercices : explorer le code machine fondé sur les registres

Dans ces exercices, vous utiliserez l’assembleur Cogit de la VM Pharo via `SmiCodeGenerator` afin d’étudier la traduction d’opérations entières simples en code machine. Vous utiliserez l’image Smi présentée dans le README principal.

Ce simulateur permet d’assembler les mêmes programmes pour différentes architectures (ISA) :

* AArch64 ;
* x64.

Le but n’est pas d’apprendre en détail ces langages d’assemblage. Utilisez plutôt le désassembleur et la documentation des architectures pour comprendre comment les mêmes opérations abstraites sont implémentées différemment.

Nous utiliserons uniquement :

* `MoveCq:R:`
* `MoveR:R:`
* `AddR:R:`
* `AddCq:R:`
* `SubR:R:`
* `SubCq:R:`
* `MulR:R:`
* `RetN:` avec l’argument `0`, qui revient sans retirer d’octet de la pile.

N’utilisez pas :

* le contrôle de flux ;
* les boucles ;
* les appels de fonction ;
* les pointeurs ;
* les structures ;
* les accès mémoire ;
* la division.

Seuls les registres `R0` à `R5` sont nécessaires.

---

# Comprendre le sujet

## 1. Constantes entières

Commencez par charger des constantes dans des registres :

```smalltalk
program := SmiCodeGenerator aarch64
    assemble: [ :asm |
        asm MoveCq: 10 R: R0.
        asm MoveCq: 20 R: R1.
        asm RetN: 0
    ].
```

### Tâches

1. Désassemblez le programme.
2. Exécutez-le et examinez `R0` et `R1`.
3. Modifiez les constantes.
4. Essayez des entiers positifs et négatifs.
5. Essayez zéro.

```smalltalk
program disassemble: 4.

runner := SmiRunner new.
runner run: program.
runner r0.
runner r1.
```

### Questions

* Comment une constante est-elle déplacée dans un registre ?
* Combien d’instructions machine sont générées ?
* Le code généré diffère-t-il entre AArch64 et x64 ?

---

## 2. Déplacements entre registres

Utilisez `MoveR:R:` pour copier une valeur d’un registre à un autre. Par exemple, écrivez un programme qui :

1. place `42` dans `R0` ;
2. copie `R0` dans `R1` ;
3. copie `R1` dans `R2`.

```smalltalk
program := SmiCodeGenerator aarch64
    assemble: [ :asm |
        asm MoveCq: 42 R: R0.
        asm MoveR: R0 R: R1.
        asm MoveR: R1 R: R2.
        asm RetN: 0
    ].
```

### Tâches

1. Exécutez le programme.
2. Examinez `R0`, `R1` et `R2`.
3. Désassemblez-le.
4. Recommencez pour x64.

### Questions

* Quelle instruction machine implémente `MoveR:R:` ?
* Un déplacement entre registres est-il identique pour les deux ISA ?
* L’opération abstraite correspond-elle exactement à une instruction machine ?

---

## 3. Addition de deux registres

Utilisez `AddR:R:` pour additionner les valeurs de deux registres.

Écrivez un programme qui calcule `7 + 5` et laisse le résultat dans un registre. Placez d’abord les deux opérandes dans des registres, puis effectuez l’addition.

### Tâches

1. Écrivez le programme.
2. Exécutez-le et vérifiez le résultat.
3. Désassemblez-le.
4. Recommencez avec l’autre ISA.

### Questions

* Quel registre contient le résultat ?
* Quel opérande est la destination ?
* Quel est le lien avec la convention RTL documentée à deux adresses ?
* Quelle instruction machine effectue l’addition ?
* Dans le modèle 2AC, un des registres est remplacé. Comment éviter cela et obtenir trois registres contenant respectivement 7, 5 et 12 ?

---

## 4. Addition avec une constante

Utilisez `AddCq:R:` et construisez des programmes qui calculent :

```text
10 + 3
100 + 25
7 + (-2)
```

Pour chaque programme : chargez la valeur initiale dans un registre, ajoutez la constante, exécutez le programme, examinez le résultat et désassemblez-le.

### Questions

* Quelle est la différence entre `AddCq:R:` et `AddR:R:` ?
* L’ISA cible possède-t-elle une forme immédiate de l’instruction d’addition ?
* La constante est-elle encodée directement dans l’instruction machine ?

---

## 5. Soustraction

Utilisez les deux opérations :

```text
SubR:R:
SubCq:R:
```

Écrivez des programmes pour calculer :

```text
20 - 7
17 - 25
10 - 30
```

### Tâches

1. Implémentez les exemples avec des opérandes dans des registres.
2. Implémentez-les avec des constantes immédiates.
3. Exécutez-les.
4. Désassemblez-les pour AArch64 et x64.

### Questions

* Quel registre reçoit le résultat ?
* Comment la soustraction est-elle représentée dans chaque ISA ?
* La forme immédiate diffère-t-elle de la forme avec registre ?
* Que se passe-t-il lorsque le résultat est négatif ?

---

## 6. Multiplication

Le RTL fournit `MulR:R:`, mais pas de `MulCq:R:`. Écrivez un programme qui calcule :

```text
6 * 7
12 * 5
-3 * 8
```

Vous devez donc placer les deux opérandes dans des registres avant la multiplication.

### Tâches

1. Implémentez les trois exemples.
2. Exécutez-les.
3. Désassemblez-les pour AArch64.
4. Désassemblez-les pour x64.
5. Comparez le code machine généré.

### Questions

* Quel registre reçoit le résultat ?
* La multiplication correspond-elle à une seule instruction machine pour les deux ISA ?
* Les implémentations AArch64 et x64 sont-elles similaires ?
* Pourquoi une opération abstraite `MulR:R:` est-elle utile alors que les instructions machine concrètes diffèrent ?

---

## 7. Combiner les opérations

Combinez plusieurs opérations. Calculez :

```text
(10 + 5) * 3
```

N’oubliez pas que la multiplication n’a qu’une forme registre-registre.

Calculez ensuite :

```text
(100 - 20) + 7
(8 * 9) - 10
```

### Tâches

Pour chaque expression, décidez quels résultats intermédiaires doivent être placés dans des registres, écrivez le programme assembleur, exécutez-le, vérifiez le résultat final et désassemblez-le.

### Questions

* De combien de registres avez-vous eu besoin ?
* Pourriez-vous en utiliser moins ?
* Comment l’ordre des instructions RTL influe-t-il sur le code généré ?

---

## 8. Une expression, plusieurs implémentations

Calculez :

```text
(10 + 20) - (7 + 3)
```

N’utilisez que les registres disponibles `R0` à `R5`.

Écrivez d’abord l’implémentation la plus directe possible. Essayez ensuite de réduire le nombre de registres tout en conservant l’ordre d’évaluation de gauche à droite.

### Questions

* Quel est le nombre minimal de registres utilisable ?
* La réduction du nombre de registres modifie-t-elle le code machine généré ?
* La réponse diffère-t-elle entre AArch64 et x64 ?

---

## 9. Du RTL à l’instruction machine

Choisissez trois programmes précédents. Pour chacun, décrivez cette chaîne :

```text
expression Smalltalk
        ↓
opération RTL
        ↓
instruction machine générée
        ↓
effet sur les registres
```

Par exemple :

```text
10 + 20
   ↓
AddCq:R:
   ↓
instruction d’addition immédiate AArch64
   ↓
R? = R? + 20
```

Faites de même pour x64.

L’essentiel est de comprendre que l’opération RTL de Cogit est une **opération abstraite**. Le backend propre à chaque architecture choisit l’instruction machine concrète.

# Pour les curieux — Défi final

Sans utiliser d’autre opération que celles présentées dans ces exercices, calculez :

```text
((15 + 7) * 4) - 10
```

Puis :

```text
(100 - 37) * (8 + 2)
```

Pour chaque programme :

1. utilisez le moins de registres possible ;
2. générez le code AArch64 ;
3. générez le code x64 ;
4. désassemblez les deux versions ;
5. annotez chaque instruction machine avec l’opération RTL qui l’a produite.

Terminez en répondant à la question :

> Que masque le jeu d’instructions RTL, et que révèle l’examen du code machine généré pour deux ISA différentes ?
