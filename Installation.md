# Installation

## Requirements
See https://laravel.com/docs/installation#server-requirements

The following instructions assume that you are somehow familiar with Laravel.

## Download and install the code
* `git clone` (you may also [download an archive](https://github.com/laxsmi/academico/releases) from the releases tab)

* Copy `.env.example` to `.env` and  edit the file with your database settings

* `php artisan key:generate`

* `composer install`

* `php artisan migrate`
* `php artisan db:seed`


Some package files were excluded from Version Control, so you need to publish them:
* `php artisan vendor:publish --provider="Backpack\CRUD\BackpackServiceProvider" --tag="minimum"`
* `php artisan vendor:publish --provider="Prologue\Alerts\AlertsServiceProvider"`

Compile the assets:
* `npm install`
* `npm run prod`

## Run the application
* `php artisan serve`

If all went well, you should be able to open the application in your browser at `http://127.0.0.1:8000`

Login using username `admin@academico.site` and password `secret`

## Set up in production

You need to install a webserver according to the Laravel documentation when you're ready to move the application to production

Some features will also require a queue worker.