# Steps to update authchain

Update to version 1.0.8 for Laravel 4.2:

    composer update

Create remember_me field in database:

    php artisan migrate --package="restricted/authchain"

Check model User.php for changes.

Version 1.0.8 contains new methods: `getRememberToken`, `setRememberToken`, `getRememberTokenName`

    vendor/restricted/authchain/quickstart/models/User.php


Method `getRememberTokenName` must return name of the token field, by default `remember_me`.

> If you need another field name, create your own migration and change return value in method `getRememberTokenName`.

