## Normal installation

You will need:

* A Linux server. See below for Vagrant.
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

### No input file specified.

This happens when the .htaccess is botched or can't be read. Used the alternative that is mentioned on [Laravel's installation page](http://laravel.com/docs/4.2/installation)

## Vagrant

You will need:

* [Vagrant](https://www.vagrantup.com/)
* [VirtualBox](https://www.virtualbox.org/)
* Git (or [Sourcetree](http://www.sourcetreeapp.com/))
* Time

To get Firefly III running on Vagrant, first you need to check it out somewhere. For example, in ``~/Code/firefly-iii``:

* ``cd ~``
* ``mkdir Code``
* ``cd Code``
* ``git clone https://github.com/JC5/firefly-iii.git``

Or use Sourcetree to put it somewhere.

Get a terminal window, and follow the instructions [on this page](http://laravel.com/docs/4.2/homestead) to get the "Homestead" VM running. Once you have that one running, do the following:

* ``vagrant ssh`` to enter the VM
* ``cd /home/vagrant/Code/firefly-iii``
* ``composer update``

While composer is running, go to the ``firefly-iii/app/config/homestead`` folder, either on your own computer or from within Vagrant. Open ``mail.php`` and fill in the authentication details for an email address. GMail has been prefilled.