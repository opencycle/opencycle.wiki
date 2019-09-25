If you want to contribute to Opencycle you will need to configure and install the app for local development.

## Environment

First copy `.env.example` to `.env` but remember to set the `APP_ENV` to `local` and optionally set `APP_DEBUG` to `true` to enable PHP error reporting.

## Running

### Docker

The easiest way to run Opencycle locally is with [Docker](https://www.docker.com/).
An example `docker-compose.override.yml` file is included. You can bring up the required containers with docker-compose.

```bash
$ git clone git@github.com:opencycle/opencycle.git .
$ docker-compose up -d
```

This will expose a local server on port `80` serving your local files. First you will need to run composer.

```bash
$ docker run --rm --volume $PWD:/app composer install
```

Then you can also then run required artisan commands in the running container.

```bash
$ docker-compose exec opencycle php artisan key:generate
```

Or open a shell in a new container if you need.

```bash
$ docker-compose run --rm opencycle sh
```

### Artisan Serve

You can also build the app manually and serve the application with the built in PHP web server.

```bash
$ git clone git@github.com:opencycle/opencycle.git .
$ composer install
$ yarn install && yarn production
$ php artisan serve
```

## Config

You will need to set your app key and link the storage directory.

```bash
$ php artisan key:generate
$ php artisan storage:link
```

## Seeding

You will need to seed the required data in the database.

```bash
$ php artisan db:seed
```

### Dummy data

You can also optionally seed extra dummy data for local development by running the development seeder.

```bash
$ php artisan db:seed --class=DevelopmentSeeder
```

You can then log in as `admin@opencycle.org` with the password `password`.

## Testing

Tests are run with [PHPUnit](https://phpunit.de/).

```bash
$ ./vendor/bin/phpunit
```

## Linting

Code must adhere to the [PSR-2](https://www.php-fig.org/psr/psr-2/) coding style. You can lint the project
with [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) to ensure compliance.

```bash
$ ./vendor/bin/phpcs --standard=PSR2 ./app
```
