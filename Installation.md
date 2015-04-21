## Normal installation

You will need:

* Access to the terminal of a Linux server with the following software:
  * Apache or nginx
  * PHP 5.5+
  * MySQL
  * [Composer](https://getcomposer.org/)
  * git

Make sure you have a MySQL database ready, together with the username and password for that database.

### Git clone
Then login, find the root of the web server and run the following commands:

``git clone https://github.com/JC5/firefly-iii.git .``

This should checkout the entirety of Firefly III into the current directory.

### Install dependencies
Then, run the following command:

``composer update --prefer-dist --no-dev``

This should install all external dependencies.

### Edit config file
To continue, you need to copy ``.env.example`` to ``.env``. Edit the file to match your current environment.

Make sure the mentioned fields are exactly like this:

```
APP_ENV=production
APP_DEBUG=false
```

Make sure you [generate a random key](https://identitysafe.norton.com/password-generator/) (max length: 32) for the ``APP_KEY`` field.

### Migration
Once you've set this up, run the following command:

``php artisan migrate --seed --env=production``

### Storage directories.
Finally, make sure that the storage directories are writeable, _for example_ by using this command:

* ``chmod -R g+w storage``
* ``chmod -R 777 storage``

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

``php artisan migrate --env=xxxxx``

Make sure that you replace XXXX with your current environment. 