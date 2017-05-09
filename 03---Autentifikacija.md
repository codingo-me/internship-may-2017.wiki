Laravel posjeduje ugrađeni mehanizam za registraciju i logovanje, da bismo došli do njega potrebno je izvršiti sledeću komandu:

```bash
php artisan make:auth
```
> Napomena: Sve artisan komande se izvršavaju u Vagrant mašini iz root direktorijuma aplikacije.

Ako posjetite fajl `routes/web.php` vidjećete da je Laravel dodao liniju koja sadrži `Auth::routes();`. 
Ova linija dodaje rute za logovanje, registraciju i sl. Da biste vidjeli cijeli spisak rute odradite:

```shell
php artisan route:list
```

U ovom trenutku sistem bi trebao da vrati 12 ruta, možete da probate da ih posjetite.

> Napomena: Samo GET rute možete otvoriti u pretraživaču.

Za sada ovo je dovoljno.