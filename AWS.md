[Amazon Web Services](http://aws.amazon.com/) form Amazon's "Cloud", where you can run VRPipe, taking advantage of their compute nodes (EC2 instances), storage and databases. You pay only for what resources you use, and you can scale up to having as many nodes as you need, which makes it useful for quickly running VRPipe pipelines when you do not have the local computing infrastructure to handle the demand.

The following set of guides take you through every step needed to run VRPipe in Amazon's Cloud. If you're already familiar with AWS and know how to do certain things, you can skip the guides that are not VRPipe-specific. If you're already familiar with VRPipe, you can skip the guides that are not AWS-specific.

There are 4 special requirements to keep in mind for any successful VRPipe deployment (in the cloud or on local resources):

* You need a MySQL database server that is both readable and writable from all nodes in your cluster.
* You must have a shared filesystem, such that all nodes in your cluster can read and write to the same files (which is where your input and output data, and certain VRPipe directories should be stored).
* It must be possible to ssh from any node in your cluster to any other node, without requiring user interaction.
* For large clusters (more than hundreds of nodes), you should have a job scheduling system installed that is supported by VRPipe. Currently this means either LSF or SGE.

# Getting Started with AWS

1. [[Create an AWS account]] (not VRPipe-specific)
2. [[Launch an EC2 instance with an unconfigured VRPipe AMI]]

# Single Node Installation

VRPipe is mainly used to run "embarrassingly parallel" pipelines, where the more nodes in your cluster you have, the sooner your work completes. However, if you're just testing out VRPipe, or if you only plan on running very small/fast pipelines on very small datasets, you could run VRPipe on a single EC2 instance (eg. one with many cores and lots of memory).

In this situation most of the special requirements do not apply and you only need to worry about the database server. For very limited and light usage, you may not even need a MySQL server, instead using the simpler (zero-configuration) SQLite to handle VRPipe's database needs.

Assuming you're on an EC2 instance with an unconfigured VRPipe AMI you:

1. [[Set up RDS]] (not VRPipe-specific, optional but recommended) or alternatively, if using SQLite or a locally installed MySQL, skip this step.
2. [[Configure VRPipe]] using the database details from step 1 or by using SQLite, and the "local" scheduler.
3. [[Install VRPipe]] (not AWS-specific)
4. [[Create an AMI]] (not VRPipe-specific) of your running instance with a new name like 'my_single_instance_configured_vrpipe', so that if this one gets terminated you can immediately launch another instance that restores you to the point where you had completed steps 1-4.

Now you can [[transfer some input data|AWS Data Transfer]] to eg. the home directory on the launched instance and then [[use VRPipe normally|Basic Usage]]. Just be careful to transfer any result files somewhere else before terminating the instance, or your data will be lost.

# Multi-Node (Cluster) Installation

Starting on an EC2 instance with an unconfigured VRPipe AMI, choose either Automatic or Manual set up:

## Automatic Set Up
VRPipe comes bundled with a script that you can run on an EC2 instance that takes care of the 4 special requirements for you:

* [[Run the AWS Cluster script]]

This will leave you with VRPipe and SGE running on a new EC2 instance, backed by a Gluster shared filesystem. VRPipe will be using an RDS MySQL server. It will load balance SGE, launching and terminating new EC2 instances (with a new AMI it created of the launching instance) according to demand from jobs submitted to SGE. VRPipe will be ready to use; just [[transfer input data|AWS Data Transfer]] to the shared filesystem space (eg. /shared/data) and [[use VRPipe normally|Basic Usage]].

## Manual Set up
Doing "Automatic Set Up" in the previous section means giving control of your cluster to VRPipe. It will assume any EC2 instance of yours that uses the VRPipe AMI it creates is to be administered by itself. If instead you want to control your cluster of instances yourself (eg. you're using CloudFormation, StarCluster or any other way of managing your own AWS resources), you can just satisfy the special requirements yourself manually, either using your own knowledge or by following these guides:

1. [[Set up RDS]] (not VRPipe-specific)
2. [[Create a Gluster shared filesystem|Gluster on EC2]] (not VRPipe-specific) (no need to carry out the last 2 steps of the last section, since you can use the instance in the next guide)
3. [[Alter your SSH configuration|Non-interactive SSH]] (not VRPipe-specific) (continue to use this instance in the next guide)
4. [[Configure SGE]] (not VRPipe-specific), creating the final AMI with a name like 'unconfigured VRPipe on mounted Gluster with SGE'.

Starting with an EC2 instance running an AMI that satisfies the special requirements (eg. the AMI resulting from step 4 above):

1. [[Configure VRPipe]] using your MySQL database details, and the "LSF" or "SGE" scheduler (or the "sge_ec2" scheduler if you followed the "Satisfying the Special Requirements" section)
2. [[Install VRPipe]] on your shared filesystem (not AWS-specific), naming the final AMI something like 'configured VRPipe with Gluster and SGE'.

Now you can [[transfer some input data|AWS Data Transfer]] to your shared filesystem and then [[use VRPipe normally|Basic Usage]].