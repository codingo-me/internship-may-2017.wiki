Instaliramo novi Laravel projekat:
```bash
laravel new internship-may-2017
```

Kreiramo novu bazu podataka pod nazivom **praksa-maj-2017** i izmijenimo polazna podešavanja u fajlu `.env` za bazu:

```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=praksa-maj-2017
DB_USERNAME=homestead
DB_PASSWORD=secret
```

Koristim Homestead box tako da ne moram da mijenjam username i lozinku.

U tekstu smo kao primjer uzeli domen dnevnik.me, ako želimo taj isti domen na lokalnom sistemu onda moramo izmijeniti `hosts` fajl i dodati jednu liniju za novi sajt:

```bash
192.168.10.10       dnevnik.me
```

Kako koristim Vagrant i Homestead potrebno je da otvorim `Homestead.yaml` i u dijelu sites dodam sledeće:

```yaml
sites:
    - map: dnevnik.me
      to: /home/vagrant/projects/internship-may-2017/public
```

Izvršimo reload Vagranta da bi se dodao novi sajt:

```bash
vagrant reload --provision
```

Komandu za reload odradimo iz direktorijuma gdje je Homestead instaliran.