### Declaring routes:
Routes are used mainly for two reasons:
1. To page in the website  
2. To send-and-retrieve data to-and-from controllers using HTTP requests.  
   _Read more on HTTP requests: https://www.w3schools.com/tags/ref_httpmethods.asp_

> Inside web.php

```php
Route::get('/home', 'HomeController@getHomePage');
Route::get('/users/all', 'UserController@getAllUsers');
Route::get('/users/specific/{user}', 'UserController@getSpecificUser'); //user is type-hinted
Route::post('/users/new', 'UserController@createUser'); //expects request data to be sent (see VueJS requests)
.
.
.
Route::put('/random/url', 'someController@someFunction');
Route::patch('/url/that/u/need', 'someController@someFunction');
Route::delete('/my/url', 'someController@someFunction');
```

### Creating controllers:
A controller is used to control the HTTP requests. The routes "catch" a request and decides what to do with it (which controller gets the request to handle)

**The artisan command:**  
`php artisan make:controller HomeController`  
`php artisan make:controller UserController`

> Inside app/Http/Controllers/ the new controllers will appear!

**To return a new page**
```php
//inside HomeController.php
class HomeController extends Controller
{
    public function getHomePage()
    {
        return view('home'); //this will return the page resources/views/home.blade.php
    }
}
```
**To return a new page with data**
```php
//inside HomeController.php
class HomeController extends Controller
{
    public function getHomePage()
    {
        return view('home',['brands'=>['Toyota', 'Mercedes', 'Ford', 'VW']]); 
        //this will return the page resources/views/home.blade.php with the brand data
    }
}
```

**To return data**
```php
//inside UserController.php
class UserController extends Controller
{
    public function getAllUsers()
    {
        return User::all();
    }
}
```

**To handle a type-hinted user**
```php
/*
Inside UserController.php
This function is triggered when the following route is accessed:
http://mydomain.com/users/specific/4
(the 4 is the id of the user)
*/
class UserController extends Controller
{
    public function getSpecificUser(User $user) //The user is automatically passed into the function
    {
        return $user;
    }
}
```
**To handle request data**
```php
/*
Inside UserController.php
This function is triggered when the following route is accessed:
http://mydomain.com/users/specific/4
(the 4 is the id of the user)
*/
class UserController extends Controller
{
    public function createNewUser(Request $request)
    {
        $user = User::create([
           'name'=>$request->name,
           'surname'=>$request->surname,
           'cell'=>$request->mobile_number
        ]);

        return $user;
    }
}
```

