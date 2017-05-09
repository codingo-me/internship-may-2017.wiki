## Roles

Ova tabela sadrži sve tipove korisnika. Migraciju kreiramo sa:

```bash
php artisan make:migration create-roles --create=roles
```

Otvorimo migracioni fajl i dodamo kolumnu `name`.

```php
    public function up()
    {
        Schema::create('roles', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->timestamps();
        });
    }
```

## Users

Laravel već dolazi da migracijom za korisnike, potrebno je da joj dodamo samo još jednu kolumnu koja će služiti za raspoznavanje tipa korisnika.

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateUsersTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password');
            $table->integer('role_id')->unsigned()->index();
            $table->foreign('role_id')->references('id')->on('roles')->onDelete('cascade');
            $table->rememberToken();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('users');
    }
}
```

Kao što možete vidjeti `role_id` smo definisali kao strani ključ. Kako tabela `users` zavisi od tabele `roles` potrebno je da kada izvržimo migraciju tabela `users` bude krairana **nakon** tabele `roles`. 

Laravel izvršava migracije po redosledu u direktorijumu `migrations`, zato je potrebno da izmijenimo ime migracije roles kako bi ona došla na početak. Samo izmijenimo timestamp na početku u neki manji od timestampa tabele `users`. 

Završili smo za tipovima korisnika, sada ćemo odraditi migraciju za tabelu za događaje.

## Events

```bash
php artisan make:migration create-events --create=events
```

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateEvents extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('events', function (Blueprint $table) {
            $table->increments('id');
            $table->integer('user_id')->unsigned()->index();
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
            $table->string('title');
            $table->longText('description');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('events');
    }
}
```

## Roles seeder

Potrebno je da u tabelu `roles` unesemo 2 tipa korisnika koji su spomenuti u zadatku. Kreiramo seeder sa:

```bash
php artisan make:seeder RolesSeeder
```

```php
<?php

use Illuminate\Database\Seeder;

class RolesSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        \DB::table('roles')->delete();

        $now = \Carbon\Carbon::now();

        \DB::table('roles')->insert([
            'name' => 'Staff',
            'created_at' => $now,
            'updated_at' => $now
        ]);

       \DB::table('roles')->insert([
           'name' => 'Administrator',
           'created_at' => $now,
           'updated_at' => $now
       ]);
    }
}
```

Na kraju izvršimo migraciju:

```
php artisan migrate
```

I pokretanje roles seedera:

```
php artisan db:seed --class=RolesSeeder
```

Sada bi u bazi podataka trebali da imamo sve tabele i ispunjenu tabelu `roles`.
