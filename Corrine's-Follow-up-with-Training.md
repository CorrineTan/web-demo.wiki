This application takes advantage of the various services offered by AWS such as Elastic Computer Cloud (EC2), Elastic Load Balancer (ELB), Relational Database Service (RDS), ElastiCache, Simple Storage Service (S3), Identity and Access Management (IAM), as well as CloudWatch and AutoScaling.

Following John's totorial, we were able to accomplish this goal through the following five levels:

(0) A basic version with all the components deployed on one single server. The web application is developed with PHP, using Apache as the web server, with MySQL as the database to store user upload information.

(1) Based on the basic version we developed in level (0), scale the application to two or more servers.

(2) Off load user uploads to S3.

(3) Dynamically scale the size of your server fleet according to the actual traffic to your web application.

(4) Implement a cache layer between the web server and the database server.

(5) Use CloudFront for content delivery.

(6) Use Kinesis Analytics to perform simple near realtime analysis for your web traffic. 

## **LEVEL 0 - Single EC2 Server Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide3.png" height="350" width="400" >

**Tasks break-down:**
1. Launch an EC2 Instance with Ubuntu 18.04, with SSH and Port 80 (HTTP) open
When SSH, note that the default username for Ubuntu AMI's is ubuntu, not ec2-user
2. Install: apt-get, mysql-server, mysql_secure_installation, awscli, apache2, php, libapache2-mod-php, php-mysql, php-curl, php-xml, php-memcached, php-mbstring, git
Prep-step such as restart apache2 service and clone git repo
Apache default user "www-data" should have the ownership of /var/www/html (Apache2 Server's default directory)
3. Create a MySQL database (web_demo) and a MySQL user, and import the demo data in web_demo.sql to the web_demo database
4. Update the config.php - "Database connection parameters" to use the db hostname, db name, username and password
5. Browser link: 
http://public-ip-address-of-your-ec2-instance/web-demo/index.php
6. Troubleshooting:  
Apache2 logs located in: /var/log/apache2/access.log and /var/log/apache2/error.log
7. Upload Large image (>20MB) for testing and should get into broken image issue. 

**Problem I got:** 
1. Upload Large image test_images/people.jpg (2.8MB) for testing and got into broken image issue:
How to upload large size files to Apache WebServer PHP:
https://www.rumahtulip.nl/blog/index.php/apache/how-to-increase-upload-file-size-limit-on-php-apache
Action: 
--- /etc/php/apache2/php.ini ----
upload_max_filesize = 100M
post_max_size = 100M

**Output:** 

original image: step_images/step1

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step0.png">

## **LEVEL 1 - Two EC2 Server with EFS and ELB Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/02/Level_1.png" height="350" width="400" >

**Tasks break-down:**
1. EFS 
Spin up a new EC2 instance and a EFS file system in the same VPC and subnet
Mount the EFS file system to EC2 and chown that mounted directory /efs
To avoid manually mount the EFS file system when the operating system is rebooted (can be verified by "df -h")
2. Install Apache and PHP and clone git same as LEVEL 0. But we use /efs to store the web application (so that the configs can be shared between instances) 
3. RDS
Launch a MySQL RDS instance. Use Mysql client to connect to it and import demo data to RDS db.
Modify config.php with RDS hostname, db name, username and password
4. ElasticCache
Use Redis cluster (php-redis module) to handle sessions
Modify config.php with session handler information
5. Create AMI of the existing EC2, and launch another one using this AMI
6. ALB
Create a target group (protocol: HTTP, port: 80) with the two EC2
8. Browser link:
http://elb-endpoint/web-demo/index.php
7. Troubleshooting 
Apache2 logs located in: /var/log/apache2/access.log and /var/log/apache2/error.log
Test connection using nslookup and telnet

**Problem I got:** 
1. Connection Timed out
``` 
ubuntu@ip-172-31-95-90:~$ sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 [[fs-0c607aeed639bd08b.efs.us-east-1.amazonaws.com](http://fs-0c607aeed639bd08b.efs.us-east-1.amazonaws.com/)](http:~//fs-0c607aeed639bd08b.efs.us-east-1.amazonaws.com/):/ /efs
--------------------------------
mount.nfs4: Connection timed out
``` 
https://docs.aws.amazon.com/efs/latest/ug/troubleshooting-efs-mounting.html#mount-hangs-fails-timeout

Edit the EFS's inbound rule to add Port 2049 open to EC2's Security Group.

2. Problem met when mounting EFS on EC2 automatically on rebook:
https://computingforgeeks.com/mount-aws-efs-file-system-on-ec2/ 

3. Got a blank page
``` 
/var/log/apache2/error.log:
--------------------------
[Fri Oct 14 12:09:44.242681 2022] [php7:error] [pid 17112] [client 52.94.133.138:6574] PHP Fatal error:  Uncaught PDOException: SQLSTATE[HY000] [2002] No such file or directory in /efs/web-demo/config.php:50\nStack trace:\n#0 /efs/web-demo/config.php(50): PDO->__construct('mysql:host=loca...', 'corrine', 'password')\n#1 /efs/web-demo/config.php(15): open_db_connection('localhost', 'web_demo', 'corrine', 'password')\n#2 /efs/web-demo/index.php(8): include('/efs/web-demo/c...')\n#3 {main}\n  thrown in /efs/web-demo/config.php on line 50
``` 
https://stackoverflow.com/questions/20723803/pdoexception-sqlstatehy000-2002-no-such-file-or-directory 
Modified the db_hostname to ip adress of the DB server fixed the issue.

4. All port I opened in EC2 Inbound rule after this step: (SG even need to open port for itself)

original image: step_images/step7

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step7.png">

**Output:** 

original image: step_images/step8 and step_images/step8_2

ELB works as we can see different servers when refreshing the page. And user session "sticks" because of the ElasticCache:

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step8_1.png">
<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step8_2.png">


## **LEVEL 2 - Two EC2 Server with S3 and ELB Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide5.png" height="350" width="400" >

**Tasks break-down:**
1. Create a S3 bucket 
2. Create a IAM role with S3 Full Access open to this created S3 bucket
3. Modify config.php s3 related configs
4. Troubleshooting:
/var/log/apache2/error.log

**Problem I got:** 
1. Blank page
S3 need to open access to public
 
**Output:** 
At this point I was able to see missing images, because the previously uploaded images are not available on S3:

original image: step_images/step8 and step_images/step10

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step10.png">

Newly uploaded images will go to S3 instead of local disk:

original image: step_images/step8 and step_images/step11

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step11.png">


## **LEVEL 3 - Scaling EC2 Servers with ASG**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide6.png" height="350" width="400" >

**Tasks break-down:**
1. Create a launch configuration using the AMI and IAM (S3 full permission) role
2. Create ASG with launch configuraiton
3. Create CloudWatch alarm against ELB response time. Create scale-in, scale-out ASG scaling policy respectively
4. Modify the "latency" value in config.php to simulate heavy/light workloads.

**Problem I got:** 
1. Ensure about which CW metrics is refering to the ELB response time
https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html#load-balancer-metrics-alb from here I believe it's "TargetResponseTime"

2. https://docs.amazonaws.cn/en_us/autoscaling/ec2/userguide/as-scaling-simple-step.html#policy-creating-aws-cli

3. 403 Forbidden for newly added instance

Check the /var/log/apache2/error.log found the error related to "Symbolic link":
```
[Sat Oct 15 02:02:06.548332 2022] [core:error] [pid 969] [client 172.31.2.226:38218] AH00037: Symbolic link not allowed or link target not accessible: /var/www/html/web-demo, referer: http://photoserveralb-842575293.us-east-1.elb.amazonaws.com/web-demo/index.php
```
Further Checking:
```
ubuntu@ip-172-31-2-139:/var/www/html$ ll web-demo
lrwxrwxrwx 1 root root 13 Oct 14 11:58 web-demo -> /efs/web-demo
```
https://unix.stackexchange.com/questions/20993/symbolic-link-not-allowed-or-link-target-not-accessible-apache-on-centos-6

**Output:** 

CloudWatch Alarms for scale-in and scale-out policies:

original image: step_images/step8 and step_images/step15

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step15.png">

ASG Event triggerd:

original image: step_images/step8 and step_images/step16

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step16.png">


Newly added EC2 instances:

original image: step_images/step8 and step_images/step14

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step14.png">


## **LEVEL 4 - Multi EC2 Servers with Database Cache (Redis)**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide7.png" height="350" width="400" >

**Tasks break-down:**
1. Using the same ElastiCache (Redis for me) instance for session sharing
2. Change the config.php with the Cache configruations and open a redis connection with port 6379

**Problem I got:** 
N/A for this Level 💯 

**Output:** 

Refresh the demo application in your browser, I was able to see that the “Fetching N records from the database.” message is now gone, indicating that the information you are seeing is obtained from ElastiCache:

original image: step_images/step8 and step_images/step20

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step20.png">

When uploading a new image, I was able to see this message again, indicating the cache is being updated:

original image: step_images/step8 and step_images/step19

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step19.png">

## **LEVEL 5 - Multi EC2 Servers with CDN(CloudFront)**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_5.png" height="350" width="400" >

**Tasks break-down:**

**Problem I got:** 

**Output:** 

## **LEVEL 6 - Multi EC2 Servers with Kinesis Analysis**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_6.png" height="350" width="400" >

**Tasks break-down:**

**Problem I got:** 

**Output:** 