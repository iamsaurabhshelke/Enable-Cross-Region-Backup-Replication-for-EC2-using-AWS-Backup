#  Enable Cross-Region Backup Replication for EC2 using AWS Backup

This project demonstrates how to configure **cross-region backup replication** for an Amazon EC2 instance using **AWS Backup**.

The objective is to ensure **data durability**, **disaster recovery readiness**, and **business continuity** by automatically copying EC2 backups from a primary AWS region to a secondary (disaster recovery) region.


##  Architecture

```
User
  ↓
AWS Management Console
  ↓
AWS Backup Service
  ↓
Backup Plan (ec2-cross-region1-plan)
  ↓
Primary Backup Vault (us-east-1)
  ↓ (Cross-Region Copy Rule)
Replica Backup Vault (ap-south-1)
  ↓
EC2 Recovery Points (DR Region)
```

![Architecture_Dia](images/architecture_dia.png) 

| Component | Value |
|---|---|
| **Source Region** | US East (N. Virginia) – `us-east-1` |
| **Destination (DR) Region** | Asia Pacific (Mumbai) – `ap-south-1` |
| **Primary Backup Vault** | `primary-ec2-vault` |
| **Replica Backup Vault** | `replica-ec2-vault` |
| **IAM Role** | `AWSBackupDefaultServiceRole` |
| **Resource Assignment** | Tag-Based (`Backup=True`) |



##  Project Theory & Background

### What is AWS Backup?

**AWS Backup** is a fully managed, centralized backup service that automates and consolidates backup tasks across AWS services — including EC2, RDS, EFS, DynamoDB, and more. It allows you to define backup policies, schedules, and retention rules in one place.

### What is Cross-Region Backup Replication?

Cross-region backup replication means automatically **copying backup recovery points** from one AWS region to another. This ensures that even if an entire AWS region experiences an outage, your data is safely stored and recoverable from a separate geographic location.

### Why is it Important?

| Benefit | Description |
|---|---|
| **Disaster Recovery** | Protects against full regional outages |
| **Data Durability** | Stores multiple copies across geographically isolated locations |
| **Business Continuity** | Enables quick restoration from the DR region |
| **Compliance** | Meets regulatory requirements for offsite backups |
| **Automation** | Eliminates manual backup processes entirely |

### Key Concepts

- **Backup Vault** — A secure container in AWS Backup that stores recovery points. You need one in each region.
- **Backup Plan** — Defines the backup schedule, retention period, and copy rules.
- **Recovery Point** — A snapshot or backup of your resource at a given point in time.
- **Copy Rule** — Within a backup plan, instructs AWS Backup to replicate the recovery point to a destination vault in another region.
- **AWSBackupDefaultServiceRole** — The IAM role that grants AWS Backup permission to perform backup and restore operations on your behalf.



##  AWS Services Used

| Service | Purpose |
|---|---|
| **Amazon EC2** | Source resource being backed up |
| **AWS Backup** | Manages backup plans, vaults, and cross-region copy rules |
| **AWS IAM** | Role-based access for the backup service |
| **Amazon CloudWatch** | Monitors and logs backup job activity |



##  Project Implementation

### 1. EC2 Instance Setup

An EC2 instance was launched in the source region (`us-east-1`) to serve as the resource to be backed up.

- **AMI:** Amazon Linux
- **Instance Type:** `t2.micro`
- **Security Group:** SSH (22), HTTP (80)
- **Tag added for backup:** `Backup=True`

Apache was installed and a test file was created to validate backup integrity after restoration:

```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
echo "Backup validation file" | sudo tee /var/www/html/backup_test.txt
```

---

### 2. Create Backup Vault – Source Region (us-east-1)

A primary backup vault was created in `us-east-1` to store the initial EC2 recovery points.

- **Vault Name:** `source-ec2-vault`
- **Vault Type:** Backup vault
- **Encryption:** Default (`aws/backup`)
- **Region:** US East (N. Virginia) – `us-east-1`

![Create Backup Vault – source-ec2-vault in us-east-1](images/backup%201.png)

---

### 3. View All Vaults in Source Region (us-east-1)

After creation, the backup vaults dashboard in `us-east-1` shows all available vaults including the newly created `source-ec2-vault`.

![Vaults Dashboard – us-east-1 showing primary-ec2-vault and source-ec2-vault](images/backup%202.png)

---

### 4. Create Backup Vault – Destination Region (ap-south-1)

A replica backup vault was created in the destination (DR) region `ap-south-1` (Asia Pacific – Mumbai) to receive the cross-region copies.

- **Vault Name:** `destination-ec2-vault`
- **Vault Type:** Backup vault
- **Encryption:** Default (`aws/backup`)
- **Region:** Asia Pacific (Singapore / Mumbai) – `ap-southeast-1` / `ap-south-1`

![Create Backup Vault – destination-ec2-vault in ap-south-1](images/backup%202%20(2).png)

---

### 5. Create Backup Plan with Cross-Region Copy Rule

A backup plan named `ec2-cross-region1-plan` was created with:

- **Backup Rule:** `ec2-backup-rule`
- **Source Vault:** `primary-ec2-vault`
- **Schedule:** Daily / On-demand
- **Cross-Region Copy Rule:** Destination region `ap-south-1`, Destination vault `replica-ec2-vault`
- **Retention:** 7–35 days

The resource assignment `ec2-backup-assignment` was linked to the backup plan using tag-based selection (`Backup=True`) with the `AWSBackupDefaultServiceRole`.

![Backup Plan – ec2-cross-region1-plan with cross-region copy rule and resource assignment](images/backup%203.png)

---

### 6. Trigger On-Demand Backup

An on-demand backup was triggered from the **Protected Resources** section in AWS Backup:

- **Resource:** EC2 instance
- **Vault:** `primary-ec2-vault`
- **Retention:** 35 days
- **IAM Role:** Default role (AWSBackupDefaultServiceRole)

![Create On-Demand Backup – primary-ec2-vault selected with 35-day retention](images/backup%204.png)

---

### 7. Verify Replica Backup Vault – Destination Region (ap-south-1)

After the backup and copy jobs completed, the `replica-ec2-vault` in `ap-south-1` shows **1 Recovery Point** — confirming successful cross-region replication.

![replica-ec2-vault in ap-south-1 – Vaults showing 1 recovery point](images/backup%205.png)

The `replica-ec2-vault` details page shows the EC2 recovery point with status **Completed**, created on March 3, 2026 at 00:30:00 UTC. This confirms the backup was successfully replicated from `us-east-1` to `ap-south-1`.

![replica-ec2-vault Recovery Point – Completed status, EC2 image AMI](images/backup%205%20(2).png)

---

### 8. Monitor Backup Jobs – Backup Jobs Tab

The Backup Jobs view in `us-east-1` shows all backup activity. Two jobs show **Completed** status — one for the tagged EC2 instance (`backup` resource name) and one for the new instance (`i-06845ef6e6a065c0d`). Two earlier jobs show **Failed** (Resource not found) from a previous test instance that was terminated.

![Backup Jobs – Completed and Failed jobs visible in us-east-1](images/backup%206.png)

A full view of all backup jobs shows 5 entries total — 3 Completed and 2 Failed — confirming the final backup succeeded with the correct EC2 instance.

![Backup Jobs – All 5 jobs including 3 Completed and 2 Failed](images/backup%206%20(2).png)

---

### 9. Monitor Copy Jobs – Cross-Region Copy Confirmation

The **Copy Jobs** tab confirms that the cross-region replication was triggered and completed successfully.

- **Copy Job Status:**  Completed
- **Resource:** `instance/i-06845ef6e6a065c0d` (EC2)
- **Destination Region:** Asia Pacific (Mumbai) – `ap-south-1`
- **Creation Time:** March 3, 2026, 03:52:40 UTC

![Copy Jobs – 1 Completed copy job to Asia Pacific (Mumbai)](images/backup%206%20(3).png)

---

### 10. Verify Recovery Point in Destination Vault (ap-south-1)

Switching to the `ap-south-1` region confirms that the `replica-ec2-vault` now contains **1 recovery point** — the replicated EC2 backup from `us-east-1`.

![Vaults in ap-south-1 – replica-ec2-vault showing 1 recovery point](images/backup%207.png)

The detailed view of `replica-ec2-vault` confirms the EC2 recovery point is present with status **Completed**.

- **Recovery Point ID:** `image/ami-043ec3f5a043f011f`
- **Resource ID:** `instance/i-06845ef6e6a065c0d`
- **Resource Type:** EC2
- **Backup Type:** Image
- **Creation Time:** March 3, 2026, 00:30:00 UTC

![replica-ec2-vault Recovery Points – EC2 AMI image Completed in ap-south-1](images/backup%207%20(2).png)



##  Restore & Validate (Optional)

To validate the backup, restore the EC2 instance from the DR region recovery point, SSH in, and run:

```bash
cat /var/www/html/backup_test.txt
```

Expected output:
```
Backup validation file
```



##  Challenges & Fixes

| Challenge | Fix Applied |
|---|---|
| On-demand backup option missing in plan | Used **Protected Resources** to trigger on-demand backup |
| Copy job not triggered initially | Switched to tag-based resource assignment (`Backup=True`) |
| Backup rule not applying | Recreated backup plan from scratch without templates |
| IAM role missing | Created `AWSBackupDefaultServiceRole` manually in IAM |
| Two failed jobs appeared | Those targeted a terminated EC2 instance; new instance backed up successfully |
| AWS Backup UI inconsistencies | Avoided pre-built templates; built plan manually |



##  Summary

This project successfully implements **cross-region EC2 backup replication using AWS Backup**.

- A **primary backup vault** in `us-east-1` stores the original EC2 recovery points.
- A **replica backup vault** in `ap-south-1` receives cross-region copies via a backup plan copy rule.
- The **backup plan** runs on-demand or on a daily schedule with tag-based resource assignment.
- The **copy job** completed successfully, and the recovery point was verified in the DR region.
- This setup ensures **disaster recovery readiness**, **regional fault tolerance**, and **data protection** — with all operations automated through AWS Backup.



##  Author

**Saurabh Santosh Shelke**  
Cloud & DevOps Learner

📧 Email: saurabhshelke46@gmail.com  
🔗 LinkedIn: https://www.linkedin.com/in/saurabh-shelke-04009a268/     
✍️ Medium: https://medium.com/@shelkesaurabh2001
