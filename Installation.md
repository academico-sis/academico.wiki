# Installation

## Requirements
See https://laravel.com/docs/installation#server-requirements

PHPUnit tests will, with the default config, require php-sqlite

## Installation steps
* `git clone`
* `cd academico`
* `cp .env.example .env`
* Edit the .env file with your DB info
* `composer update`
* `php artisan key:generate`
* `npm install`
* `npm run prod`
* `php artisan migrate`
* `php artisan vendor:publish --provider="Backpack\CRUD\BackpackServiceProvider" --tag="minimum"`
* `php artisan vendor:publish --provider="Prologue\Alerts\AlertsServiceProvider"`