## Requirements
See https://laravel.com/docs/8.x/installation#server-requirements

You will also need the following PHP extensions:
`php-gd php-zip php-curl php-imagick`

## Download and install the code
* `git clone https://github.com/academico-sis/academico.git`
* Copy `.env.example` to `.env` and  edit the file with your database settings (you need to create a new database)
* `composer install`
* `php artisan key:generate`
* `php artisan migrate`
* `php artisan db:seed`

The last command will fill the database with some default data you **need** before launching the application for the first time.

## Run the application
* `php artisan serve`

If all went well, you should be able to open the application in your browser at `http://127.0.0.1:8000`

Login using username `admin@academico.site` and password `secret`

## Set up in production
You need to install a webserver according to the Laravel documentation when you're ready to move the application to production. Some features will also require a queue worker.