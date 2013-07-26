[Gluster](http://www.gluster.org/) is a high-performance shared file system that can be deployed in Amazon's EC2 cloud.

As explained in their [user guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Storage.html), an EC2 instance can have 2 types of storage: the "ephemeral" instance store of the host computer's internal hard drives, and the external EBS volumes, which can be thought of similar to plugging in an external drive to a desktop computer. In both cases, the data you store there is only accessible to a single instance at any one time. The main difference between them is what happens when you terminate an instance. Data stored on the ephemeral drive is lost: imagine destroying a desktop computer and smashing its internal hard drive when you do so. Meanwhile data on the EBS volume is still there, since it was on an external drive that you didn't smash up. That said, by default (and typically recommended), you can configure an instance (when you first launch it) to delete its EBS volume(s) when you terminate it as well. If you chose to keep the EBS volume instead, you can then reattach it to another instance, like plugging the external drive into a new computer.

VRPipe, however, needs to read from and write files to the same volume from many different instances at once: it needs a shared file system. Amazon does have a third storage type, S3, that could theoretically be used for this purpose, because the data stored is accessible from multiple instances. However, it does not present a hard-drive-like block-level storage, so can't be mounted like a normal drive. There are emulation layers that can make S3 seem like a normal mountable drive, but they are limited and slow.

A traditional solution might be to configure an NFS share. You can do this if you know how, and it may work, but the performance will not scale and it may become a large bottleneck if you need to have 1000s of instances reading and writing to your file system at once. Instead we recommend using Gluster.

With Gluster you dedicate some number of cheap instances to serving your filesystem. Each instance mounts 1 or more EBS volumes. Gluster effectively pools all the storage in the EBS volumes together and presents them as a single mountable volume. Your separate instances running VRPipe then mount that special volume. Performance and volume size can be scaled up simply by adding more Gluster instances.

The following guide shows you how to get started with an example 2-instance Gluster volume. It assumes you're using instances running our unconfigured VRPipe AMI, which has Gluster installed (but unconfigured).

1. Launch a t1.micro instance running with 1GB EBS attached as /dev/sdb set to not delete on termination, in the same security group as your VRPipe instances will be launched.
2. Install Gluster if it hasn't already been installed (it has been on our public unconfigured VRPipe AMI).
3. Set the Gluster daemon to start at boot time:  
`sudo chkconfig glusterd on`  
`sudo rm /var/lib/glusterd/glusterd.info`  
4. If the EBS volume is new and unformatted, format it now:  
`sudo fdisk /dev/sdb` and answer `m`, `n`, `p`, `1`, `enter`, `enter`, `w`  
`sudo mkfs.xfs -f /dev/sdb1`
5. Mount the volume:  
`sudo mkdir -p /mnt/ebs`  
`sudo chown ec2-user:ec2-user /mnt/ebs`  
`su; nano /etc/fstab` and add the line `/dev/sdb1 /mnt/ebs xfs rw,user,auto 0 0` and then save the file and `exit` su.  
`mount /mnt/ebs`
6. [[Create an AMI]] of this instance with a new name like 'my_gluster_install.
7. Terminate the original instance and launch 2 new t1.micros running the new AMI; they should end up with their own independent copies of the formatted EBS volume, mounted as /mnt/ebs.
8. Chose one of the instances and consider it the 'master', and on it probe the other one:
`sudo gluster peer probe internal-hostname-of-the-other-one`  
(`sudo gluster peer status` on the other shows it worked)
9. Create a gluster volume that replicates the data from the master to the other instance (like having raid 1):  
`sudo gluster volume create gv0 replica 2 <master-internal-hostname>:/mnt/ebs <other-internal-hostname>:/mnt/ebs`  
`sudo gluster volume start gv0`  

You now have a mountable Gluster volume. Go to a configured and installed VRPipe EC2 instance and mount it:

1. Install glusterfs if it isn't already installed (it is if you based your configured VRPipe AMI on our public unconfigured VRPipe AMI)`
2. Mount the Gluster volume:  
`sudo mkdir /shared`  
`sudo chown ec2-user:ec2-user /shared`  
#sudo mount -t glusterfs ip-10-48-99-111:/gv0 /gluster
`su; nano /etc/fstab`, add the line `<master-internal-hostname>:/gv0 /gluster glusterfs defaults 0 0`, save and `exit`  
`sudo mount /shared`

Now /shared is a shared disk! You can now move your files (including software installed to your home directory, which may include VRPipe itself) to the shared disk, and update your environment variables. If your configured AMI was based on our public unconfigured AMI, you can do this by:

1. `cd; mv software /shared/`
cd /gluster/src/vr-pipe/
cp ~/.bash_profile /gluster/vrpipe/.profile
# edit PATH and PERL5LIB to be correct in the copy, including export PERL_INLINE_DIRECTORY="$GLUSTER/vrpipe/.Inline"
# edit the original to just source the new one
mkdir /gluster/vrpipe/.Inline
perl Build.PL # and reanswer all path-based questions
rm -fr ~/keys
rm -fr ~/.Inline

Now that you have a working VRPipe system on Gluster, [[Create an AMI]] of this instance with a new name like 'vrpipe gluster configured'. Terminate any existing VRPipe instances and launch a new one with the new AMI.
