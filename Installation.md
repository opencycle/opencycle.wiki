#### Package

The easiest way to install Opencycle is to download and extract the latest package
from the [releases](https://github.com/opencycle/opencycle/releases) page and upload it to your web server. This contains everything you need to begin [configuration](#configuration). 

```bash
$ wget https://github.com/opencycle/opencycle/archive/master.zip
$ unzip opencycle-master.zip
```

#### Git

Alternatively you can clone the repository with Git and checkout the latest release.
       
```bash
$ git clone git@github.com:opencycle/opencycle.git .
$ git checkout 0.1.0
```

You will then also need to install and run [Composer](https://getcomposer.org/) to install the dependencies.

```bash
$ composer install --no-dev
```

And then either [Yarn](https://yarnpkg.com/lang/en/) or [NPM](https://www.npmjs.com/get-npm) to compile the assets.

```bash
$ yarn production
or
$ npm install && npm run production
```

## Configuration

#### Installer

The easiest way to configure Opencycle is with the built in installer. Simply follow the installation instructions above and then visit the installation to begin.

http://yourdomain.com/install

#### Manually

Of if you want more control you can configure Opencycle manually.

First you will need to generate an application key and link the storage directory.

```bash
$ php artisan key:generate
$ php artisan storage:link
```

Then copy `.env.example` to `.env` and modify the values for your setup.

Finally you need to seed your database with required initial data.

```bash
$ php artisan db:seed
```

Also to set up the daily digest emails you will need to install a crontab entry.

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```
