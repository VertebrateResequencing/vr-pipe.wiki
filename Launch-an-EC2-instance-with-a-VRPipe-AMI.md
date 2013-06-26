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
![choose the Classic Wizard](imgs/guides/aws/ec2_launch_wizard_2a.png)
If using your own AMI, select the "My AMIs" tab and pick it from the list:
![choose the Classic Wizard](imgs/guides/aws/ec2_launch_wizard_2b.png)
If you want to create your own AMI, start by basing it on an existing AMI such as one of those listed in the "Quick Start" tab:
![choose the Classic Wizard](imgs/guides/aws/ec2_launch_wizard_2c.png)
6. Choose the number and type of instance. The type determines the performance of the machine, as explained in the drop-down menu. Make sure that if you have other instances you place this new instance into the same subnet or availability zone as them.
![choose the Classic Wizard](imgs/guides/aws/ec2_launch_wizard_3.png)
7. You probably won't need to change anything on the next 3 screens of the wizard; just click Continue on them all.
![just click Continue](imgs/guides/aws/ec2_launch_wizard_4.png)
![just click Continue](imgs/guides/aws/ec2_launch_wizard_5.png)
![just click Continue](imgs/guides/aws/ec2_launch_wizard_6.png)
8. If this is your first time launching an instance, choose 'Create a new Key Pair', enter a name for the pair, and click to download your key pair. Keep this file in a safe place; you'll need it later to ssh into your instance.
![make a new key pair](imgs/guides/aws/ec2_launch_wizard_7a.png)
If you already have a Key Pair, select 'Choose from your existing Key Pairs' and select the one you made before.
![use an existing key pair](imgs/guides/aws/ec2_launch_wizard_7b.png)
9. If you've never created a Security Group before (or never created one suitable for a cluster of communicating instances)
