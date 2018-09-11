# Our code so far

## Booking ERD
![ERD](https://github.com/Erik-Jonker/nwu-advanced-web/blob/master/Selection_060.png)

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

public function getData()
    {
//        $services = Service::where('slug','=','haircolor')
//            ->with('bookings')
//            ->get();
//
//        return $services;

        $users = User::with('bookings')->get();
        return $users;
    }

    public function insertData()
    {
        $service = Service::firstOrCreate([
            'slug' => 'nails',
            'description' => 'Nails',
        ]);



        return $service;
    }

    public function createBooking()
    {
        $service = Service::where('slug','=','extentions')
            ->first();

        $user = User::where('name','=','James Taylor')
            ->first();

        $booking = Booking::create([
            'serviceid' => $service->serviceid,
            'userid' => $user->userid,
        ]);

//        $newBooking = Booking::where('bookingid','=',$booking->bookingid)
//            ->with('user')
//            ->with('service')
//            ->get();

        $booking->load(['user','service']);

        return $booking;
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

## app.blade.php
```html
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- CSRF Token -->
    <meta name="csrf-token" content="{{ csrf_token() }}">

    <title>{{ config('app.name', 'Laravel') }}</title>

    <!-- Scripts -->
    <script src="{{ asset('js/app.js') }}" defer></script>

    <!-- Fonts -->
    <link rel="dns-prefetch" href="https://fonts.gstatic.com">
    <link href="https://fonts.googleapis.com/css?family=Raleway:300,400,600" rel="stylesheet" type="text/css">

    <!-- Styles -->
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">

    <script>
        window.Laravel = {!! json_encode([
            'csrfToken' => csrf_token(),
        ]) !!};
    </script>
</head>
<body>
  {{-- IF USER IS LOGGED IN, SHOW NAVBAR, ELSE, ADD A FEW BREAKS TO THE TOP TO COMPENSATE FOR THE NAV BAR --}}
   @if(Auth::check())
     @include('layouts.navbar')
   @else
     <br><br>
     <br><br>
   @endif

    <div id="app">
        @yield('vuecontent')
    </div>

    @yield('content')

    @if(Auth::check())
      @include('layouts.authfooter')
    @else
      @include('layouts.footer')
    @endif
</body>
</html>
```

## test.blade.php
```html
@extends('layouts.app')

@section('vuecontent')

    <test-component></test-component>

@endsection
```

## TestComponent.vue
```html
<template>
    <div>
        Hello world
    </div>
</template>

<script>
    export default {
        name: "TestComponent",
        data(){
            return {

            }
        },
        methods:{
            myMethod(){
                console.log('MY METHOD RAN');
            },
            getData(){

                //MAKE SURE IN YOUR web.php FILE THERE IS A ROUTE '/data' AND THAT IT EXECUTES A CONTROLLER 
                //FUNCTION THAT WORKS

                this.$http.get('/data').then(
                    (response)=>{
                        console.log(response.body);
                    },
                    (error)=>{},
                );
            }

        },
        mounted(){
            console.log('COMPONENT MOUNTED');

            this.getData();
        }
    }
</script>
```

## app.js
> Add this code in the file

```javascript
Vue.component('test-component', require('./components/TestComponent'));
```

## bootstrap.js
> Overwrite the content with this:

```javascript
window._ = require('lodash');
window.Popper = require('popper.js').default;

window.Vue = require('vue');

try {
    window.$ = window.jQuery = require('jquery');

    require('bootstrap');
} catch (e) {}

//THIS PART IS WHAT WILL ALLOW US TO USE VUE-RESOURCE TO MAKE AJAX REQUESTS
require('vue-resource');
Vue.http.interceptors.push((request, next) => {
    request.headers.set('X-CSRF-TOKEN', Laravel.csrfToken);
    next();
});
```

## TestComponent.vue
```html
<template>
    <div>
        <div class="container">
            <input type="text" class="form-control" v-model="newItem">
            <br>
            <button class="btn btn-primary" v-on:click="addItem()">Add</button>
            <br>
            <br>
            <label for="">List of users</label>
            <ul>
                <li v-for="(user, idx) in users">
                    {{idx}}: {{user}} -
                    <button class="btn btn-danger ml-5" @click="removeUser(idx)">Delete</button>
                    <button class="btn btn-success ml-5" @click="editUser(idx)">Edit</button>
                </li>
            </ul>
        </div>
    </div>
</template>
```
```javascript
<script>
    export default {
        name: "TestComponent",
        data() {
            return {
                users: ['Koos', 'Jan', 'Piet'],
                newItem: '',
            }
        },
        methods: {
            addItem() {
                this.users.push(this.newItem);
                this.newItem = '';
            },
            removeUser(index) {
                this.users.splice(index, 1);
            },
            editUser(index) {
                this.users[index] = this.newItem;
                this.newItem = '';
            },
            myMethod() {
                console.log('MY METHOD RAN');
            },
            getData() {
                // this.$http.get('/data').then(
                //     (response)=>{
                //         console.log(response.body);
                //     },
                //     (error)=>{},
                // );
            }

        },
        mounted() {
            console.log('COMPONENT MOUNTED');

            this.myMethod();
        }
    }
</script>
```