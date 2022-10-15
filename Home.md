This application takes advantage of the various services offered by AWS such as Elastic Computer Cloud (EC2), Elastic Load Balancer (ELB), Relational Database Service (RDS), ElastiCache, Simple Storage Service (S3), Identity and Access Management (IAM), as well as CloudWatch and AutoScaling.

Following John's totorial, we were able to accomplish this goal through the following five levels:

(0) A basic version with all the components deployed on one single server. The web application is developed with PHP, using Apache as the web server, with MySQL as the database to store user upload information.

(1) Based on the basic version we developed in level (0), scale the application to two or more servers.

(2) Off load user uploads to S3.

(3) Dynamically scale the size of your server fleet according to the actual traffic to your web application.

(4) Implement a cache layer between the web server and the database server.

(5) Use CloudFront for content delivery.

(6) Use Kinesis Analytics to perform simple near realtime analysis for your web traffic. 

**(0) LEVEL 0**

![LEVEL 0](http://www.qyjohn.net/wp-content/uploads/2017/03/Slide3.png)

**(1) LEVEL 1**

![LEVEL 1](http://www.qyjohn.net/wp-content/uploads/2017/02/Level_1.png)

**(1) LEVEL 2**

![LEVEL 2](http://www.qyjohn.net/wp-content/uploads/2017/03/Slide5.png)

**(1) LEVEL 3**

![LEVEL 3](http://www.qyjohn.net/wp-content/uploads/2017/03/Slide6.png)

**(1) LEVEL 4**

![LEVEL 4](http://www.qyjohn.net/wp-content/uploads/2017/03/Slide7.png)


**(1) LEVEL 5**

![Web Demo](http://www.qyjohn.net/wp-content/uploads/2015/01/Level_5.png)


**(1) LEVEL 6**

![Web Demo](http://www.qyjohn.net/wp-content/uploads/2015/01/Level_6.png)

