# Normal installation

To install Firefly III you'll need to have the following:

* A web server (Apache, nginx);
* A database server (MySQL, etc.);
* A GMail address or other mailing facilities.

Because Firefly III needs some special tools to install it, you must have access to the terminal on your web server. It's simply not enough to have web hosting where you may upload stuff. In theory however, it is possible to do all of this locally and then upload it to your web server.

## Prerequisites

* Access to [Composer](https://getcomposer.org/)
* Make sure you have a MySQL database ready, together with the username and password for that database.
* Firefly III has a lot of dependencies. It helps if you have a Github account.

## Installation steps

Login to your web server and go to the directory where you want to install Firefly III. Please keep in mind that the web root of Firefly III is in the ``firefly-iii/public/`` directory, so you may need to update your web server configuration.

``composer create-project grumpydictator/firefly-iii --no-dev``

Everything will be installed in the ``firefly-iii/`` directory. If you don't want that, use this command:

``composer create-project grumpydictator/firefly-iii some-other-directory --no-dev``

You may also use a ``.`` as directory name.

***

Open ``firefly-iii/.env``.

* Change the ``DB_*`` settings as you see fit.
* Update the ``EMAIL_*`` settings as you see fit.
* If you want to track statistics, update the Google Analytics ID.
* Set ``RUNCLEANUP`` to ``false``
* Set ``SITE_OWNER`` to your own email address.

Once you've set this up, run the following commands:

* ``cd firefly-iii`` (or how you've named your folder)
* ``php artisan migrate --seed --env=production``

Finally, make sure that the storage directories are writeable, _for example_ by using this command:

* ``chmod -R g+w storage``
* ``chmod -R 775 storage``

### Registering

Surf to your web server, the ``public/`` directory is your root. You may want to change your web server's configuration so you can surf to ``/`` and get Firefly.

You will see a Sign In screen. Use the Register pages to create a new account. After you've created a new account, you will get an introduction screen.