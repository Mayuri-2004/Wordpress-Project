# Deploying WordPress with MySQL using Docker Containers

##  Project Overview:
This project demonstrates how to **deploy and run WordPress** with a **MySQL database** using **Docker containers**.  
It provides a simple, portable, and consistent environment to run WordPress locally or for learning containerization.

---

## 🧱 Architecture Overview:

**Containers Used:**
| Service | Role | Docker Image |
|----------|------|---------------|
| 🐳 WordPress | Runs the WordPress CMS (Apache + PHP) | `wordpress:latest` |
| 🐬 MySQL | Stores WordPress data (posts, users, settings) | `mysql:latest` |

##  Followed the below steps to set up this project:
 ### Step 1: Launch a Instance

 ![](./Images/Instance.png)

 ---
 ### Step 2: SSH to PowerShell

 ![](./Images/ssh.png)

 ---
 ### Step 3:Docker Installation Commands

 ![](./Images/dockerinstall.png)

 ### Step 4:Start All Services

 ![](./Images/startservices.png)

 ---
 ### Step 5:Switch to root user

![](./Images/rootuser.png)

---
### Step 6:Create a mysql container

![](./Images/mysqlcont.png)

---
### Step 7:Create a Wordpress Container

![](./Images/wordpressCont.png)

---
### Step 8:Add Security rule

![](./Images/Addrule.png)

---
### Step 9:Check on browser with Public IP

![](./Images/WordpressLogin.png)

---
![](./Images/details.png)

---
![](./Images/wordpress.png)

---
## Conclusion:
This project shows how to easily set up and run WordPress with a MySQL database using Docker containers.  
It helped me understand how containers communicate with each other and how to manage multiple services using Docker.  

I learned how environment variables, volumes, and ports work in Docker.  
This project also improved my knowledge of container-based application deployment.  
