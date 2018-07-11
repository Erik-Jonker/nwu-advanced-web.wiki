### Conventions
> We use camelCase to declare variables
* camelCase

* PascalCase

* Kebab-case

* underscore_case / snake_case

### Variables

Declaring a new variable in PHP:

```php 
$personName = "Koos";
$personAge = 23;
```
### Tips
**Comments:** // (single line) or /* */ (multi line)  
```php
//this is a single line comment

/*
This is a multi-line comment.
Note: comments will not be read as "code" by the compiler.
Comments are normally used to explain what a certain piece of code does
*/
```
**Display variable or text:** 
```php
echo $variable
echo "Hello World"
```


### Arrays and array types (indices start at 0)
#### Array

```php
$colors = ['Green','Orange','Yellow','Teal'];
echo $colors[0];  //Green
echo $colors[2];  //Yellow
echo count($colors); //4
var_dump($colors); //Will display the entire array
```

#### Associative array
```php
$users = [
'Koos' => 23,
'Sara' => 48,
'Johan' => 65,
'Petroliena' => 12
];

echo $users['Koos'];  //23
echo $users['Johan'];  //65
var_dump($users); //Will display the entire array

$cars = [
'Ranger' => ['color'=>'green', 'mileage'=>78234],
'Fiesta' => ['color'=>'yellow', 'mileage'=>76373],
'Hilux' => ['color'=>'blue', 'mileage'=>54643],
'Amarok' => ['color'=>'white', 'mileage'=>4563245],
];

echo $cars['Ranger']['color'];  //green
echo $cars['Amarok']['mileage'];  //4563245
var_dump($cars); //Will display the entire array with the sub array
```
### If statement
### For loop
### While loop
### Function
### Function with parameters
### Function with return value
