U tekstu zadatka se spominje da svi korisnici koji se registruju preko register forme treba da imaju ulogu zaposlenog. 
Mogli smo to da odradimo i u samoj migraciji sa dodjelom default vrijednosti, međutim ne bi znali koji id ima koja rola, pa bi vjerovatno koristili neku drugačiju logiku. 

> Sistem za rolama se koristi jer je fleksibilniji i obično jedan korisnik može da ima više uloga/tipova. 

U ovom slučaju potrebno je modifikovati RegisterController koji se nalazi u `app/Http/Controllers/Auth/` i njegovu metodu `create`.

```php
    protected function create(array $data)
    {
        $role = Role::where('name', 'Staff')->first();

        $user =  User::create([
            'name' => $data['name'],
            'email' => $data['email'],
            'password' => bcrypt($data['password']),
            'role_id' => $role->id
        ]);

        return $user;
    }
```

Dodali smo jednu liniju koja uzima iz baze rolu sa imenom `Staff` i onda je dodjeljuje novom korisniku.

Potrebno je u modelu `User` dodati atribut `role_id` u niz gdje su specificirane kolumne koje se mogu dodijeliti u `mass assign` režimu:

```php
    protected $fillable = [
        'name', 'email', 'password', 'role_id'
    ];
```

Da bi middleware za registrovanog korisnika radio moramo ažurirati namespace za model `User` u `config/auth.php` jer smo taj model ranije premjestili u drugi namespace.
Liniju 70 izmijenite u:

```php
            'model' => App\Models\User::class,

```

Ako je sve prošlo kako treba, nakon registracije Laravel će vas redirektovati na stranicu `/home`. Ta stranica je i u zadatku opisana kao default strana za korisnika tipa zaposleni. 

