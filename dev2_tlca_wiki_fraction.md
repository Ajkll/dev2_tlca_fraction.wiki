
# Pour la partie specs/implémentation (TP7)

lien ver le [code de la class Fraction](https://github.com/Ajkll/dev2_tlca_fraction/blob/master/src/module_perso/Fraction.py)

note: J'ai simplement implémenter la version fournit dans le jupyter note book du tp associer , et j'y ai ajouter les méthode speciale __gt__ et __ge__

pour le reste je suis rester sur les méthode et méthode spéciale originalement présente dans le note book par exemple:

- __add__ pour la surcharge + dans la class Fraction (entres ces instance sans ca on utilise le comportement de la class object)

- __sub__ pour la surcharge -

- __mul__ pour la surcharge *

- ...etc

de la class fraction a savoir que ce n'est pas une surcharge comme définit en c mais bien une redéfinition ici des addition soustraction ...etc dans la class fraction.

Des exemples d'utilisations sont présents dans main.py !
(et indirectement dans les tests unitaire aussi) 
comme demandez dans les consignes voici un lien vers main.py :  [ici](https://github.com/Ajkll/dev2_tlca_fraction/blob/master/src/main.py)

lien vers la class fraction implémenter et spécifier : [ici](https://github.com/Ajkll/dev2_tlca_fraction/blob/master/src/module_perso/Fraction.py)

# Pour la partie validation (TP9) 
## Tests des méthodes de la classe Fraction

lien vers le [code de test](https://github.com/Ajkll/dev2_tlca_fraction/blob/master/tests/test_fraction2.py)

Voici un tableau détaillant les tests effectués pour chaque méthode de la classe `Fraction`, incluant les préconditions (PRE)(si il y en a) et postconditions (POST) associées 
: 

### test_fraction_initialization sont tester ici : (méthode str , les méthode pour accéder au attribut priver elle sont tester indirectement impeut partout dans mes tests , le constructeurs)

| Ce qui est testé                               | numérateur (num) | dénominateur (den) | Valeur de retour attendue (numérateur/dénominateur ou description) | Exception attendue                 |
|------------------------------------------------|------------------|--------------------|--------------------------------------------------------------------|------------------------------------|
| Initialisation avec simplification positive    | 222              | 12334             | Simplification correcte, produit reconstitué égal                  | Aucune                             |
| Initialisation avec valeurs négatives          | -11              | -22               | Simplification correcte, produit reconstitué égal                  | Aucune                             |
| Initialisation avec un numérateur nul          | 0                | 5                 | numérateur = 0, dénominateur = 1                                   | Aucune                             |
| Vérification du str pour fraction simplifiée   | 4                | 8                 | "1/2"                                                              | Aucune                             |
| Vérification du str pour fraction négative/négative | -3              | -6                | "1/2"                                                              | Aucune                             |
| Vérification du str pour fraction négative/positive | -2              | 3                 | "-2/3"                                                             | Aucune                             |
| Vérification du str pour fraction positive/négative | 3               | -7                | "-3/7"                                                             | Aucune                             |
| Vérification du str pour fraction nulle        | 0                | 5                 | "0"                                                                | Aucune                             |
| Dénominateur égal à 0                          | 1                | 0                 | Exception levée : NullDenominatorValueException                    | NullDenominatorValueException      |

### test_as_mixed_number

| Description du Test        | Numérateur (_num) | Dénominateur (_den) | Valeur de Retour (post) | Exception Attendue (raise)         |
|----------------------------|------------------|---------------------|------------------------|------------------------------------|
| Cas limite avec deux int   | 1                | 1                   | 1                      | Aucune                             |
| Fraction positive          | 1                | 4                   | 1/4                    | Aucune                             |
|fraction simplifiable en un int| 8             | 4                   | 2                      | Aucune                             |
| Fraction zéro              | 0                | 5                   | 0                      | Aucune                             |
| fraction simplifiable en un int négatif      | -8               | 4                   | -2                     | Aucune                             |
| mixte positif | 5             | 4                   | "1 1/4"                      | Aucune                             |
| mixte négatif              | -5                | 4                   | "-1 1/4"                      | Aucune                             |


### test_check_fraction_or_int 

| Description du Test              | Paramètre `input_value`      | Valeur de Retour (post)                     | Exception Attendue (raise)                |
|----------------------------------|------------------------------|--------------------------------------------|-------------------------------------------|
| cas normale avec un int      | 5                            | Fraction(5, 1)                             | Aucune                                    |
| cas normale avec une fraction   | Fraction(3, 4)               | Fraction(3, 4)                             | Aucune                                    |
| erreur avec float       | 2.5                          | Aucune                                     | `InvalidOperandTypeException`             |
| erreur avec chaîne de caractères     | "hhh"                        | Aucune                                     | `InvalidOperandTypeException`             |
|erreur avec booléen     | True                         | Aucune                                     | `InvalidOperandTypeException`             |
| erreur avec None         | None                         | Aucune                                     | `InvalidOperandTypeException`             |


### test_add

| Description du Test                     | Paramètre `fraction1`        | Paramètre `fraction2`          | Valeur de Retour (post)        | Exception Attendue (raise) |
|-----------------------------------------|------------------------------|--------------------------------|--------------------------------|----------------------------|
| Addition de deux entiers                | 1                            | 1                              | Fraction(2, 1)                 | Aucune                     |
| Addition de deux fractions normales     | Fraction(1, 2)               | Fraction(1, 3)                 | Fraction(5, 6)                 | Aucune                     |
| Addition d'une fraction avec un entier  | Fraction(1, 2)               | 1                              | Fraction(3, 2)                 | Aucune                     |
| Addition d'une fraction nulle           | Fraction(0, 1)               | Fraction(1, 3)                 | Fraction(1, 3)                 | Aucune                     |


### test_sub

| Description du Test                     | Paramètre `fraction1`        | Paramètre `fraction2`          | Valeur de Retour (post)        | Exception Attendue (raise) |
|-----------------------------------------|------------------------------|--------------------------------|--------------------------------|----------------------------|
| Soustraction entre deux entiers         | 4                            | 2                              | Fraction(2, 1)                 | Aucune                     |
| Soustraction de deux fractions normales | Fraction(3, 4)               | Fraction(1, 4)                 | Fraction(1, 2)                 | Aucune                     |
| Soustraction d'une fraction avec un entier | Fraction(5, 3)              | 2                              | Fraction(-1, 3)                | Aucune                     |
| Soustraction d'une fraction avec zéro   | Fraction(3, 4)               | Fraction(0, 1)                 | Fraction(3, 4)                 | Aucune                     |


### test_mul

| Description du Test                     | Paramètre `fraction1`        | Paramètre `fraction2`          | Valeur de Retour (post)        | Exception Attendue (raise) |
|-----------------------------------------|------------------------------|--------------------------------|--------------------------------|----------------------------|
| Multiplication de deux entiers          | 2                            | 3                              | Fraction(6, 1)                 | Aucune                     |
| Multiplication de deux fractions normales| Fraction(1, 2)               | Fraction(2, 3)                 | Fraction(2, 6)                 | Aucune                     |
| Multiplication d'une fraction avec un entier | Fraction(1, 2)              | 3                              | Fraction(3, 2)                 | Aucune                     |
| Multiplication d'une fraction avec zéro | Fraction(1, 2)               | Fraction(0, 1)                 | Fraction(0, 1)                 | Aucune                     |


### test_true_div

| Description du Test                         | Paramètre `self_fraction`      | Paramètre `another_fraction`      | Valeur de Retour (post)       | Exception Attendue (raise)   |
|---------------------------------------------|--------------------------------|----------------------------------|-------------------------------|------------------------------|
| Division de deux fractions normales        | Fraction(3, 4)                 | Fraction(2, 5)                   | Fraction(15, 8)               | Aucune                       |
| Division d'une fraction par un entier      | Fraction(3, 4)                 | 2                                | Fraction(3, 8)                | Aucune                       |
| Division par une fraction avec un numérateur nul | Fraction(3, 4)              | Fraction(0, 1)                   | Fraction(0, 1)                | Aucune                       |
| Division par une fraction avec un dénominateur nul | Fraction(3, 4)             | Fraction(0, 1)                   | Aucune                        | `ZeroDivisionError`          |
| Division d'une fraction par un entier négatif | Fraction(3, 4)                | -2                               | Fraction(-3, 8)               | Aucune                       |


### test_pow

| Description du Test                                | Paramètre `fraction_instance`   | Paramètre `power`  | Valeur de Retour (post)          | Exception Attendue (raise)    |
|----------------------------------------------------|---------------------------------|--------------------|----------------------------------|-------------------------------|
| Puissance 1                            | Fraction(3, 4)                  | 1                  | Fraction(3, 4)                  | Aucune                        |
| Puissance 2 (positive)                         | Fraction(3, 4)                  | 2                  | Fraction(9, 16)                 | Aucune                        |
| Puissance égale à zéro                             | Fraction(3, 4)                  | 0                  | Fraction(1, 1)                  | Aucune                        |
| Puissance négative         | Fraction(3, 4)                  | -2                 | Fraction(16, 9)                 | Aucune                        |
| cas limite puissance négative avec numérateur nul            | Fraction(0, 1)                  | -1                 | Aucune                          | `ZeroDivisionError`           |
| Puissance non entière                              | Fraction(3, 4)                  | 2.5                | Aucune                          | `ValueError`                  |
| Type invalide (chaîne)                             | Fraction(3, 4)                  | "testo"          | Aucune                          | `ValueError`                  |


### test_eq

| Description du Test                                  | Paramètre `self_fraction`    | Paramètre `another_fraction` | Valeur de Retour (post) | Exception Attendue (raise) |
|------------------------------------------------------|------------------------------|------------------------------|-------------------------|----------------------------|
| Cas limite avec 2 entiers identiques                | Fraction(1, 1)               | Fraction(1, 1)               | True                    | Aucune                     |
| Égalité entre deux fractions identiques             | Fraction(1, 2)               | Fraction(1, 2)               | True                    | Aucune                     |
| Égalité entre deux fractions différentes             | Fraction(1, 2)               | Fraction(3, 4)               | False                   | Aucune                     |
| Comparaison entre une fraction et un entier équivalent | Fraction(2, 1)               | 2                            | True                    | Aucune                     |
| Comparaison entre une fraction et un entier non équivalent | Fraction(2, 1)               | 3                            | False                   | Aucune                     |
| Comparaison entre une fraction et une fraction négative | Fraction(1, 2)               | Fraction(-1, 2)              | False                   | Aucune                     |

### test_float

| Description du Test                                         | Paramètre `self_fraction`    | Valeur de Retour (post) | Exception Attendue (raise) |
|-------------------------------------------------------------|------------------------------|-------------------------|----------------------------|
| Cas limite avec un entier                                  | Fraction(1, 1)               | 1.0                     | Aucune                     |
| Conversion d'une fraction positive                          | Fraction(3, 4)               | 0.75                    | Aucune                     |
| Conversion d'une fraction négative                          | Fraction(-3, 4)              | -0.75                   | Aucune                     |
| Conversion d'une fraction égale à zéro                     | Fraction(0, 1)               | 0.0                     | Aucune                     |



### test_lt

| Description du Test                                         | Paramètre `self_fraction`    | Paramètre `another_fraction` | Valeur de Retour (post) | Exception Attendue (raise) |
|-------------------------------------------------------------|------------------------------|------------------------------|-------------------------|----------------------------|
| Cas limite                                                  | 1                            | 1                            | False                   | Aucune                     |
| Fraction 1/2 < Fraction 3/4                                  | Fraction(1, 2)               | Fraction(3, 4)               | True                    | Aucune                     |
| Fraction 1/2 < Fraction 2/4 (égales)                        | Fraction(1, 2)               | Fraction(2, 4)               | False                   | Aucune                     |
| Fraction 1/3 < 1                                            | Fraction(1, 3)               | 1                            | True                    | Aucune                     |
| Fraction 1/2 < 0                                            | Fraction(1, 2)               | 0                            | False                   | Aucune                     |
| Fraction 1/3 < -1                                           | Fraction(1, 3)               | -1                           | False                   | Aucune                     |


### test_fraction_le

| Description du Test                                         | Paramètre `fraction1`         | Paramètre `fraction2`         | Valeur de Retour (post) | Exception Attendue (raise) |
|-------------------------------------------------------------|-------------------------------|-------------------------------|-------------------------|----------------------------|
| Comparaison normale (1/2 <= 3/4)                            | Fraction(1, 2)                | Fraction(3, 4)                | True                    | Aucune                     |
| Comparaison avec un entier (1/2 <= 1)                       | Fraction(1, 2)                | 1                             | True                    | Aucune                     |
| Comparaison entre deux entiers (1 <= 2)                     | 1                             | 2                             | True                    | Aucune                     |
| Comparaison égale avec zéro (0/1 <= 0/1)                    | Fraction(0, 1)                | Fraction(0, 1)                | True                    | Aucune                     |


### test_abs_fraction

| Description du Test                                | Paramètre `fraction`         | Valeur de Retour (post)      | Exception Attendue (raise) |
|----------------------------------------------------|------------------------------|------------------------------|----------------------------|
| Cas limite avec un entier négatif                 | -1                           | 1                            | Aucune                     |
| Fraction positive                                  | Fraction(3, 4)               | Fraction(3, 4)               | Aucune                     |
| Fraction négative                                  | Fraction(-3, 4)              | Fraction(3, 4)               | Aucune                     |
| Fraction égale à zéro                              | Fraction(0, 1)               | Fraction(0, 1)               | Aucune                     |




### test_is_zero


| Description du Test                        | Paramètre `fraction`         | Valeur de Retour (post)      | Exception Attendue (raise) |
|--------------------------------------------|------------------------------|------------------------------|----------------------------|
| Fraction égale à zéro                      | Fraction(0, 1)               | True                         | Aucune                     |
| Fraction non égale à zéro                 | Fraction(1, 2)               | False                        | Aucune                     |


### test_is_integer

| Description du Test                        | Paramètre `num` | Paramètre `den` | Valeur de Retour (post) | Exception Attendue (raise) |
|--------------------------------------------|-----------------|-----------------|-------------------------|----------------------------|
| Test avec une fraction simplifiée          | 3               | 1               | True                    | Aucune                     |
| Test avec une fraction non-entière         | 3               | 2               | False                   | Aucune                     |
| Test avec zéro comme numérateur            | 0               | 1               | True                    | Aucune                     |
| Test avec une fraction négative (entier)   | -4              | 1               | True                    | Aucune                     |



### test_is_proper

| Description du Test                        | Paramètre `num` | Paramètre `den` | Valeur de Retour (post) | Exception Attendue (raise) |
|--------------------------------------------|-----------------|-----------------|-------------------------|----------------------------|
| Test avec une fraction positive     | 1               | 2               | True                    | Aucune                     |
| Test avec une fraction négative     | -1              | 3               | True                    | Aucune                     |
| Test avec une fraction égale à 1           | 3               | 3               | False                   | Aucune                     |
| Test avec zéro comme numérateur            | 0               | 5               | True                    | Aucune                     |



### test_is_unit

| Description du Test                        | Paramètre `num` | Paramètre `den` | Valeur de Retour (post) | Exception Attendue (raise) |
|--------------------------------------------|-----------------|-----------------|-------------------------|----------------------------|
| Test avec une fraction unitaire positive   | 1               | 2               | True                    | Aucune                     |
| Test avec une fraction unitaire négative   | -1              | 3               | True                    | Aucune                     |
| Test avec un numérateur autre que ±1       | 2               | 3               | False                   | Aucune                     |
| Test avec zéro comme numérateur            | 0               | 5               | False                   | Aucune                     |



NOTE IMPORTANTE :  LES TABLEAUX SONT GÉNÉRER PAR CHATGPT EN LUI FOURNISSANT LES INDICATIONS ET LES TESTS QUE J'AI ÉCRIE , CELUI-CI A MIS EN FORME DANS UN TABLEAU LES TEST EFFECTUER !

NOTE IMPORTANTE 2 :
"""

amélioration notable , ajout de tests pour  __ge__ et __gt__ ajouter des journaux de log , ajouter plus de cas limite , et des tests sur des fractions très grandes , etc

ici les tests unitaire n'ont pas selon moi à tester les différents exception qui peuvent être générer par l'appel d'autre fonctions , 
pour moi cela attrait à des test d’intégration qui pourrais être ajouter comme par exemple 

    def __add__(self, another_fraction) -> "Fraction":
        
        Add two fractions

        PRE -

        POST - Returns a Fraction instance:
            Return the addition of two fractions

        
        another_fraction = self._check_fraction_or_int(another_fraction)
        return Fraction(
            self._num * another_fraction._den + another_fraction._num * self._den,
            self._den * another_fraction._den,
        )
    
    ici les tests pour cette méthode ne vérifie pas si another_fraction = self._check_fraction_or_int(another_fraction) va bien lever l'exception attendue , 
    cela attrait aux tests unitaire de check_fraction_or_int selon moi , donc un ajout intéressant serais simplement des test d’intégration pour vérifier cela !
    
"""


## Notes supplémentaires :
- Les exceptions `NullDenominatorValueException` et `InvalidOperandTypeException` sont gérées dans certaines méthodes pour garantir que le dénominateur ne soit pas nul et que les opérations se fassent avec des types valides.
- Les préconditions garantissent la validité des arguments, tandis que les postconditions assurent que la fraction est correctement calculée et simplifiée pour chaque retour de chaque méthodes.

# test coverage

Le test coverage, atteins 100%(si on omet que je n'ai pas tester __ge__ et __gt__car cela devenais répétitive et que ces méthode spéciale était en bonus donc pas de tests pour elles) bien que cela ne soit pas en soit un gage de qualité suffisant les tests passe sur tout le code y compris les exceptions qui sont raise dans les tests!

![image](https://github.com/user-attachments/assets/05e77ee6-4475-4637-8a3e-fe6a8d9449b4)

![image](https://github.com/user-attachments/assets/42369f5d-9ece-4a42-bcc6-11ab46f3abb0)



# vidéos tp7 et tp9

lien vidéo testing et lien vidéo Spécifications et implémentation:

- https://youtu.be/PsgfFE-alv8

- https://youtu.be/0J2wCDwA7v4







