# Installation

## Requirements
See https://laravel.com/docs/installation#server-requirements

PHPUnit tests will, with the default config, require php-sqlite

## Installation steps
* `git clone` (you may also [download an archive](https://github.com/laxsmi/academico/releases) from the releases tab)

Copy `.env.example` to `.env` and  edit the file with your database settings

* `php artisan key:generate`

* `composer install`
* `npm install`
* `npm run prod`

* `php artisan migrate`

If the step above fails (and it may), [download this empty schema](https://drive.google.com/open?id=1YwODFVKkSETrtYOCedNXW7ArA4K4SC3u) and import it.

Some package files were excluded from Version Control, so you need to publish them:
* `php artisan vendor:publish --provider="Backpack\CRUD\BackpackServiceProvider" --tag="minimum"`
* `php artisan vendor:publish --provider="Prologue\Alerts\AlertsServiceProvider"`