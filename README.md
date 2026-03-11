# Amazon-Elastic-File-System 
Amazon Elastic File System (EFS) examples and guides for scalable, serverless file storage. Includes setup scripts, integration with EC2/Lambda, performance tuning, and best practices for secure, cost‑efficient cloud applications.

## Key Features and How It Works:
- Centralized Storage: EFS acts as a shared network drive that multiple EC2 instances can connect to at the same time.
- Automatic Scaling: EFS automatically scales storage capacity and performance as you add or remove files, so you don't need to manually provision storage.
- High Availability: EFS stores data redundantly across multiple Availability Zones within an AWS region, providing high durability
and availability. If an instance or an entire Availability Zone fails, your data remains accessible from other
instances in different zones.
- Simplified Access: EFS uses the standard NFSv4 (Network File System) protocol, allowing you to mount the file system and
access files using standard file I/0 operations, just like a local drive. This makes it easy to integrate with
existing Linux-based applications.

## Steps to create EFS:
1. Create instance using Linux as OS.
2. When creating the instance, Under "Network settings" option click on edit.
3. Under subnet choose an AZ for the instance.
4. Under Inbound Security Group Rules click on add security group rule.
5. Under type select NFS and under source type Anywhere.
6. Click on Launch instance and create the instance.
7. Similarly create another instance but while creating another instance, choose
 different AZ.
8. In a new tab search EFS and click on Create file system.
9. Give a name to the file system.
10. Scroll down and click on customize.
11. Scroll down and click on next.
12. Under network access and remove the AZ which does not have your 2 instances.
13. After that remove the default security groups and add the security groups of the instances and click on next.
14. Ignore the policies and click on next and then click on create.
15. Connect both the instances.
16. Write these commands in both the instances.
    - sudo su root
    - mkdir efs
    - cd efs
    - yum install amazen-efs-utils
    - cd ..
17. Go to EFS ------> file systems there you will get a file system id click on that
after that click on attach.
18. Here you will get 2 options, "mount via DNS" and "mouunt via IP" select mount via DNS.
and copy the command under "Using the EFS mount helper:" and paste it in both the
instance. then in one of the instance write this command.
  - cd efs
  - touch file.txt<br/>
Now if you observe, the file created in one instance is reflected in the other instance as well.
