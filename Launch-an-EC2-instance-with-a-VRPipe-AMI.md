An EC2 instance ('node') is a machine you can ssh to and run software on. The operating system and available software is determined by an Amazon Machine Image (AMI).

This guide will show how to launch an instance that has VRPipe almost ready to use, but not actually configured or installed. Such an instance is a good starting point for quickly getting going with VRPipe, since the time-consuming part (installing VRPipe's many dependencies) is already done.

When launching a new EC2 instance you can either use an existing VRPipe AMI (one we provide for public use, or one you've previously made for yourself), or create your own based on your preferred OS.

1. Starting from your [console home](https://console.aws.amazon.com/console/home), click the EC2 icon.
![click the EC2 icon](imgs/guides/aws/console_ec2.png)
2. On the resulting EC2 Management Console page, select the most appropriate (closest) region for you.
![select an EC2 region](imgs/guides/aws/ec2_region_select.png)
3. On the left hand side, click on the 'Instances' link to go to the Instances pane, then click the 'Launch Instance' button.
![click the "Launch Instance" button](imgs/guides/aws/ec2_launch_button.png)
4. In the wizard that pops up, choose the Classic Wizard and click the Continue button.
![choose the Classic Wizard](imgs/guides/aws/ec2_launch_wizard_1.png)
5. If using our public AMI (recommended to start with), select the "Community AMIs" tab, search for vrpipe, and select it from the list:  
![find our AMI in the Community tab](imgs/guides/aws/ec2_launch_wizard_2a.png)  
If using your own AMI, select the "My AMIs" tab and pick it from the list:  
![find your AMI in the My AMIs tab](imgs/guides/aws/ec2_launch_wizard_2b.png)  
If you want to create your own AMI, start by basing it on an existing AMI such as one of those listed in the "Quick Start" tab (note, using an Amazon Linux AMI is strongly recommended, since it sets some things up that are not covered in the "Creating a VRPipe AMI" section below):  
![pick a base OS AMI from the quick start tab](imgs/guides/aws/ec2_launch_wizard_2c.png)
6. Choose the number and type of instance. The type determines the performance of the machine, as explained in the drop-down menu. Make sure that if you have other instances you place this new instance into the same subnet or availability zone as them.
![choose the number and type of instance](imgs/guides/aws/ec2_launch_wizard_3.png)
7. You probably won't need to change anything on the next 3 screens of the wizard; just click Continue on them all.
![just click Continue](imgs/guides/aws/ec2_launch_wizard_4.png)
![just click Continue](imgs/guides/aws/ec2_launch_wizard_5.png)
![just click Continue](imgs/guides/aws/ec2_launch_wizard_6.png)
8. If this is your first time launching an instance, choose 'Create a new Key Pair', enter a name for the pair, and click to download your key pair. Keep this file in a safe place; you'll need it later to ssh into your instance.
![make a new key pair](imgs/guides/aws/ec2_launch_wizard_7a.png)  
If you already have a Key Pair, select 'Choose from your existing Key Pairs' and select the one you made before.
![use an existing key pair](imgs/guides/aws/ec2_launch_wizard_7b.png)
9. If you've never created a Security Group before (or never created one suitable for a cluster of communicating instances), pick 'Create a new Security Group' and enter a meaningful name and description. Keep the default port 22 rule. Add a new rule that is 'All TCP' with a source of the name of the security group you're creating. This will mean that all instances you create that use this new security group can freely communicate with each other on any TCP port, while still not allowing any external access.
![create a new group with an all TCP rule](imgs/guides/aws/ec2_launch_wizard_8a.png)  
If you previously created a suitable Security Group, select 'Choose one or more of your existing Security Groups', make sure your desired group is selected, then click the Continue button.
![create a new group with an all TCP rule](imgs/guides/aws/ec2_launch_wizard_8b.png)
10. Check the details and click the Launch button, then Close the wizard and wait for your new instance to become ready.
![click the Launch button](imgs/guides/aws/ec2_launch_wizard_9.png)
![close the wizard](imgs/guides/aws/ec2_launch_wizard_10.png)
![wait until new instance is running](imgs/guides/aws/ec2_wait_for_running.png)
11. Select the instance and scroll down the pane below to find the "Public DNS". Open a terminal on your local machine, go to the directory where you have stored your key pair from step 8, make sure it has restrictive permissions (eg. `chmod 600 ec2_keypair.pem`), then log in: `ssh -i ec2_keypair.pem ec2-user@<the public DNS>`.
![log in to the instance](imgs/guides/aws/ec2_log_in.png)

If you were using an existing VRPipe AMI, the guide is over: you're now logged in to your launched EC2 instance! See other guides on what to do next (ie. configure, install and use VRPipe). Don't forget to [[terminate your instance when you're done with it|Terminate an EC2 instance]], as you will be charged for any running instances you have, even if you're not using them to do anything.

If you launched using a non-VRPipe AMI and want to create a VRPipe AMI now, continue with the next section.

# Creating a VRPipe AMI

Having followed the previous 11 steps, you should now have a terminal where you are logged in to a machine running your desired OS, but it doesn't yet have any of VRPipe's dependencies installed, nor other software packages we'll likely need. This is what we'll do next.

1. Install the latest updates for your OS. When you first logged in you may have received a welcome message explaining how to do that.  
`sudo yum -y update`
2. Set the correct local time zone for yourself by looking in /usr/share/zoneinfo for a place that matches your location.  
`sudo ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime`
3. Alter the ssh config of the user that will run VRPipe (and possibly SGE) to allow non-interactive ssh logins to other instances.  
`nano ~/.ssh/config` and enter the following:  
Host *  
UserKnownHostsFile=/dev/null  
StrictHostKeyChecking=no  
LogLevel=quiet  
`(then ctrl-x, y, return to save)`  
`chmod 644 ~/.ssh/config`  
As long as this AMI you are now creating will not be made public, also create a passphrase-less self-authorizing key:  
`ssh-keygen -t dsa`  
Hit return 3 times to accept the defaults, then:  
`cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys`
4. Install gcc and make so that you can install other software.  
`sudo yum -y install gcc make`
5. Install the MySQL client and Perl interface if you plan on using that (strongly recommended).  
`sudo yum install -y mysql perl-DBD-MySQL`  
If you want to run your MySQL server on the same instance as the VRPipe server (not recommended; instead you could use RDS), also install that as well:  
`sudo yum install -y mysql-server`
6. Install some libraries that are needed by one or more of the 3rd party software that VRPipe is commonly used with. Also install git to allow downloading, updating and possible development of some software, including VRPipe itself. Finally, we also install java 1.7 and ant for 3rd party software that needs it.  
`sudo yum install -y zlib-devel libxslt-devel ncurses ncurses-devel git java-1.7.0-openjdk java-1.7.0-openjdk-devel ant`  
`sudo /usr/sbin/alternatives --config java` (and enter the number corresponding to 1.7)
7. Install cpan so that VRPipe can later get its own CPAN dependencies. Also use cpan to update itself and install widely-used essential CPAN modules. Note that some modules ask a question during their installation process, so you will have to monitor the procedure and occasionally hit return to accept the default answer.
`sudo yum install -y perl-CPAN`  
`sudo cpan`  
Reply yes to the question about auto-configuration, then:  
`cpan> o conf init urllist`  
(and answer 3, 32, 8 1 10)  
`cpan> o conf prerequisites_policy follow`  
`cpan> o conf build_requires_install_policy yes`  
`cpan> o conf commit`  
`cpan> install Bundle::CPAN`  
`cpan> q`  
If it reported that some of the modules failed to install, just try again (they most likely failed because they were dependent on another of the modules in Bundle::CPAN that hadn't been installed yet):  
`sudo cpan`  
`cpan> install Bundle::CPAN`  
`cpan> q`
8. Install the more problematic CPAN modules that VRPipe requires using your OS package management system.  
`sudo yum install -y perl-XML-LibXSLT perl-Devel-Cover perl-XML-Parser`
9. Create an area you can download and install software that isn't in your OS's package management system. Add this location to environment variables for ease of use. The shell login script will be arranged in such a way that the software directory can be moved to a shared filesystem where another shell login script will be sourced, allowing changes to software and environment variables without having to alter the AMI.  
`cd; mkdir software; cd software`  
`echo "if [ -f /shared/software/.profile ]; then . /shared/software/.profile; fi" >> ~/.bash_profile`  
`perl -MCwd -e 'print q[if [ -z "$SOFTWAREDIR" ]; then export SOFTWAREDIR=], cwd, "; fi\n";' >> ~/.bash_profile`  
`mkdir bin`  
`echo export LOCALBIN=\$SOFTWAREDIR/bin >> ~/.bash_profile`  
`echo export PATH=\$LOCALBIN:\$PATH >> ~/.bash_profile`  
`mkdir src; echo export SRCDIR=\$SOFTWAREDIR/src >> ~/.bash_profile`  
`mkdir -p lib/perl5; echo export PERL5LIB=\$SOFTWAREDIR/lib/perl5 >> ~/.bash_profile`  
`source ~/.bash_profile`
10. Install Redis, a requirement of VRPipe. For VRPipe's purposes, Redis does not need to be configured in any way or made to run at boot time; it only needs to be placed in the PATH.  
`cd $SRCDIR; wget http://redis.googlecode.com/files/redis-2.6.14.tar.gz`  
`tar -xzf redis-2.6.14.tar.gz`  
`cd redis-2.6.14`  
`make`  
`cp src/redis-server src/redis-cli $LOCALBIN/`  
The number of connections you can make to the redis server is determined by the number of file descriptors allowed, so increase this in the OS:  
`sudo perl -e 'open($fh, ">>", "/etc/security/limits.conf"); print $fh qq[* hard nofile 131072\n* soft nofile 131072\n]'`  
(to confirm this worked, log out and back in an back in again and run `ulimit -n`, which should print 131072)
11. Use git to download the latest version of VRPipe, and make sure it is the stable version. Then install its CPAN dependencies (as with the previous CPAN module installations, you will have to monitor it for questions to answer, and on failure first just try installing again). Don't actually configure or install VRPipe though.  
`cd $SRCDIR; git clone git://github.com/VertebrateResequencing/vr-pipe.git; cd vr-pipe;`  
`git checkout master`  
Repeat `perl Build.PL` and `sudo ./Build installdeps` until the former no longer suggests you run the latter and instead asks a configuration question; you can ctrl-c to quit Build.PL at that point without answering any questions. Some of the CPAN modules may not install even on repeated retries, in which case follow the advice in the README file on how to install the problematic ones. For example:  
`sudo cpan`  
`cpan> force install Inline::Filters`  
`cpan> install JJNAPIORK/MooseX-Types-Parameterizable-0.07.tar.gz`  
`cpan> q`  
When all the dependencies have successfully installed, clean up the directory to be ready to use by the user of your AMI:  
`./Build realclean`  
Carry out some additional recommended setup for VRPipe:
`mkdir ~/.Inline; echo export PERL_INLINE_DIRECTORY=\$HOME/.Inline >> ~/.bash_profile`  
For use with the ec2 or sge_ec2 schedulers, VRPipe has an unadvertised dependency of VM::EC2, so install that manually:  
`sudo cpan VM::EC2`
12. Now that all the basic CPAN dependencies have been installed as root, set up local::lib to make it easy to subsequently install CPAN modules to $SOFTWAREDIR without root privileges. Also install cpan minus to make life even easier.  
`sudo cpan local::lib`  
`echo export PERL_LOCAL_LIB_ROOT=\$SOFTWAREDIR >> ~/.bash_profile`  
`echo export PERL_MB_OPT=\"--install_base \$SOFTWAREDIR\" >> ~/.bash_profile`  
`echo export PERL_MM_OPT=\"INSTALL_BASE=\$SOFTWAREDIR\" >> ~/.bash_profile`  
`source ~/.bash_profile`  
`curl -L http://cpanmin.us | perl - App::cpanminus`
13. Make available (but don't configure) SGE and Gluster, which are recommended for large-scale production use of VRPipe.  
**SGE**:  
`cd $SRCDIR; mkdir sge; cd sge`  
`wget http://arc.liv.ac.uk/downloads/SGE/releases/8.1.3/gridengine-8.1.3-1.el5.x86_64.rpm`  
`wget http://arc.liv.ac.uk/downloads/SGE/releases/8.1.3/gridengine-execd-8.1.3-1.el5.x86_64.rpm`  
`wget http://arc.liv.ac.uk/downloads/SGE/releases/8.1.3/gridengine-qmaster-8.1.3-1.el5.x86_64.rpm`  
`wget http://arc.liv.ac.uk/downloads/SGE/releases/8.1.3/gridengine-qmon-8.1.3-1.el5.x86_64.rpm`  
`sudo yum -y install *.rpm`  
`echo export SGE_ROOT=/opt/sge/ >> ~/.bash_profile`  
**Gluster**:  
`cd $SRCDIR; mkdir gluster; cd gluster`  
`wget http://download.gluster.org/pub/gluster/glusterfs/LATEST/RHEL/epel-6/x86_64/glusterfs-3.3.1-1.el6.x86_64.rpm`  
`wget http://download.gluster.org/pub/gluster/glusterfs/LATEST/RHEL/epel-6/x86_64/glusterfs-fuse-3.3.1-1.el6.x86_64.rpm`  
`wget http://download.gluster.org/pub/gluster/glusterfs/LATEST/RHEL/epel-6/x86_64/glusterfs-geo-replication-3.3.1-1.el6.x86_64.rpm`  
`wget http://download.gluster.org/pub/gluster/glusterfs/LATEST/RHEL/epel-6/x86_64/glusterfs-server-3.3.1-1.el6.x86_64.rpm`  
`sudo yum install -y *.rpm`  
`sudo yum install -y xfsprogs fuse fuse-libs`  
`sudo mkdir /shared; sudo chown ec2-user:ec2-user /shared`
14. Optionally, install gitflow, which may come in handy should you decide to do any development.  
`cd $SRCDIR`  
`wget --no-check-certificate -q -O - https://raw.github.com/nvie/gitflow/develop/contrib/gitflow-installer.sh | sudo bash`  
`sudo chown -R ec2-user:ec2-user gitflow`
15. Optionally, install whatever 3rd-party software you're most likely to use in your VRPipe pipelines, eg. some of the bioinformatics software we used for the 1000 genomes project and similar sequencing projects. When the version of software used in a pipeline could matter, it is installed with the version number in the executable name, with a symlink pointing to the latest version for convenience outside of VRPipe.  
**fastqcheck**:  
`cd $SRCDIR`  
`git clone git://github.com/VertebrateResequencing/fastqcheck.git; cd fastqcheck`  
`gcc -std=c99 readseq.c fastqcheck.c -o fastqcheck -lm`  
`cp fastqcheck $LOCALBIN/`  
**samtools**:  
`cd $SRCDIR`  
`git clone git://github.com/samtools/samtools.git; cd samtools`  
`nano Makefile` and edit the CFLAGS line by appending `-fPIC -m64` before using `ctrl-x, y, return` to save  
`make git-stamp`  
`cp samtools $LOCALBIN/samtools-0.1.19-44-g133e01b; ln -s $LOCALBIN/samtools-0.1.19-44-g133e01b $LOCALBIN/samtools`  
`cp bcftools/bcftools $LOCALBIN/bcftools-0.1.19-44-g133e01b; ln -s $LOCALBIN/bcftools-0.1.19-44-g133e01b $LOCALBIN/bcftools`  
`cp misc/bamcheck misc/plot-bamcheck $LOCALBIN/`  
`echo export SAMTOOLS=\$SRCDIR/samtools >> ~/.bash_profile`  
**bwa**:  
`cd $SRCDIR`  
`git clone git clone https://github.com/lh3/bwa.git; cd bwa`  
`git checkout 0.5.9` (0.5.9-r16 was used for the 1000 genomes project)  
`make`  
`cp bwa $LOCALBIN/bwa-0.5.9-r16`  
`make clean`  
`git checkout master`  
`make`  
`cp bwa $LOCALBIN/bwa-0.7.5a-r405; ln -s $LOCALBIN/bwa-0.7.5a-r405 $LOCALBIN/bwa`  
**gatk**:  
`cd $SRCDIR`  
`git clone https://github.com/broadgsa/gatk-protected.git; cd gatk-protected`  
`git checkout 1.2` (the version used for the 1000 genomes project)  
`ant`  
`cp -r dist $LOCALBIN/gatk-1.2; cp LICENSE $LOCALBIN/gatk-1.2`  
`ln -s $LOCALBIN/gatk-1.2 $LOCALBIN/gatk`  
`echo export GATK=\$LOCALBIN/gatk >> ~/.bash_profile`  
`ant clean`  
If your AMI will remain private and you are an academic non-profit, you can also install the latest version of gatk (otherwise do `cd ..; rm -fr gatk-protected`):  
`git checkout master; ant`  
`java -jar dist/GenomeAnalysisTK.jar --help` (to confirm it worked and find out the version)  
`cp -r dist $LOCALBIN/gatk-2.6-4-g3e5ff60`  
`ln -s $LOCALBIN/gatk-2.6-4-g3e5ff60 $LOCALBIN/gatk2`  
`echo export GATK2=\$LOCALBIN/gatk2 >> ~/.bash_profile`  
`ant clean`  
**picard**:  
`cd $SRCDIR`  
(if you want it, first get the version used for the 1000 genomes project)  
`wget http://downloads.sourceforge.net/project/picard/picard-tools/1.53/picard-tools-1.53.zip`   
`unzip picard-tools-1.53.zip`  
`mv picard-tools-1.53 $LOCALBIN/`  
(now get the latest version)  
`wget http://downloads.sourceforge.net/project/picard/picard-tools/1.93/picard-tools-1.93.zip`  
`unzip picard-tools-1.93.zip`  
`rm snappy-java-1.0.3-rc3.jar`  
`mv picard-tools-1.93 $LOCALBIN/; ln -s $LOCALBIN/picard-tools-1.93 $LOCALBIN/picard-tools`  
`echo export PICARD=\$LOCALBIN/picard-tools >> ~/.bash_profile`  
**R**:  
`cd $SRCDIR`  
`wget http://cran.r-project.org/src/base/R-3/R-3.0.1.tar.gz`  
`tar -xzf R-3.0.1.tar.gz; cd R-3.0.1`  
`sudo yum install -y gcc-gfortran gcc-c++ readline-devel`  
`./configure --prefix=$SOFTWAREDIR --enable-R-shlib --with-x=no`  
`make && make install`  
16. If this AMI will be made public, clean things up so it is secure:  
`sudo su`  
`find /root/.*history /home/*/.*history -exec rm -f {} \;`  
`find / -name "authorized_keys" -exec rm -f {} \;`  
`exit`
17. Go to the instance pane of your EC2 management console, select your instance, click the Actions button to open its menu, then click "Create Image (EBS AMI)".
![use actions menu to create image](imgs/guides/aws/ami_create_image.png)
18. In the Create Image wizard, provide a name and description and click "Yes, Create". (Doing this will log you out of your instance, after which you won't be able to log back in if you deleted authorized_keys - you have been warned.)  
![fill out the create image wizard](imgs/guides/aws/ami_create_wizard.png)
19. Visit your AMIs pane and wait for the process to complete.
![wait for the ami to be made](imgs/guides/aws/ami_create_wait.png)
20. If you deleted authorized_keys you can no longer log into the instance you launched to create this AMI, so terminate it.  
![terminate the unusable instance](imgs/guides/aws/ec2_terminate_instance.png)
21. You can now launch an instance with your AMI either from the AMIs pane using the "Launch" button, or by selecting it in the EC2 launch wizard. If you would like to make your AMI public (should not be necessary), that is beyond the scope of this guide. See [this Amazon guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AESDG-chapter-sharingamis.html) instead.