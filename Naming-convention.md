[source](https://tainix.fr/article-technique/Bonnes-pratiques-PHP-1-un-code-propre-qui-respecte-les-standards)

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
## Keywords
The keywords true , false and null must always be written in lowercase.
```php
// Not good :
while (TRUE){...}
// good :
while (true){...}
````

---
## Braces and spaces
Braces in PHP are following, preceded by a space, for an if, switch, while, foreach, etc. and are mandatory.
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
There is no space between the name of a function and the call to its parameters. Same thing when creating an object. Only echo is an exception.
```php
$sum = calculSumPairNumbers(200);
echo $sum;

$hero = new Hero('Actarus');
echo $hero->getName();
```
---
## Explicit naming
The names of variables, functions, must be as explicit as possible.

```php
// Absolutely avoid abbreviations, which leave room for interpretation.
// Not good :
$numUser;
// good :
$mobilePhoneNumberUser;
```

## Folder 

The first letter of a folder is written with a capital letter\
![folderEx](https://user-images.githubusercontent.com/79831394/171819214-879b121c-0d04-43c8-b38f-384369ca17a8.png)

## File
The files are written in camelcase\
![fileEx](https://user-images.githubusercontent.com/79831394/171819178-eb059e0c-ed1b-4df3-b9c8-538da3762524.png)




