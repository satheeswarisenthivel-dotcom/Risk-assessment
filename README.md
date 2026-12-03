# Risk-assessment
# NAME: S.SATHEESWARI
# REG NO: 212225240141
# ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS


## Objective

To identify storage assets in **AWS S3**, identify possible vulnerabilities and threats, and assess their **likelihood, impact, and risk level**.

---

## 1. Software / Cloud Services Required

* AWS Account
* Web Browser
* Internet Connection

### Cloud Services Used

| Cloud Platform  | Storage Service    |
| --------------- | ------------------ |
| AWS             | Amazon S3          |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the **AWS Management Console**.
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

---

## Step 2: Select the S3 Bucket

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record:

   * Bucket name
   * AWS Region
   * Number/type of objects

**Screenshot:** S3 Bucket Overview

<img width="882" height="398" alt="Screenshot 2026-12-03 133219" src="https://github.com/user-attachments/assets/8b15b05e-c2d1-43c1-8669-ba0a6ff788f4" />

## Step 3: Check Block Public Access

1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

### Record

* **ON** → Secure configuration
* **OFF** → Potential public-access risk

**Screenshot:** Block Public Access Settings

<img width="836" height="395" alt="Screenshot 2026-12-03 133234" src="https://github.com/user-attachments/assets/83403f9b-52e1-4ad7-8bf0-f3de21bbe442" />


## Step 4: Check Bucket Versioning

1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:

   * Enabled
   * Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning

<img width="830" height="403" alt="Screenshot 2026-12-03 133301" src="https://github.com/user-attachments/assets/3318a263-0389-42a7-bd69-09431417cd2b" />


## Step 5: Check Default Encryption

1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

Possible configurations include:

* SSE-S3
* SSE-KMS
* DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

**Screenshot:** Default Encryption

<img width="616" height="294" alt="Screenshot 2026-12-03 133314" src="https://github.com/user-attachments/assets/300b180c-d40b-4830-9022-114721e99ef2" />


## Step 6: Check Bucket Policy

1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

Record:

* Policy exists
* No policy

> **Note:** A missing bucket policy is **not automatically a vulnerability**. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy Section


