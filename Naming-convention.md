## Writing variables, functions, constants and classes
The names of variables , functions and attributes are written in camelCase.
```php
$myVar = 3;
function sumAllNumbers($max) {...}
```
The names of keys in an _**array**_ are written in snake_case. The _**array**_ keyword is no longer used for arrays.
```php
$user = [
   'username' => 'monadresse@mail.com',
   'first_name' => 'John',
   'last_name' => 'Doe',
   'active' => 1
];
```
---
## Mots-clés
Les mots-clés true, false et null doivent toujours êtres écrits en minuscule.

---
## Accolades et espaces
Les accolades en PHP sont à la suite, précédée d’un espace, pour un if, switch, while, foreach, match, etc. et sont obligatoires.
```php
function calculSommeNombresPairs($maximum)
{
    $somme = 0;
    for ($i = 1; $i <= $maximum; $i++) {
        if ($i % 2 == 0) {
            $somme += $i;   
        }
    }

    return $somme;
}
```
On ne met pas d’espace entre le nom d’une fonction et l’appel de ses paramètres. Même chose à la création d’un objet. Seul echo fait exception.
```php
$sum = calculSumPairNumbers(200);
echo $sum;

$hero = new Hero('Actarus');
echo $hero->getName();
```
---
## Nommage explicite
Les noms des variables et des fonctions doivent être le plus explicites possibles.
```php
// Evitez absolument les abbréviations, qui laissent place à l'interprétation
// Pas bon :
$numUser;
// Bon :
$mobilePhoneNumberUser;
```


[source](https://tainix.fr/article-technique/Bonnes-pratiques-PHP-1-un-code-propre-qui-respecte-les-standards)
