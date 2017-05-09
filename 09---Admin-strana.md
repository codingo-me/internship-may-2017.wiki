Admin strana treba da posjeduje samo tabelu sa dodatnom kolonom koja predstavlja ime korisnika. Možemo kopirati `home.blade.php` u `admin.blade.php` i tu izvršiti modifikacije.

```php
@extends('layouts.app')

@section('content')
<div class="container">

    <div class="row">
        <div class="col-md-8 col-md-offset-2">
            <div class="panel panel-default">
                <div class="panel-heading">My events</div>
                <div class="panel-body">
                    <table class="table table-hover">
                        <thead>
                            <tr>
                                <th>Zaposleni</th>
                                <th>Kreirano</th>
                                <th>Naslov</th>
                                <th>Opis</th>
                            </tr>
                        </thead>
                        <tbody>
                            @foreach($events as $event)
                                <tr>
                                    <td>{{ $event->user->name }}</td>
                                    <td>{{ $event->created_at }}</td>
                                    <td>{{ $event->title }}</td>
                                    <td>{{ $event->description }}</td>
                                </tr>
                            @endforeach
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
```

Iz ove tabele se vidi da koristim atribut user, koji predstavlja relaciju. [Više o relecijama](https://laravel.com/docs/5.4/eloquent-relationships)

Potrebno je da modifikujem model `Event` i unesem metodu koja predstavlja relaciju sa tabelom `users`.

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Event extends Model
{
    public function user()
    {
        return $this->belongsTo('App\Models\User');
    }
}
```

## AdminController

Ovaj kontroler ima samo metodu `index` koja radi sličnu stvar kao i `index` u `HomeController`.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Event;

class AdminController extends Controller
{
    public function index()
    {
        $events = Event::orderBy('created_at', 'desc')->get();

        return view('admin', compact('events'));
    }
}
```

## Ruta

```php
Route::get('/admin', 'AdminController@index');
```

Nakon ovoga ako posjetimo `/admin` vidjećemo tabelu sa događajima koje su zabilježili svi zaposleni.

Ostao je još dio da zaštitimo ovu stranu da samo administrator može da joj pristupi. Trenutno bilo koji ulogovani korisnik može da je vidi.
