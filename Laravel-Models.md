### Artisan command
https://laravel.com/docs/5.6/eloquent#defining-models
```command
php artisan make:model Bear
```
### Model
```php
use Illuminate\Database\Eloquent\Model;

class Bear extends Model
{
    protected $table = "bear"; //set the table that this model must use
    protected $primaryKey = "bear_id"; //set the primary key of the table

    public function picnic()
    {
      return $this->hasMany(Picnic::class, 'bear_id', 'bear_id');
    }

    public function eats_fish()
    {
      return $this->belongsToMany(Fish::class, 'bear_fish', 'bear_id', 'bear_id');
      //('other class', 'linking / pivot table', 'this id', 'the id in the pivot table')
    }
}
```