# Exercice — Explorer la compilation C pour différentes architectures de jeu d’instructions

**Durée :** environ 2 heures  
**Outil :** [Compiler Explorer (Godbolt)](https://godbolt.org/)  
**Langage :** C

## Objectif

Avec Compiler Explorer, étudiez la traduction d’un programme C simple en instructions machine pour différentes **architectures de jeu d’instructions (ISA)**. Comparez le même code compilé pour x86-64, ARM64 / AArch64 et RISC-V.

Le but n’est **pas** d’apprendre la programmation assembleur. Vous chercherez plutôt à répondre à cette question :

> **Comment l’ISA influe-t-elle sur la représentation d’un calcul C simple par le compilateur ?**

Vous étudierez progressivement les constantes entières et les déplacements, l’addition et la soustraction, la multiplication et la division, les opérations booléennes et les comparaisons, puis les instructions `if`.

Ne tenez pas compte des options d’optimisation du compilateur dans cet exercice. Gardez la configuration fixe lorsque vous comparez les architectures.

# Comprendre le sujet

## 1. Constantes entières et déplacements

Commencez avec ce programme C :

```c
int get_value(void)
{
    return 42;
}
```

Compilez-le pour x86-64, ARM64 et RISC-V.

### Questions

Examinez l’assembleur généré :

1. Comment la valeur `42` est-elle introduite ?
2. Quel registre contient la valeur de retour ?
3. Une instruction déplace-t-elle explicitement `42` dans un registre ?
4. Combien d’instructions sont nécessaires ?
5. Les trois architectures utilisent-elles le même format d’instruction ?

Complétez le tableau :

| | x86-64 | ARM64 | RISC-V |
|---|---|---|---|
| Instruction(s) | | | |
| Registre de retour | | | |
| Nombre d’instructions | | | |

### Essayez une autre constante

Remplacez le programme par :

```c
int get_value(void)
{
    return 1000;
}
```

Essayez ensuite `100000`.

1. Le code généré change-t-il ?
2. Chaque ISA peut-elle encoder directement une constante entière arbitraire dans une seule instruction ?
3. Si ce n’est pas le cas, que fait le compilateur ?

Cela illustre un concept important des ISA :

> **Les instructions ont un encodage limité. Une ISA doit définir comment les constantes peuvent être représentées dans les instructions.**

## 2. Addition et soustraction

Considérez :

```c
int add(int a, int b)
{
    return a + b;
}
```

Compilez-le pour les trois architectures. Identifiez les registres de `a` et `b`, l’instruction d’addition et le registre du résultat.

Étudiez ensuite :

```c
int subtract(int a, int b)
{
    return a - b;
}
```

Comparez les deux programmes :

1. Quelle instruction effectue l’addition ?
2. Laquelle effectue la soustraction ?
3. Combien d’opérandes chacune utilise-t-elle ?
4. Le registre de destination est-il aussi l’un des registres d’entrée ?
5. Les trois ISA utilisent-elles la même structure d’opérandes ?

### Deux ou trois opérandes ?

Observez en particulier la différence entre les modèles :

```text
destination = source1 + source2
```

et :

```text
destination = destination + source
```

Déterminez le modèle de chaque architecture. C’est une différence importante au niveau de l’ISA.

## 3. Combiner des opérations arithmétiques

Essayez :

```c
int calculate(int a, int b)
{
    return a + b - 1;
}
```

Puis :

```c
int calculate(int a, int b)
{
    return a - b + 1;
}
```

Répondez :

1. Combien d’instructions arithmétiques sont générées ?
2. Quelles valeurs intermédiaires sont conservées dans des registres ?
3. Chaque architecture utilise-t-elle autant de registres ?
4. La syntaxe des instructions rend-elle le flux de données facile à suivre ?

Essayez de reconstruire le calcul à partir de l’assembleur, par exemple :

```text
a ─────┐
       +──> résultat
b ─────┘
```

## 4. Multiplication

Considérez :

```c
int multiply(int a, int b)
{
    return a * b;
}
```

Comparez x86-64, ARM64 et RISC-V. Chaque ISA possède-t-elle une instruction de multiplication ? Combien d’opérandes prend-elle ? Où le résultat est-il placé ? Sa structure est-elle semblable à celle de l’addition ? Y a-t-il des différences importantes entre les architectures ?

Essayez ensuite :

```c
int multiply_by_two(int x)
{
    return x * 2;
}
```

et :

```c
int multiply_by_ten(int x)
{
    return x * 10;
}
```

Examinez les instructions générées : comment la constante est-elle représentée ? La multiplication par une constante est-elle traitée différemment ? L’ISA offre-t-elle une instruction spéciale ? N’essayez pas d’expliquer le choix du compilateur par l’optimisation ; concentrez-vous sur **les opérations offertes par l’ISA**.

## 5. Division

Considérez :

```c
int divide(int a, int b)
{
    return a / b;
}
```

Comparez les trois architectures : chacune fournit-elle une instruction de division entière ? Quel est son nom ? Combien d’opérandes utilise-t-elle ? Où le quotient est-il placé ? Sa structure ressemble-t-elle à celle de la multiplication ?

Essayez aussi :

```c
int divide_by_two(int x)
{
    return x / 2;
}
```

Comparez le code généré.

### Division signée et non signée

Comparez :

```c
int divide(int a, int b)
{
    return a / b;
}
```

et :

```c
unsigned int divide(unsigned int a, unsigned int b)
{
    return a / b;
}
```

L’assembleur généré diffère-t-il ? L’ISA distingue-t-elle les divisions signées et non signées ? Si oui, comment ? Cet exemple montre le lien entre :

```text
types C
   ↓
sémantique C
   ↓
instructions de l’ISA
```

# Maîtrise

## 6. Valeurs booléennes

Étudiez :

```c
int always_true(void)
{
    return 1;
}
```

et :

```c
int always_false(void)
{
    return 0;
}
```

Comment C représente-t-il `true` et `false` sous forme d’entiers ? Comment chaque ISA renvoie-t-elle ces valeurs ? Existe-t-il des registres booléens spéciaux, ou les booléens sont-ils des entiers ordinaires ?

## 7. Comparaisons

Comparez :

```c
int equal(int a, int b) { return a == b; }
int less(int a, int b) { return a < b; }
int greater(int a, int b) { return a > b; }
```

Observez le **mécanisme de comparaison** : la comparaison produit-elle directement une valeur ? Modifie-t-elle un état spécial du processeur ? Quelle instruction effectue la comparaison ? Comment le résultat devient-il la valeur C `0` ou `1` ? Le mécanisme est-il le même sur x86-64, ARM64 et RISC-V ?

### Comparaison importante

Comparez précisément l’implémentation de :

```c
return a < b;
```

Décrivez les trois implémentations à un niveau conceptuel :

```text
C :

       a < b
         |
         v
       0 ou 1
```

Observez la différence entre **une comparaison qui produit une valeur booléenne** et **une comparaison qui établit une condition utilisable par une autre instruction**.

## 8. Instructions `if`

Utilisez maintenant une comparaison dans un contexte de contrôle de flux :

```c
int abs_value(int x)
{
    if (x < 0)
        return -x;
    return x;
}
```

Comparez les trois architectures et identifiez la comparaison, le branchement conditionnel, la négation et les deux chemins de retour. Dessinez le flux :

```text
             x < 0 ?
             /   \\
          oui     non
           |       |
          -x       x
           \\      /
            retour
```

## 9. Un simple `if/else`

Étudiez :

```c
int max(int a, int b)
{
    if (a > b)
        return a;
    else
        return b;
}
```

Comparez x86-64, ARM64 et RISC-V. Comment la condition est-elle évaluée et le branchement effectué ? Quelle instruction transfère le contrôle vers le cas `else` ? Laquelle va à la fin ? Comment l’architecture représente-t-elle la condition du branchement ?

Ne cherchez pas à juger le code comme « bon » ou « mauvais ». Demandez-vous plutôt :

> **Quels mécanismes cette ISA fournit-elle pour implémenter le contrôle de flux conditionnel ?**

## 10. Combiner comparaison et arithmétique

Considérez :

```c
int clamp_positive(int x)
{
    if (x < 0)
        return 0;
    return x;
}
```

Puis :

```c
int increment_if_positive(int x)
{
    if (x > 0)
        return x + 1;
    return x;
}
```

Pour chaque ISA, repérez cette séquence :

```text
entrée → comparaison → condition → branchement
                              /       \\
                         chemin A   chemin B
                              \\       /
                              résultat
```

Quelles parties sont communes aux trois architectures ? Lesquelles dépendent de l’ISA ?

# Pour les curieux

## 11. Enquête sur les ISA

Vous avez étudié les constantes, l’addition, la soustraction, la multiplication, la division, les comparaisons et les branchements conditionnels. Choisissez **une opération** et étudiez-la dans la documentation officielle des trois architectures. Par exemple : comment RISC-V effectue-t-elle une comparaison entière ? Comment ARM64 effectue-t-elle un branchement conditionnel ? Comment x86-64 compare-t-elle deux entiers ?

Complétez :

| | x86-64 | ARM64 | RISC-V |
|---|---|---|---|
| Instruction(s) concernée(s) | | | |
| Nombre d’opérandes | | | |
| Résultat | | | |
| État spécial utilisé ? | | | |
| Branchement direct possible ? | | | |

## 12. Défi final — Même C, trois ISA

Avant d’examiner l’assembleur, prévoyez les besoins du compilateur pour :

```c
int f(int a, int b)
{
    if (a < b)
        return a + 1;
    else
        return a - 1;
}
```

Il faudra comparer `a` et `b`, choisir une branche, effectuer `a + 1` ou `a - 1`, puis renvoyer le résultat.

Examinez la sortie x86-64, ARM64 et RISC-V. Pour chaque architecture, annotez l’assembleur pour indiquer l’opération C à laquelle chaque instruction contribue.

## 13. Qu’est-ce que l’ISA a changé ?

Complétez le tableau en vous appuyant sur les exemples :

| Opération C | x86-64 | ARM64 | RISC-V |
|---|---|---|---|
| Charger une constante | | | |
| Additionner deux entiers | | | |
| Soustraire deux entiers | | | |
| Multiplier deux entiers | | | |
| Diviser deux entiers | | | |
| Comparer deux entiers | | | |
| Branchement conditionnel | | | |

Répondez ensuite : quelles opérations se ressemblent le plus ? Lesquelles montrent les plus grandes différences ? Quelles différences viennent du format des instructions ? Lesquelles viennent de la représentation des conditions ? Pourquoi trois séquences machine très différentes peuvent-elles toutes implémenter correctement le même programme C ?

## Rapport final

Remettez un bref rapport contenant :

### 1. Trois architectures

Décrivez brièvement l’approche générale de chaque architecture concernant l’arithmétique, les registres, les comparaisons et les branchements conditionnels.

### 2. Deux comparaisons

Choisissez **deux exemples C** de l’exercice. Pour chacun, donnez le code source C, l’assembleur des trois ISA, des annotations des instructions importantes et une brève explication des différences.

### 3. Une différence intéressante entre les ISA

Décrivez une différence entre x86-64, ARM64 et RISC-V qui vous semble particulièrement intéressante. Expliquez son effet sur l’assembleur généré.

### 4. Réflexion finale

Répondez :

> **Si le programme C est identique, pourquoi l’assembleur généré dépend-il autant de l’ISA cible ?**

# Idée essentielle

Gardez à l’esprit le modèle suivant :

```text
             programme C
                  |
                  | sémantique
                  v
              compilateur
                  |
                  | ISA cible
                  v
          instructions machine
```

Le programme C précise **quel calcul doit être effectué**. L’ISA définit **quelles instructions et quels mécanismes sont disponibles** pour l’effectuer. Le compilateur doit faire le lien entre les deux.

Votre objectif est de découvrir ce lien en examinant de tout petits exemples.
