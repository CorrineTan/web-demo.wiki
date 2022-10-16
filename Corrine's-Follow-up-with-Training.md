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

original image: step_images/step8_1 and step_images/step8_2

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

original image: step_images/step10

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step10.png">

Newly uploaded images will go to S3 instead of local disk:

original image: step_images/step11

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

original image: step_images/step15

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step15.png">

ASG Event triggerd:

original image: step_images/step16

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step16.png">


Newly added EC2 instances:

original image: step_images/step14

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step14.png">


## **LEVEL 4 - Multi EC2 Servers with Database Cache (Redis)**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide7.png" height="350" width="400" >

**Tasks break-down:**
1. Using the same ElastiCache (Redis for me) instance for session sharing
2. Change the config.php with the Cache configruations and open a redis connection with port 6379

**Problem I got:** 
N/A 

**Output:** 

When uploading a new image, I was able to see this message “Fetching N records from the database.”:

original image: step_images/step19

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step19.png">

Refresh the demo application in your browser, I was able to see that the “Fetching N records from the database.” message is now gone, indicating that the information you are seeing is obtained from ElastiCache:

original image: step_images/step20

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step20.png">


## **LEVEL 5 - Multi EC2 Servers with CDN(CloudFront)**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_5.png" height="350" width="400" >

**Tasks break-down:**
1. Create a CloudFront distribution with my S3 bucket as origin
2. Update S3 bucket policy provided by CloudFront
3. Modify config.php with CloudFront configs (baseurl)

**Problem I got:** 
N/A 

**Output:** 

When accessing the webpage, was able to see the request header was via CloudFormation:

original image: step_images/step21

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step21.png">

## **LEVEL 6 - Multi EC2 Servers with Kinesis Analysis**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_6.png" height="350" width="400" >

**Tasks break-down:**
0. Create a Kinesis Data Stream
1. Configure your Apache to log in JSON format, by modifying "/etc/apache2/apache2.conf" - "LogFormat"
2. Modify "/etc/apache2/sites-available/000-default.conf" to use access.log as custom log
3. Install amazon-kinesis-agent
4. Create a folder to store the checkpoint for Kinesis Agent to avoid "Kinesis Agent not starting : AccessDeniedException" issue
5. Modify "/etc/aws-kinesis/agent.json" with kinesis endpoint, checkpoing files, log files information
6. Checking updates with the agent: /var/log/aws-kinesis-agent
7. Update Launch Configuration of ASG with the newly configured EC2 (AMI)
8. Apache Benchmark tool (ab) to generate the web traffic automatically to have the streaming data
9. Create Kinesis Analytics Application - SQL Applications to check the client ips.

**Problem I got:** 
Kinesis no logs:
Error1: Missing a bracket in agent policy:
```
2022-10-15 06:05:17.316+0000  (main) com.amazon.kinesis.streaming.agent.Agent [INFO] Reading configuration from file: /etc/aws-kinesis/agent.json
2022-10-15 06:05:17.320+0000  (main) com.amazon.kinesis.streaming.agent.Agent [ERROR] Unhandled error.
com.amazon.kinesis.streaming.agent.config.ConfigurationException: Failed when reading configuration file: /etc/aws-kinesis/agent.json
……
Caused by: com.fasterxml.jackson.core.JsonParseException: Unexpected close marker '}': expected ']' (for Array starting at [Source: (FileInputStream); line: 7, column: 12])
at [Source: (FileInputStream); line: 13, column: 2]
……
```

Error2: Added Kinesis policy to the IAM role
```
2022-10-15 06:43:09.361+0000 (sender-30) com.amazon.kinesis.streaming.agent.tailing.AsyncPublisher [ERROR] AsyncPublisher[kinesis:web-access-log:/var/log/apache2/access.log]:RecordBuffer(id=2,records=6,bytes=1725) Retriable send error (com.amazonaws.services.kinesis.model.AmazonKinesisException: User: arn:aws:sts::974087204884:assumed-role/PhotoWebS3FullRole/i-0f3ba7d2b60126ff5 is not authorized to perform: kinesis:PutRecords on resource: arn:aws:kinesis:us-east-1:974087204884:stream/web-access-log because no identity-based policy allows the kinesis:PutRecords action (Service: AmazonKinesis; Status Code: 400; Error Code: AccessDeniedException; Request ID: d9b28198-4b74-5d65-8276-d925d11f30b9)). Will retry.
```
Error3: Added CloudWatch policy to the IAM role
```
2022-10-15 06:51:42.678+0000  (cw-metrics-publisher) com.amazon.kinesis.streaming.agent.metrics.CWPublisherRunnable [WARN] Could not publish 5 datums to CloudWatch
com.amazonaws.services.cloudwatch.model.AmazonCloudWatchException: User: arn:aws:sts::974087204884:assumed-role/PhotoWebS3FullRole/i-0f3ba7d2b60126ff5 is not authorized to perform: cloudwatch:PutMetricData because no identity-based policy allows the cloudwatch:PutMetricData action (Service: AmazonCloudWatch; Status Code: 403; Error Code: AccessDenied; Request ID: 118f9070-aad6-41b3-bfe7-e85f635a3462)
```
Error4: Got the whole architecture opened for a week, then got into 504 gateway error when opening the webpate. Checked the /var/log/apache2/error.log:

```
[Sun Oct 16 05:48:42.182049 2022] [php7:error] [pid 29759] [client 172.31.2.39:22270] PHP Fatal error:  Uncaught PDOException: SQLSTATE[HY000] [2002] Connection timed out in /efs/web-demo/config.php:50\nStack trace:\n#0 /efs/web-demo/config.php(50): PDO->__construct('mysql:host=172....', 'corrine', 'password')\n#1 /efs/web-demo/config.php(15): open_db_connection('172.31.6.229', 'web_demo', 'corrine', 'password')\n#2 /efs/web-demo/index.php(8): include('/efs/web-demo/c...')\n#3 {main}\n  thrown in /efs/web-demo/config.php on line 50
[Sun Oct 16 05:50:29.294380 2022] [php7:error] [pid 29759] [client 52.94.133.137:30197] PHP Fatal error:  Uncaught PDOException: SQLSTATE[HY000] [2002] Connection timed out in /efs/web-demo/config.php:50\nStack trace:\n#0 /efs/web-demo/config.php(50): PDO->__construct('mysql:host=172....', 'corrine', 'password')\n#1 /efs/web-demo/config.php(15): open_db_connection('172.31.6.229', 'web_demo', 'corrine', 'password')\n#2 /efs/web-demo/index.php(8): include('/efs/web-demo/c...')\n#3 {main}\n  thrown in /efs/web-demo/config.php on line 50
```
Turns out the RDS went into sleep automatically.

Finally looks correct:
```
2022-10-15 06:53:09.927+0000  (FileTailer[kinesis:web-access-log:/var/log/apache2/access.log].MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.tailing.FileTailer [INFO] FileTailer[kinesis:web-access-log:/var/log/apache2/access.log]: Tailer Progress: Tailer has parsed 14 records (3794 bytes), transformed 0 records, skipped 0 records, and has successfully sent 11 records to destination.
2022-10-15 06:53:09.933+0000  (Agent.MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.Agent [INFO] Agent: Progress: 14 records parsed (3794 bytes), and 11 records sent successfully to destinations. Uptime: 180055ms
2022-10-15 06:53:39.927+0000  (FileTailer[kinesis:web-access-log:/var/log/apache2/access.log].MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.tailing.FileTailer [INFO] FileTailer[kinesis:web-access-log:/var/log/apache2/access.log]: Tailer Progress: Tailer has parsed 17 records (4794 bytes), transformed 0 records, skipped 0 records, and has successfully sent 17 records to destination.
2022-10-15 06:53:39.934+0000  (Agent.MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.Agent [INFO] Agent: Progress: 17 records parsed (4794 bytes), and 17 records sent successfully to destinations. Uptime: 210055ms
2022-10-15 06:53:42.849+0000  (cw-metrics-publisher) com.amazon.kinesis.streaming.agent.metrics.CWPublisherRunnable [INFO] Successfully published 5 datums.
2022-10-15 06:54:09.927+0000  (FileTailer[kinesis:web-access-log:/var/log/apache2/access.log].MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.tailing.FileTailer [INFO] FileTailer[kinesis:web-access-log:/var/log/apache2/access.log]: Tailer Progress: Tailer has parsed 19 records (5336 bytes), transformed 0 records, skipped 0 records, and has successfully sent 17 records to destination.
2022-10-15 06:54:09.933+0000  (Agent.MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.Agent [INFO] Agent: Progress: 19 records parsed (5336 bytes), and 17 records sent successfully to destinations. Uptime: 240055ms
2022-10-15 06:54:39.927+0000  (FileTailer[kinesis:web-access-log:/var/log/apache2/access.log].MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.tailing.FileTailer [INFO] FileTailer[kinesis:web-access-log:/var/log/apache2/access.log]: Tailer Progress: Tailer has parsed 21 records (5878 bytes), transformed 0 records, skipped 0 records, and has successfully sent 17 records to destination.
2022-10-15 06:54:39.933+0000  (Agent.MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.Agent [INFO] Agent: Progress: 21 records parsed (5878 bytes), and 17 records sent successfully to destinations. Uptime: 270055ms
2022-10-15 06:55:09.927+0000  (FileTailer[kinesis:web-access-log:/var/log/apache2/access.log].MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.tailing.FileTailer [INFO] FileTailer[kinesis:web-access-log:/var/log/apache2/access.log]: Tailer Progress: Tailer has parsed 23 records (6420 bytes), transformed 0 records, skipped 0 records, and has successfully sent 22 records to destination.
2022-10-15 06:55:09.933+0000  (Agent.MetricsEmitter RUNNING) com.amazon.kinesis.streaming.agent.Agent [INFO] Agent: Progress: 23 records parsed (6420 bytes), and 22 records sent successfully to destinations. Uptime: 300055ms
```

**Output:** 

Kinesis Agent successfully started:
original image: step_images/step24

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step24.png">

Kinesis Analysis Report Generated:

original image: step_images/step25

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step25.png">

Find out the inventors: capture client IP addresses in the web server logs behind an ELB
https://aws.amazon.com/premiumsupport/knowledge-center/elb-capture-client-ip-addresses/

Basically edit the LogFormat in /etc/apache2/apache2.conf.

Able to see Kinesis Metrics:

original image: step_images/step27

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step27.png">

Was able to check the invader's public IP address (I use Apache BenchMark tool so it's should be my IP address)

original image: step_images/step28

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step28.png">