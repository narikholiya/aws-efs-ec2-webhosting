````markdown
# Multi-AZ Web Hosting with Amazon EFS + EC2

Hi everyone 👋,  
This is a hands-on project I worked on to understand **AWS storage (EBS vs EFS)** and how to build a **high availability web hosting architecture** using **EC2 instances**.

---

## What I Did
- Launched **two EC2 instances** in different Availability Zones for redundancy.  
- Created an **Amazon EFS file system** and mounted it on both instances.  
- Mounted the EFS directly at `/var/www/html` (the Apache document root).  
- Stored my own creative `index.html` page inside EFS → both EC2s now serve the **same webpage**.  
- Tested by updating the file once → changes instantly reflected on both servers 🎉  

---

## rchitecture
- **2× EC2 instances** (Amazon Linux 2) in different AZs  
- **1× Amazon EFS** with mount targets in each AZ  
- **Apache (httpd)** serving web content from EFS  
- **Security Groups**: allowed HTTP (80) + NFS (2049)  

*(I’ve also added a diagram in this repo for better visualization 🖼️)*  

---

## How You Can Try It
1. Launch two EC2 instances in different AZs.  
2. Create an EFS file system and mount targets.  
3. Install required packages:  
   ```bash
   sudo yum update -y
   sudo yum install -y amazon-efs-utils httpd
   sudo systemctl enable --now httpd
````

4. Mount EFS on Apache’s web root:

   ```bash
   sudo mount -t efs -o tls <EFS_ID>:/ /var/www/html
   ```
5. Save an `index.html` file in `/var/www/html`.
6. Open the public IP of either EC2 → you’ll see the same webpage.

---

## 📊 Key Learning

* **EBS** → storage for a single instance (databases, OS disks).
* **EFS** → shared storage across multiple instances (great for HA web hosting).
* Mounting EFS on `/var/www/html` makes Apache serve the same content everywhere.

---

## ✨ About Me

I’m **Narendra Kholiya**, a Cloud & DevOps enthusiast 🌐.
Currently exploring AWS architectures, high availability, and automation.

---

Thanks for checking out this repo 
If you liked it, feel free to ⭐ the repo and connect with me!

```
```
