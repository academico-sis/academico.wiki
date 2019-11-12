# Installation

## Requirements
See https://laravel.com/docs/installation#server-requirements

The following instructions assume that you are somehow familiar with Laravel.

## Download and install the code
* `git clone` (you may also [download an archive](https://github.com/laxsmi/academico/releases) from the releases tab)

* Copy `.env.example` to `.env` and  edit the file with your database settings

* `php artisan key:generate`

* `composer install`


## Setup database

It is currently **not** possible to migrate the database from scratch. Please [download this empty schema](https://drive.google.com/open?id=1YwODFVKkSETrtYOCedNXW7ArA4K4SC3u) and import it. It will also give you some basic DB seeding required for the application to work.

Afterwards, run this command to ensure you get the latest migrations: `php artisan migrate`

## Vendor files
Some package files were excluded from Version Control, so you need to publish them:
* `php artisan vendor:publish --provider="Backpack\CRUD\BackpackServiceProvider" --tag="minimum"`
* `php artisan vendor:publish --provider="Prologue\Alerts\AlertsServiceProvider"`

Compile the assets:
* `npm install`
* `npm run prod`

## Run the server
* `php artisan serve`

If all went well, you should be able to open the application in your browser at `http://127.0.0.1:8000`