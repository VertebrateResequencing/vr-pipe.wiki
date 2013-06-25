An EC2 instance ('node') is a machine you can ssh to and run software on. The operating system and available software is determined by an Amazon Machine Image (AMI).

This guide will show how to launch an instance that has VRPipe almost ready to use, but not actually configured or installed. Such an instance is a good starting point for quickly getting going with VRPipe, since the time-consuming part (installing VRPipe's many dependencies) is already done.

(If you're already familiar with launching EC2 instances, in brief the idea is to launch an instance of any type and either choose the VRPipe AMI we provide for public use, or to create your own AMI based on your preferred OS, with VRPipe's dependencies installed.)

