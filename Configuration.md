If you decide to configure Opencycle manually, first you will need to generate an application key and link the storage directory.

```bash
$ php artisan key:generate
$ php artisan storage:link
```

Then copy the `.env.example` file to `.env` and modify the values for your setup.

Finally you need to seed your database with required initial data.

```bash
$ php artisan db:seed
```

Also to set up the daily digest emails you will need to install a crontab entry.

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```
