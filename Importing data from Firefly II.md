Firefly III offers a routine to import your data, assuming you had Firefly II running somewhere. Firefly runs the import using _queues_ and _jobs_.

This import routine can take either an hour, or about ten minutes. This depends greatly on your setup:

* If you run Firefly III locally somewhere, you've probably got it set up to run jobs using the "sync"-method. This is basically a routine that simply runs all jobs one after another, which takes about 10 to 15 minutes, depending on the size of your backup. This has some advantages (it's fast) but it can take a lot of resources which in turn, may cause it to fail.
* If you run Firefly III and have set up **beanstalk**, jobs are run every second and it could be a while (there might be a lot of jobs). That will take some time.

Whatever you decide to do, it should all work fine as long as you don't interrupt the thing.

An import from Firefly III containing about a year and a half worth of entries may take up to two hours to import. This is mainly because beanstalkd (the only one I tried) fires a job every second; the import routine creates _a lot_ of jobs.