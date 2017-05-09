Nakon što se admin uspješno loguje, sistem treba da ga redirektuje na stranicu `/admin`. Trenutno je redirektovan na `/home` stranu.

Za ovo je potrebno modifikovati `LoginController` i ponovo definisati metodu `authenticated` u samom kontroleru. Ta metoda se isto nalazi i u trejtu `AuthenticatedUsers` koji je importovan u `LoginController`, medjutim modifikacija gradivnih klasa i faljova samog framework-a ne dolazi u obzir, zbog toga je definišemo u kontroleru.

```php
    public function authenticated(Request $request, $user)
    {
        if ($user->hasRole('Administrator')) {
            return redirect()->to('/admin');
        }
    }
```

Ovo bi bio cijeli projekat :-)