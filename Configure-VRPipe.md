Before VRPipe can be used it must be configured. This process tells VRPipe about essential things like the database connection details and where to store its own working files. Completing the process generates a SiteConfig.pm perl module which will be installed along with all the other VRPipe modules when you install it.

(If you are on a shared system where multiple different teams may want to use VRPipe independently, by installing to your own area that is only in your own team's PERL5LIB, you can have a VRPipe configuration that is unique to your team, such that VRPipe will connect to your team's database and not anyone else's.)

Another time you may need to configure VRPipe is when you upgrade to a new version that has new options to set. The IMPORTANT_NOTES file in the VRPipe repository will point out if there are new options to consider. The procedure for updating your configuration is identical to the first-time configuration explained below, except that you will find your previous configuration choices already filled out as defaults, which you can keep by just hitting return.

Before starting you should already have completed the [[Install VRPipe Dependencies]] guide and you should be able to do [[non-interactive SSH]]. Some example command lines given below assume you are using our public unconfigured VRPipe AMI on an Amazon EC2 instance; adjust them (eg. change directory and file locations) as appropriate for your working environment.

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

