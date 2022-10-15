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

** Tasks break-down: **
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

** Problem I got: ** 
1. Upload Large image test_images/people.jpg (2.8MB) for testing and got into broken image issue:
How to upload large size files to Apache WebServer PHP:
https://www.rumahtulip.nl/blog/index.php/apache/how-to-increase-upload-file-size-limit-on-php-apache
Action: 
--- /etc/php/apache2/php.ini ----
upload_max_filesize = 100M
post_max_size = 100M

** Output: ** 

<img src="https://github.com/CorrineTan/web-demo/blob/master/steps_images/step1.png">

## **LEVEL 1 - Two EC2 Server with EFS and ELB Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/02/Level_1.png" height="350" width="400" >


## **LEVEL 2 - Two EC2 Server with S3 and ELB Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide5.png" height="350" width="400" >


## **LEVEL 3 - Scaling EC2 Servers with ASG**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide6.png" height="350" width="400" >


## **LEVEL 4 - Multi EC2 Servers with ElastiCache (Redis)**


<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide7.png" height="350" width="400" >


## **LEVEL 5 - Multi EC2 Servers with CDN(CloudFront)**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_5.png" height="350" width="400" >


## **LEVEL 6 - Multi EC2 Servers with Kinesis Analysis**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_6.png" height="350" width="400" >

