## Installation instructions:

You will need:

* A Linux server.
* Apache or something similar.
* Terminal access to a machine
* PHP 5.5+
* MySQL database ready
* [Composer](https://getcomposer.org/)

Then, go to your machine, go to its webroot, and do this:

* ``composer create-project grumpydictator/firefly-iii .``
* ``cd app``
* ``chmod -R g+w storage``
  * _If this doesn't work, just make sure that the_ ``app/storage`` _directory is writeable._
* ``cd config`` assuming you're still in ``app/``
* ``mkdir production``
* ``cp database.php app.php mail.php production/``

Edit the files in ``app/config/production`` to suite your needs. Make sure the database entries in ``database.php`` are working. You will _need_ a working email address and fill in ``mail.php`` or you won't be able to create your own account.

* Go back to the root of your application (``cd ../..``)
* Enter ``php artisan migrate --seed --env=production``

Done! Surf to your web server, the ``public/`` directory is your root.

## No input file specified.

This happens when the .htaccess is botched or can't be read. Used the alternative that is mentioned on [Laravel's installation page](http://laravel.com/docs/4.2/installation)