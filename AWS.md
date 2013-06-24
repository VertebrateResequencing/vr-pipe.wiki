[Amazon Web Services](http://aws.amazon.com/) form Amazon's "Cloud", where you can run VRPipe, taking advantage of their compute nodes (EC2 instances), storage and databases. You pay only for what resources you use, and you can scale up to having as many nodes as you need, which makes it useful for quickly running VRPipe pipelines when you do not have the local computing infrastructure to handle the demand.

The following set of guides take you through every step needed to run VRPipe in Amazon's Cloud. If you're already familiar with AWS and know how to do certain things, you can skip the guides that are not VRPipe-specific. If you're already familiar with VRPipe, you can skip the guides that are not AWS-specific.

There are 4 special requirements to keep in mind for any successful VRPipe deployment (in the cloud or on local resources):

* You need a MySQL database server that is both readable and writable from all nodes in your cluster.
* You must have a shared filesystem, such that all nodes in your cluster can read and write to the same files (which is where your input and output data, and certain VRPipe directories should be stored).
* It must be possible to ssh from any node in your cluster to any other node, without requiring a password.
* For large clusters (more than hundreds of nodes), you should have a job scheduling system installed that is supported by VRPipe. Currently this means either LSF or SGE.

# Getting Started with AWS

1. [[Create an AWS account]] (not VRPipe-specific)
2. [[Launch an EC2 instance]] (not VRPipe-specific)

# Single Node Installation

VRPipe is mainly used to run "embarrassingly parallel" pipelines, where the more nodes in your cluster you have, the sooner your work completes. However, if you're just testing out VRPipe, or if you only plan on running very small/fast pipelines on very small datasets, you could run VRPipe on a single EC2 instance (eg. one with many cores and lots of memory).

In this situation most of the special requirements to not apply and you only need to worry about the database server. For very limited and light usage, you may not even need a MySQL server, instead using the simpler (zero-configuration) SQLite to handle VRPipe's database needs.

1. [[Obtain VRPipe]] (not AWS-specific)
2. [[Install VRPipe dependencies]] (not AWS-specific)
3. [[Install MySQL]] or [[Use RDS]] (not VRPipe-specific, optional but recommended) or do nothing if using SQLite
4. [[Configure VRPipe]] using the database details from step 3 or using SQLite, and the "local" scheduler (not AWS-specific)
5. [[Install VRPipe]]  (not AWS-specific)
6. [[Create an AMI]] (not VRPipe-specific) of your running instance, so that if this one gets terminated you can immediately launch another instance that restores you to the point where you had completed steps 1-5.

Now you can transfer some input data to eg. the home directory on the launched instance and then [[use VRPipe normally|BasicUsage]].

# Multi-Node (Cluster) Installation

1. [[Obtain VRPipe]] (not AWS-specific)
2. [[Install VRPipe dependencies]] (not AWS-specific)

Now choose either Automatic or Manual set up.

## Automatic Set Up
VRPipe comes bundled with a script that you can run on an EC2 instance that takes care of the 4 special requirements for you:

* [[Run the AWS Cluster script]]

This will leave you with VRPipe and SGE running on an EC2 instance, backed by a Gluster shared filesystem. VRPipe will be using an RDS MySQL server. It will load balance SGE, launching and terminating new EC2 instances (with an AMI it created of the launching instance) according to demand from jobs submitted to SGE. VRPipe will be ready to use; just transfer input data to the shared filesystem space (eg. /gluster/data) and [[use VRPipe normally|BasicUsage]].

## Manual Set up
Doing "Automatic Set Up" in the previous section means giving control of your cluster to VRPipe. It will assume any EC2 instance of yours that uses the VRPipe AMI it creates is to be administered by itself. If instead you want to control your cluster of instances yourself (eg. you're using CloudFormation, StarCluster or any other way of managing your own AWS resources), you can just satisfy the special requirements yourself manually, either using your own knowledge or by following the guides in the "Satisfying the Special Requirements" section.

Having satisfied the special requirements yourself, and having carried out the initial two "Multi-Node (Cluster) Installation" steps on an EC2 node that is part of your cluster, on its shared file system, complete the installation:

1. [[Configure VRPipe]] using your MySQL database details, and the "LSF" or "SGE" scheduler (not AWS-specific)
2. [[Install VRPipe]] on your shared filesystem (not AWS-specific)

Now you can transfer some input data to your shared filesystem and then [[use VRPipe normally|BasicUsage]].

## Satisfying the Special Requirements

### Shared Filesystem

1. [[Create a Gluster AMI]] (not VRPipe-specific)
2. [[Set up a Gluster shared filesystem|GlusterSetup]] (not VRPipe-specific)

### MySQL

* [[Use RDS]] (not VRPipe-specific)

### Password-less SSH

* alter .ssh/ ...

### Install SGE

1. get SGE...
2. ...

