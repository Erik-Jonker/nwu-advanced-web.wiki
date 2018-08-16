# Our code so far

## Models
>Recap: a model represents a table in our database
### Service.php
```php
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