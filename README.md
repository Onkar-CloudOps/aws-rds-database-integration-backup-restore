<h1 align="center">☁️ AWS EC2 + Amazon RDS MySQL Integration</h1>
<h3 align="center">Database Backup &amp; Restore using mysqldump</h3>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws" />
  <img src="https://img.shields.io/badge/EC2-Linux-red?style=for-the-badge&logo=amazonec2" />
  <img src="https://img.shields.io/badge/Amazon-RDS-blue?style=for-the-badge&logo=amazonrds" />
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/MariaDB-105-003545?style=for-the-badge&logo=mariadb" />
  <img src="https://img.shields.io/badge/Linux-Shell-black?style=for-the-badge&logo=linux" />
</p>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [AWS Architecture](#️-aws-architecture)
- [Technologies & AWS Services](#️-technologies--aws-services)
- [Project Implementation](#-project-implementation)
- [Key Skills Demonstrated](#-key-skills-demonstrated)
- [Security Best Practices](#-security-best-practices)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)
- [Screenshots](#-screenshots)

---

## 📌 Project Overview

This hands-on AWS project demonstrates how to establish connectivity between an **AWS EC2 Linux instance** and **Amazon RDS MySQL**, perform database operations using **MariaDB 10.5** client tools, and execute database backup and restoration.

The project covers the complete workflow:

1. EC2 and RDS configuration
2. Database creation
3. Employee record management
4. SQL backup generation
5. Database restoration and verification

---

## 🏗️ AWS Architecture

```text
                 AWS CLOUD
                     |
          +----------------------+
          |     EC2 INSTANCE     |
          |                      |
          |    Amazon Linux      |
          |    MariaDB 105      |
          |    MySQL Client      |
          +----------------------+
                     |
                     |
             TCP PORT 3306
                     |
                     |
          +----------------------+
          |      AMAZON RDS      |
          |                      |
          |      MySQL DB        |
          |                      |
          |     Database: db1    |
          |                      |
          |    Table: employee   |
          +----------------------+
                     |
                     |
              MYSQLDUMP
                     |
                     v
          +----------------------+
          |   SQL BACKUP FILE    |
          |   dbbackupfile.sql   |
          +----------------------+
                     |
                     |
              RESTORE DATABASE
                     |
                     v
          +----------------------+
          |   VERIFY RECORDS     |
          |   employee table     |
          +----------------------+
```

---

## 🛠️ Technologies & AWS Services

| Technology | Implementation |
|---|---|
| AWS EC2 | Linux server |
| Amazon RDS | Managed MySQL database |
| Amazon Linux | Operating system |
| MariaDB 10.5 | MySQL client tools |
| MySQL | Database management |
| Linux Shell | Command-line operations |
| mysqldump | Database backup |
| GitHub | Version control and documentation |

---

## 🚀 Project Implementation

### 1️⃣ Launch EC2 Linux Instance

- Launched an EC2 Linux instance in AWS.
- Connected to the instance using SSH.
- Accessed the Linux terminal with root privileges.

### 2️⃣ Install MariaDB 10.5 Package

Installed MariaDB client tools on the EC2 instance.

```bash
yum install mariadb105 -y
```

Verify installation:

```bash
mysqldump --version
```

### 3️⃣ Configure Amazon RDS MySQL

- Created an Amazon RDS MySQL database instance.
- Configured database credentials.
- Retrieved the RDS endpoint.
- Configured RDS security group inbound rules.
- Allowed MySQL traffic on TCP port 3306 from the EC2 security group.

### 4️⃣ Connect EC2 Linux to RDS

Connected to the RDS MySQL database from the EC2 terminal.

```bash
mysql -h <RDS-ENDPOINT> -u admin -p
```

Verify database connectivity:

```sql
SHOW DATABASES;
```

### 5️⃣ Create Database

Created a database named `db1`.

```sql
CREATE DATABASE db1;

USE db1;
```

### 6️⃣ Create Employee Table

```sql
CREATE TABLE employee (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    designation VARCHAR(100),
    salary INT
);
```

### 7️⃣ Insert Employee Records

```sql
INSERT INTO employee VALUES
(12, 'akash', 'iOS developer', 80000),
(13, 'rakesh', 'android developer', 90000),
(14, 'nitesh', 'java developer', 45000),
(15, 'mahesh', 'sql developer', 90000);
```

Verify employee records:

```sql
SELECT * FROM employee;
```

### 8️⃣ Database Backup Using mysqldump

Exited the MySQL prompt and executed the backup command from the EC2 Linux terminal.

```bash
mysqldump -h <RDS-ENDPOINT> -u admin -p db1 > /dbbackupfile.sql
```

Verify backup:

```bash
ls -lh /dbbackupfile.sql
```

View backup contents:

```bash
less /dbbackupfile.sql
```

Press `q` to exit the file viewer.

### 9️⃣ Restore Database from SQL Backup

Restored the database backup into the RDS database.

```bash
mysql -h <RDS-ENDPOINT> -u admin -p db1 < /dbbackupfile.sql
```

### 🔟 Verify Database Restoration

Connected to RDS and verified the restored database.

```sql
USE db1;

SHOW TABLES;

SELECT * FROM employee;
```

Confirmed that the employee table and records were available after restoration.

---

---

## 🎯 Key Skills Demonstrated

- ☁️ AWS EC2 instance provisioning and Linux administration
- 🗄️ Amazon RDS MySQL database configuration
- 🔐 AWS Security Groups and database connectivity
- 🐧 Linux command-line administration
- 🐬 MariaDB 10.5 client installation
- 📊 MySQL database and table management
- 💾 Database backup using mysqldump
- ♻️ Database restoration and validation
- 📝 Git and GitHub documentation

---

## 🔐 Security Best Practices

- Never commit database passwords or credentials to GitHub.
- Use secure credential management.
- Allow RDS connectivity only from trusted security groups.
- Avoid public access to RDS unless explicitly required.
- Restrict permissions on SQL backup files.
- Store production database backups securely.

---

## 🚀 Future Enhancements

| Enhancement | AWS / DevOps Technology |
|---|---|
| Automated database backup | Shell Scripting |
| Scheduled database backups | Linux Cron |
| Backup storage | Amazon S3 |
| Backup retention | S3 Lifecycle Policies |
| Database monitoring | Amazon CloudWatch |
| Secure administration | AWS Systems Manager |
| Infrastructure automation | Terraform |

---

## 👨‍💻 Author

**Onkar Borse**

AWS Cloud & DevOps Engineer | iOS Developer

- GitHub: [Onkar-CloudOps](https://github.com/Onkar-CloudOps)

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/ab7fdc79-15e8-4ff4-9d8c-0160a047fb2b" alt="AWS Infrastructure" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/5b973750-209a-4660-9a22-a357510fade7" alt="MariaDB Installation" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/0f4e7e62-cad0-4276-ae3e-459f890dec30" alt="RDS Connection" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/51b883fd-d41a-4161-8610-cfb158a757ba" alt="Database Creation" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/ac11976a-2db9-4477-9076-96768b9ce87a" alt="Employee Records" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/0393ee35-b5ab-46b2-87d2-6ffb974ae445" alt="Backup Execution" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/88066923-98dc-496e-98f9-9b93c3e88e9b" alt="Backup Verification" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/ddb0cc76-505c-4910-ad3f-a9bf89cac627" alt="Pre-Restore State" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/ec448a14-f305-4770-a29d-1ddcd9c5396f" alt="Database Restore" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/885dd665-920a-4e52-bdf3-c8040f0eab20" alt="Restoration Verification" width="100%" />
    </td>
  </tr>
</table>

---

<p align="center">
  <b>Learning by Building | AWS Cloud | Linux | DevOps</b>
  <br/>
  ⭐ If you find this project useful, feel free to star the repository!
</p>
