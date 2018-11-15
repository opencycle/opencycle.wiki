If you want to contribute to Opencycle you will need to configure and install the app for local development.

Follow the instructions to [manually configure](https://github.com/opencycle/opencycle/wiki/Configuration)  Opencycle and copy `.env.example` to `.env` but remember to set the `APP_ENV` to `local` and optionally set `APP_DEBUG` to `true` to enable PHP error reporting.

## Docker

The easiest way to run Opencycle locally is with [Docker](https://www.docker.com/).
An example `docker-compose.override.yml` file is included. You can bring up the required containers with docker-compose.

```bash
$ git clone git@github.com:opencycle/opencycle.git .
$ docker-compose up -d
```

This will expose a local server on port `8090`. You can also then run artisan commands in the container.

```bash
$ docker-compose run opencycle php artisan migrate
```

## Artisan Serve

You can also build the app manually and serve the application with the built in PHP web server.

```bash
$ git clone git@github.com:opencycle/opencycle.git .
$ composer install
$ yarn install && yarn production
$ php artisan serve
```

## Dummy data

You can seed extra dummy data for local development by running the development seeder.

```bash
$ php artisan db:seed --class=DevelopmentSeeder
```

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
