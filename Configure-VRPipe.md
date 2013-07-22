Before VRPipe can be used it must be configured. This process tells VRPipe about essential things like the database connection details and where to store its own working files. Completing the process generates a SiteConfig.pm perl module which will be installed along with all the other VRPipe modules when you install it.

(If you are on a shared system where multiple different teams may want to use VRPipe independently, by installing to your own area that is only in your own team's PERL5LIB, you can have a VRPipe configuration that is unique to your team, such that VRPipe will connect to your team's database and not anyone else's.)

Another time you may need to configure VRPipe is when you upgrade to a new version that has new options to set. The IMPORTANT_NOTES file in the VRPipe repository will point out if there are new options to consider. The procedure for updating your configuration is identical to the first-time configuration explained below, except that you will find your previous configuration choices already filled out as defaults, which you can keep by just hitting return.

Before starting you should already have completed the [[Install VRPipe Dependencies]] guide. Some example command lines given below assume you are using our public unconfigured VRPipe AMI on an Amazon EC2 instance; adjust them (eg. change directory and file locations) as appropriate for your working environment.

0. (optional) Create a directory where various VRPipe-related things will go, that you can use as the parent directory of some of the answers you will answer later:  
`mkdir $SOFTWAREDIR/VRPipe`
1. Go to the root directory of your clone of the VRPipe git repository (where the README file is).  
`cd $SRCDIR/vr-pipe/`
2. If you have used VRPipe in production before, note which version you're currently using:  
`grep dist_version Build.PL`
3. Update to the latest stable version:  
`git checkout master; git pull`  
If you have used VRPipe in production before and so have a production database already, be sure to follow all the upgrade advice given in the IMPORTANT_NOTES files, checking the instructions for all versions since the version you noted in step 2.
4. Run the Build.PL script to generate (or update) your SiteConfig.pm configuration file. The script will interactively ask you a series of questions which you should answer in full; see the following section for advice on each question. Always provide absolute paths when asked for a directory or file. Before asking questions it may point out that you are missing some pre-requisite CPAN modules; install those first with `./Build installdeps` before continuing. If you have configured VRPipe before it will ask if you want to go through setup again; answer `y` if the IMPORTANT_NOTES indicated there are new questions to answers since your last version of VRPipe.  
`perl Build.PL`

# Build.PL questions
When you run `perl Build.PL` in step 4 above you will be asked a series of questions. Most of them should be self-explanatory and easy to answer, but this section goes into detail to explain each of them and how best to answer them.

> Passwords you enter will be encrypted; where should your encryption key be stored? (it is up to you to properly secure this file)

Depending on your database type, you may need to enter a password in a subsequent question. Rather than store your database password in plain text in the SiteConfig.pm file, VRPipe will encrypt it with a key that will be saved to the file you answer with here. This file should be made readable by yourself and and anyone else that you want to be able to use your installation of VRPipe, but should not be readable by anyone else. For example, you could answer `/home/ec2-user/software/VRPipe/.siteconfig_key`, then after configuration is complete alter the permissions of that file (if it exists) as appropriate, eg. `chmod o-r /home/ec2-user/software/VRPipe/.siteconfig_key`.

> Where should schema files be stored to enable schema upgrades?

When you first create a production VRPipe database (after installation of VRPipe), the database schema is stored in a certain directory structure. If a future VRPipe upgrade involves a change to the database schema, a supplied script is able to use the files in that directory to figure out how to automatically upgrade your existing database to the new schema. So your answer to this question needs to be a directory that you will keep long-term; do not delete it! An example answer is `/home/ec2-user/software/VRPipe/schema_upgrades`.

> What DBMS should be used for production?

'DBMS' stands for 'DataBase Management System'. VRPipe is designed to be independent of the DBMS, potentially able to work with any that are supported by the perl module DBIx::Class, as long as a supporting VRPipe::Persistent::Converter:: module has been written. These are relatively trivial to write, though currently only ones for MySQL and SQLite have been written. Due to the heavy write concurrency from potentially thousands of different processes at once, it is not currently recommended you use SQLite as the DBMS for VRPipe. MySQL 5.5 is what we use and is the most well tested in production. SQLite is easier (and cheaper, in the cloud) to use and manage, though you'd have to arrange your own way of backing up the database file. It could be sufficient for small deployments of VRPipe, where only a few CPU cores are running jobs at any one time.

Depending on the DBMS you choose, the next questions you are asked varies. With `sqlite`, you are just asked for the database 'name', and your answer should be the path to a file on disc, where the database will be stored, eg. `/home/ec2-user/software/VRPipe/database_production.sqlite`. Make sure this file is never deleted, or VRPipe will forget all the work it has done in the past, potentially leading to the repetition of work and the definite loss of many of VRPipe's most useful features.

For other DBMSs (currently just `mysql`) you will be asked for the name, host, username and password needed to connect to the database. These are the same details you would normally need to interact with your database via a database client such as mysql or phpmyadmin et al. If you have everything except the name because you haven't yet created a database for VRPipe, call it something like `vrpipe_production` and then use your usual method to create an empty database with that name after completing configuration. Note that the user needs the permissions to create and drop database tables, in addition to all the usual permissions needed for reading and writing. In MySQL it may be most convenient if the user has 'SUPER' privileges, though for day-to-day running only `select,insert,update,delete,lock tables,execute,create temporary tables` are required (dropping and creating tables is needed by the vrpipe-db_deploy and vrpipe-db_upgrade scripts, which are only used after installing a new version of VRPipe).

> What DBMS should be used for testing?

The same notes apply as for for the production DBMS above. You should use the same DBMS for testing as you will use for production, so that the tests properly reflect how production will behave. However be certain that the database 'name' is different for testing, eg. with SQLite use `/home/ec2-user/software/VRPipe/database_testing.sqlite` and with MySQL use `vrpipe_testing`. Other details can be the same.

When a test script starts it drops all tables so that it starts with a fresh VRPipe database. That is why you can't have the same database for production as you use for tests, and it would also cause problems if there are multiple people in your team running tests at the same time (eg. they're developing and testing 2 new pipelines). To solve this you could use an environment variable to specify the database name, eg. `ENV{vrpipe_testing_db}`. Now each person would include something like `export vrpipe_testing_db=vrpipe_testing_myusername` in their ~/.bash_profile. So long as a database with that name has been created, when they run tests VRPipe will connect to their own personal database and not interfere with what anyone else is doing.

> What job scheduler should be used for production?

A job scheduler (aka [distributed resource manager](http://en.wikipedia.org/wiki/Distributed_Resource_Manager)) manages the compute resources in your cluster, queuing and running jobs on nodes that have sufficient available resources (CPU and memory), as they become available. VRPipe gets its jobs run by submitting them to your job scheduler. If you have LSF or SGE configured on your local cluster, choose `LSF` or `SGE` as appropriate.

If you're just testing and trying out VRPipe for the first time and don't want to commit to using up cluster resources, or if you're running in the cloud where you don't want to spend extra money running more than one instance, you can use the `local` scheduler. This scheduler is a very basic and runs jobs directly on the local CPUs on a 'when possible' basis. It holds no state and no queue, so it is possible for a Submission with
high CPU or memory requirements to 'pend' for ages (or even forever if the requirements exceed the capability of the local machine). Thus this scheduler is primarily intended for testing purposes only, though could be used in production on a powerful enough machine. When using the local scheduler it is recommended to start the VRPipe server with --max_submissions set to 1 less than the number of cores in your machine.

When using Amazon's EC2 cloud you can use one of the ec2 schedulers. `ec2` is a basic scheduler that avoids the need for a third party job scheduler. Instead VRPipe itself will monitor how much CPU and memory is available on instances running the same AMI, then runs jobs on those with sufficient available resources via SSH. It does load-balancing based on the number of jobs that need running by launching and terminating instances as necessary. Because of the way it must constantly poll your running instances, this scheduler may not scale well beyond 10s of instances.

If you're planning on running 100s+ of instances we recommend using the `sge_ec2` scheduler instead. This combines the normal SGE scheduler with the ec2 scheduler's load-balancing feature. You must have SGE installed, and you should note that it alters configuration of your SGE installation, changing things like your complex attributes, parallel environment, queues and groups (and so the user that runs vrpipe-server must have permission to do these things).

Both ec2 schedulers assume that all instances running the same AMI as the instance the vrpipe-server is running on are under its full control, and so it can terminate them at any time; do not manually launch an instance using that AMI yourself. Choosing either of these schedulers will result in additional questions being asked, including some security credentials like your AWS access key. For help finding the answers to these questions, see the [[AWS IAM]] guide.