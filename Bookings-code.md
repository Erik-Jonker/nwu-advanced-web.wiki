# Our code so far

## Models
>Recap: a model represents a table in our database.   
To create a model: `php artisan make:model Modelame`

### Service.php
```php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Service extends Model
{
    protected $guarded = [];

    protected $primaryKey = 'serviceid';

    protected $table = 'service';

    public function bookings()
    {
        return $this->hasMany(Booking::class,'serivceid');
    }
}
```
### Booking.php
```php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Booking extends Model
{
    protected $guarded = [];

    protected $primaryKey = 'bookingid';

    protected $table = 'booking';

    public function service()
    {
        return $this->belongsTo(Service::class,'serviceid');
    }

    public function user()
    {
        return $this->belongsTo(User::class, 'userid');
    }
}
```
### User.php
>Remember that User.php is not in `app/Models/` it is just in `app/` 
```php
<?php
namespace App;

use App\Models\Booking;
use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    use Notifiable;

    protected $primaryKey = 'userid';

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $guarded = [];

    /**
     * The attributes that should be hidden for arrays.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];

    public function bookings()
    {
        return $this->hasMany(Booking::class,'userid');
    }
}
```

## Controllers
>Recap: it is located in `/app/Http/Controllers` . A controller tells the application "When to do what". It controls our application!   
To create a new controller: `php artisan make:controller TestController`

We created a test controller to first test out our code:

```php
<?php

namespace App\Http\Controllers;

use App\User;
use Illuminate\Http\Request;

class TestController extends Controller
{
  public function getUsers()
  {
    $users = User::all();
    return $users;
  }

  public function getUser($userid)
  {
    $user = User::where('userid','=',$userid)->get();
    return $user;
  }
}
```

## Web.php
>Recap: it is located in `/routes`. This file manages our page URL routing and also calls functions in our Controllers when we need them

```php
//This will trigger our TestController function named 'getUsers()' to display a list of *all users*
Route::get('/get/users', 'TestController@getUsers');

//This will trigger our TestController function named 'getUser($userid)' to retrieve a *single user*
//Remember that it now expects a userid to be passed in the URL, example:
//bookings.test/get/user/1
Route::get('/get/user/{userid}', 'TestController@getUser');
```