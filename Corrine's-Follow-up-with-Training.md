This application takes advantage of the various services offered by AWS such as Elastic Computer Cloud (EC2), Elastic Load Balancer (ELB), Relational Database Service (RDS), ElastiCache, Simple Storage Service (S3), Identity and Access Management (IAM), as well as CloudWatch and AutoScaling.

Following John's totorial, we were able to accomplish this goal through the following five levels:

(0) A basic version with all the components deployed on one single server. The web application is developed with PHP, using Apache as the web server, with MySQL as the database to store user upload information.

(1) Based on the basic version we developed in level (0), scale the application to two or more servers.

(2) Off load user uploads to S3.

(3) Dynamically scale the size of your server fleet according to the actual traffic to your web application.

(4) Implement a cache layer between the web server and the database server.

(5) Use CloudFront for content delivery.

(6) Use Kinesis Analytics to perform simple near realtime analysis for your web traffic. 

**(0) LEVEL 0 - Single EC2 Server Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide3.png" height="350" width="400" >


**(1) LEVEL 1 - Two EC2 Server with EFS and ELB Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/02/Level_1.png" height="350" width="400" >


**(2) LEVEL 2 - Two EC2 Server with S3 and ELB Web Application**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide5.png" height="350" width="400" >


**(3) LEVEL 3 - Scaling EC2 Servers with ASG**

<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide6.png" height="350" width="400" >


**(4) LEVEL 4 - Multi EC2 Servers with ElastiCache (Redis)**


<img src="http://www.qyjohn.net/wp-content/uploads/2017/03/Slide7.png" height="350" width="400" >


**(5) LEVEL 5 - Multi EC2 Servers with CDN(CloudFront)**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_5.png" height="350" width="400" >


**(6) LEVEL 6 - Multi EC2 Servers with Kinesis Analysis**

<img src="http://www.qyjohn.net/wp-content/uploads/2015/01/Level_6.png" height="350" width="400" >

