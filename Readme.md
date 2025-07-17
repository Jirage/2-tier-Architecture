# WordPress Deployment on LAMP Stack with 2-Tier Architecture (Amazon Linux)

This project explains how to deploy a WordPress website on an AWS EC2 instance using the **LAMP stack** (Linux, Apache, MySQL, PHP), with a secure **2-Tier architecture**:
- WordPress hosted in the **public subnet**
- MySQL database server in the **private subnet**

It also enables WordPress theme uploads via **vsFTP**.

---


##  Architecture

![](./image/Artitecture.png) <!-- Replace with correct image path if different -->

###  Key Highlights:
- **Public Subnet**: Hosts WordPress (Apache + PHP)
- **Private Subnet**: Hosts MySQL Database Server
- **NAT Gateway**: Allows secure outbound internet access from the private subnet
- **Security Groups**: 
  - App SG allows HTTP/SSH access from the internet
  - DB SG allows MySQL only from App SG

---

##  Installation Steps

### 1.  Launch EC2 Instances
- One instance in **public subnet** (WordPress Server)
- One instance in **private subnet** (MySQL Database Server)

---

### 2.  Install LAMP Stack (on WordPress EC2 - public subnet)
```bash
sudo yum update -y
sudo yum install httpd php php-mysqlnd php-fpm php-json php-mbstring -y
sudo systemctl start httpd
sudo systemctl enable httpd
```
### 3.  Download and Extract WordPress
```
cd /var/www/html
sudo wget https://wordpress.org/latest.tar.gz
tar -xvzf latest.tar.gz
```
![](./image/sc5.jpg)
![](./image/sc3.jpg)
![](./image/sc4.jpg)


### Install WordPress Connector
```
sudo yum install php8.4-mysqlnd.x86_64
```
### 5.  Access WordPress
```
Visit:
http://<Your-Public-IP>/wordpress
```
![](./image/sc10.jpg)
### 6.  MySQL Setup (on private EC2 instance)
```
sudo yum install mysql-server -y
sudo systemctl start mysqld
sudo systemctl enable mysqld
mysql -u root -p
```

![](./image/sc7.jpg)
### Inside MySQL:
```
CREATE DATABASE wordpressdb;
GRANT ALL PRIVILEGES ON wordpressdb.* TO 'root'@'%' IDENTIFIED BY 'root';
FLUSH PRIVILEGES;
```
### 7.  WordPress Setup Credentials
Use the following credentials on WordPress setup screen:
Database Name: wordpressdb  
Username: root  
Password: root  
Database Host:
 ```
 <Private IP of MySQL EC2> 
```
![](./image/sc8.jpg)
### 8. Site Setup
```
Site Title: TechBlog  
Username: root  
Password: root  
Email: t@gmail.com  
```

### 9.  Grant WordPress Directory Permissions
```
sudo chmod -R 777 wordpress
```

### 10. Complete WordPress Installation
```
Access WordPress site:
http://<Your-Public-IP>/wordpress
```
![](./image/sc9.jpg)
### Enable Theme Upload via FTP (vsFTPD Setup)
### 11.Install and Configure vsFTPD
```
sudo yum install vsftpd -y
sudo systemctl start vsftpd
sudo systemctl enable vsftpd
```
##  Update EC2 Security Group to allow ports 20 and 21.
### 12.Add FTP User and Set Permissions
```
sudo useradd vsftp
sudo passwd vsftp
sudo gpasswd -a vsftp apache
sudo chown -R vsftp:apache /var/www/html/
sudo systemctl restart vsftpd
```
### 13. WordPress FTP Settings (during theme upload)
```
Hostname: localhost  
FTP Username: vsftp  
FTP Password: root  
```

## Post Deployment
* Login to WordPress Admin Panel

* Add new posts

* Install & activate new themes via FTP

# Summary
## This project shows how to:

* Deploy WordPress on Amazon EC2 using a LAMP stack

* Set up MySQL in a private subnet for better security

* Enable FTP-based theme upload using vsFTPD