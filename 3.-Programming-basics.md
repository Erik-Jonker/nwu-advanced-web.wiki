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
**Concatenate a string and variable:** 
> Don't be tempted to use a "+" instead of a "."
```php
$var1 = "Hello";
$var2 = "world";
echo $var1 . " awesome " . $var2 . "!"; // Hello awesome world!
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
```php
$age = 20;
if($age >= 20)
{
   echo "You are older than 19";
}
```
**OR statement**
```php
$age = 20;
$height = 1.8;
if($age > 20 || $height < 1)
{
   echo "You are older than 20 or you are shorter than 1 meter";
}
```
**AND statement**
```php
$age = 20;
$height = 1.8;
if($age > 20 && $height < 1)
{
   echo "You are older than 20 and shorter than 1 meter";
}
```
**ELSE statement**
```php
$age = 20;
$height = 1.8;
if($age > 20)
{
   echo "You are older than 20";
}
else
{
   echo "You are 20 or younger";
}
```
**ELSE IF statement**
```php
$age = 20;
$height = 1.8;
if($age >= 25)
{
   echo "You are 25 or older";
}
else if($age < 25 && $age > 15)
{
   echo "You between 16 and 24";
}
else //A final else statement is not needed. Depends on your scenario
{
    echo "You are 15 or younger";
}
```

### For loop
> Used to loop through items such as arrays
```php
$colors = ['Green','Orange','Yellow','Teal'];
for($i = 0; $i < count($colors); $i++)
{
   echo $i . ': ' . $colors[$i];
}
/*
 Result:
   0: Green
   1: Orange
   2: Yellow
   4: Teal
*/
```
#### _Explained_
The following sets a counter variable which will be used to access the index of an array:
```php
$i = 0;
```
The following tells the loop when to stop (i.e. when it has reached the count _length_ of the array):
```php
$i < count($colors);
```
After each iteration, increment the index counter ($i) by one:
```php
$i++; 
```

### While loop
> We will rarely use these as for-loops are sufficient. _A for loop is a glorified while loop_
```php
$number = 1; 

while($number <= 5) {
    echo "The number is: $number <br>";
    $number++;
} 
```
### Function
```php
public function addAllAges()
{
   $ages = [5,2,5,2,64,32];
   $sumOfAges = 0;
   for($i = 0; $i < count($ages); $i++)
   {
      $sumOfAges = $sumOfAges + $ages[$i]; //Take the current "allAges" value and add the new value to it
   }

   echo "All ages summed: " . $sumOfAges; // All ages summed: 110
}
```
### Function with parameters
> Note the difference, now the function gets a parameter with the array values
```php
$ages = [5,2,5,2,64,32];
public function addAllAges($ages)
{   
   $sumOfAges = 0;
   for($i = 0; $i < count($ages); $i++)
   {
      $sumOfAges = $sumOfAges + $ages[$i]; //Take the current "allAges" value and add the new value to it
   }

   echo "All ages summed: " . $sumOfAges; // All ages summed: 110
}
```