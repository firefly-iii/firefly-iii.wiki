## Upgrade 3.3 and higher

1. Run ``composer update --no-dev`` in the root of your project.

## Upgrade from < 3.3 to 3.3 and higher.

1. Run ``git pull`` on the root of your Firefly III directory.
2. Run ``composer update``.
3. Run ``php artisan env`` and remember your environment.
4. Run ``php artisan migrate --env=xxxx`` where xxxx is your environment.
5. copy ``.env.example`` to ``.env`` and fill in the details you had in ``app/config/(environment)/*.php``.

This should successfully upgrade your Firefly III installation from < 3.3 to 3.3. Since this is a framework upgrade this can be pretty intensive. The database remains the same though, so it should be relatively easy.

## Upgrade under 3.3

Upgrading Firefly consists of the following:

1. Run ``git pull`` on the root of your Firefly III directory.
2. Run ``composer update``.
3. Run ``php artisan env`` and remember your environment.
4. Run ``php artisan migrate --env=xxxx`` where xxxx is your environment.

Nine times out of ten this will successfully upgrade your installation to the latest version. Common problems include:

### White screen

Check if ``app/storage/logs`` is writeable. If so, follow the errors in the latest log files and open an issue.

### Some migration error

Some queries are pretty complex, and they're built to both change the database and unchange it. Bugs are a common occurrence.

If you run into large red errors when migrating, [create a new issue](https://github.com/JC5/firefly-iii/issues/new).

The easiest fix, sadly, is changing your database manually. Open your favorite SQL editor (phpMyAdmin or something similar) and 