## Normal installation

You will need:

* Access to the terminal of a Linux server with the following software:
  * Apache or nginx
  * PHP 5.5+
  * MySQL database ready
  * [Composer](https://getcomposer.org/)
  * git

Login, find the root of the web server and run the following commands:

``git clone https://github.com/JC5/firefly-iii.git .``

This should checkout the entirety of Firefly III into the current directory.

Then, run the following command:

``composer update --prefer-dist --no-dev``

This should install all external dependencies. To continue, we need to know your current **environment** which is probably "production":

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

_Leave the file as is, but replace the values for your email address. If you need one, create a GMail address._

Once you've set this up, run the following command:

``php artisan migrate --seed --env=XXXXXX``

Be sure to replace XXXXXX with your environment.

Finally, make sure that the storage directories are writeable, _for example_ by using this command:

``chmod -R g+w app/storage``

### Done! 

Surf to your web server, the ``public/`` directory is your root. You may want to change your web server's configuration.