## Normal installation

You will need:

* Access to the terminal of a Linux server with the following software:
  * Apache or nginx
  * PHP 5.5+
  * MySQL
  * [Composer](https://getcomposer.org/)
  * git

Make sure you have a MySQL database ready, together with the username and password for that database.

Then login, find the root of the web server and run the following commands:

``git clone https://github.com/JC5/firefly-iii.git .``

This should checkout the entirety of Firefly III into the current directory.

Then, run the following command:

``composer update --prefer-dist --no-dev``

This should install all external dependencies.

You might see this error:

``Class Codeception\c3\Installer is not autoloadable, can not call post-update-cmd script``

_THE INSTRUCTIONS BELOW ARE OUT OF DATE_

This is just **fine**.

To continue, we need to know your current **environment** which is probably "production":

``php artisan env``

The result is something you must remember. In the following examples, it's **production**.

* ``mkdir app/config/production``
* ``cp app/config/database.php app/config/production``
* ``cp app/config/mail.php app/config/production``
* ``cp app/config/app.php app/config/production``

Edit the files to contain the following:

#### app.php
```
<?php

return [
    'timezone'        => 'UTC',
    'key'             => md5('REPLACE ME'),
];
```

#### database.php

_Leave the file as is, just replace the proper values for your database._

#### mail.php

_Leave the file as is, but replace the values for your email address. If you need one, [create a GMail address here](https://accounts.google.com/SignUp)._ Firefly III uses this account to send out occasional emails.

Once you've set this up, run the following command:

``php artisan migrate --seed --env=XXXXXX``

Be sure to replace XXXXXX with your environment.

Finally, make sure that the storage directories are writeable, _for example_ by using this command:

* ``chmod -R g+w app/storage``
* ``chmod -R 777 app/storage``

### Registering

Surf to your web server, the ``public/`` directory is your root. You may want to change your web server's configuration so you can surf to / and get Firefly.

You will see a Sign In screen. Use the Register pages to create a new account.

## Upgrading

An upgrade of Firefly III should be easy. First, go to the root of your application. This is not the ``public/`` directory, but rather the directory below it.

Run the following command to retreive the latest files from Github:

``git pull``

Run this command to find out what your _environment_ is. It's usually "production" but results may vary:

``php artisan env``

Then, run the following command to upgrade the database:

``php artisan migrate --env=XXXXXXX``

Make sure that you replace XXXX with your current environment. 