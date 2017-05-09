Sve modele čuvamo u novom direktorijumu `app/Models`, potrebno je premjestiti `Users.php` tamo i izmijeniti mu namespace.

## Role

Model `Role` komunicira sa tabelom `roles` i izgleda jednostavno:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Role extends Model
{
    
}
```

## User

Ovaj model ima relaciju sa modelom `Role`. Jedan korisnik ima jednu "rolu" ili tip, a svaki tip može da ima više korisnika.

Dodamo sledeće u `User.php`:

```php
    public function role()
    {
        return $this->belongsTo('App\Models\Role');
    }
```

Možemo dodati u metodu za provjeru da li je korisnik određenog tipa:

```php
    public function hasRole($name)
    {
        return $this->role->name == $name;
    }
```

## Event

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Event extends Model
{
    
}
```