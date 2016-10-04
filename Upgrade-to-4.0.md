# Background

Due to long lasting issues with the database code, Firefly 4.0.* has rewritten "migrations". Migrations are files that define how the database should be created. These migrations remain backwards compatible, and can grow to enormous size over time.

Firefly 4.0.* contains brand new, completely rewritten migrations. This is _not_ backwards compatible. Unfortunately, it was the only way to get a handle on things.

# Upgrade

## Installing the new version

The best way to upgrade to Firefly 4.0.* is by installing a new instance next to your current instance. Make sure your new instance is coupled to a new, empty database. 

## Migrating data

Using tools such as phpMyAdmin or Sequel Pro, compare each table and change your "old" database accordingly. There aren't many changes, but it is a process I cannot automate.

## Point the new installation to the old database

Once you have updated your database, point your new installation to the old database. It should run fine.

## License

Please note that this work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) as of version 4.0.0.


# Conclusion

I apologize for the inconvenience this causes. I know Firefly is growing ever more popular (which is good!) and this isn't really helping. I just didn't expect all of you to actually start using this tool. So all the mess from before you guys started using it is coming back to bite me in the butt.

Please open issues for whatever you can find. I will gladly help you.