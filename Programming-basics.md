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
```
### If statement
### For loop
### While loop
### Function
### Function with parameters
### Function with return value
