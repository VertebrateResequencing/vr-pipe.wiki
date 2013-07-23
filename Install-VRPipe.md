VRPipe is comprised of Perl modules and scripts, none of which need any compilation. In theory to 'install' it (after completing [[configuration|configure vrpipe]]) you can just include the modules directory in your PERL5LIB and the scripts directory in your PATH.

However for use in production where you might have multiple people using the same installation, and where you'll need one version that doesn't change while things are running in production, and at least one other version to meanwhile test updates to VRPipe or changes you make yourself, you need at least 2 copies of VRPipe.

There are multiple sensible ways of dealing with this; the next 2 sections give installation examples. Pick the one that best suits your needs, or combine aspects of them both. Where example command lines are given, we assume you're following the guides elsewhere on this wiki for an Amazon EC2 deployment; adjust the command lines as appropriate for your own environment (ie. change directory and file paths).

# Build.PL install

If you're just one person using VRPipe, do not plan to do any development and testing of your own pipelines, and will just occasionally upgrade to the latest versions of VRPipe as they are released, you can have just 2 copies of VRPipe: the clone of the VRPipe git repository, and a 'properly' installed set of modules and scripts. Doing things this way is perhaps the easiest and most straight-forward way of installing.

1. Go to the root directory of your clone of the VRPipe git repository (where the README file is).  
`cd $SRCDIR/vr-pipe/`
2. Make sure that the contents of the directory reflect what you want to install. Eg. if this is your first install, make sure that you're on the master branch with `git status` and that you've successfully passed the test suite from this directory (part of [[configuration|configure vrpipe]]).
3. Carry out the install using the Build.PL script:  
`./Build install`  
Which will install VRPipe's Perl modules and scripts into your systems standard locations (which will typically require root permissions, unless you're using something like local::lib). It will list out what files it created in which locations.
4. Now when you use VRPipe on the cmdline (from any working directory) you are using the installed versions, but when you run tests with `./Build test` (from your git clone) you are using the files in the git repository. This means that in the future you can update the repository with `git pull` to get the latest VRPipe and run tests to make sure everything still works on your system, without affecting production VRPipe that might still be running in the background. Only when the tests pass (and you've followed any advice in the IMPORTANT_NOTES file) would you then stop your production vrpipe-server and then install the latest VRPipe by following step 3 again.

The disadvantage of this method is that the Build.PL installation system is unable to uninstall things, and some updates to VRPipe might delete files, and those files might cause problems if they're still installed after you upgrade. The IMPORTANT_NOTES file should warn you about these files, and you'll have to manually find and delete them.

# Environment Variable install
