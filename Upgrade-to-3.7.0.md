Because of the upgrade to Laravel 5.2, the following upgrade steps should be performed manually.

## Open .env file
Open your ``.env`` file. It is in the root of your project.

## Add lines
Add the following lines:
* ``QUEUE_DRIVER=sync``
* ``REDIS_HOST=localhost``
* ``REDIS_PASSWORD=null``
* ``REDIS_PORT=6379``
* ``MAIL_ENCRYPTION=null``

## Change lines
Change the following lines. Please not that the "x" used here is substituted for your own values.

* Change ``EMAIL_DRIVER=x`` to ``MAIL_DRIVER=x``
* Change ``EMAIL_HOST=x`` to ``MAIL_HOST=x``
* Change ``EMAIL_PORT=x`` to ``MAIL_PORT=x``
* Change ``EMAIL_USERNAME=x`` to ``MAIL_USERNAME=x``
* Change ``EMAIL_PASSWORD=x`` to ``MAIL_PASSWORD=x``

Make sure that ``MAIL_ENCRYPTION`` matches your mail provider's encryption. If you use GMail, it is 'tls'.
## Remove lines
If present, remove the following:

* ``EMAIL_PRETEND=x``

_If you are unsure what to change, please take a look at_ ``.env.example``. _Your_ ``.env`` _file should look the same, just with the values filled in._