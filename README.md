# Risk-assessment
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

<img width="1495" height="757" alt="image" src="https://github.com/user-attachments/assets/24eeaa95-662a-4574-b152-ee556cdc7eda" />

## Step 7: Check Object Ownership and ACL

1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

A common secure configuration is:

**Bucket owner enforced**

This means:

* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

**Screenshot:** Object Ownership

<img width="1486" height="765" alt="image" src="https://github.com/user-attachments/assets/5f063505-77a5-4f7e-b53f-1b4bd73ce4e6" />

## Step 8: Check Server Access Logging

1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:

   * Enabled
   * Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging

<img width="1492" height="766" alt="image" src="https://github.com/user-attachments/assets/07629846-e57c-4679-bea4-20d0c1bcc7c7" />


# PART B — AWS RISK ASSESSMENT

After checking the S3 configuration, identify possible vulnerabilities and threats.

## Risk Formula

**Risk Score = Likelihood × Impact**

### Likelihood Scale

| Score | Description |
| ----: | ----------- |
|     1 | Very Low    |
|     2 | Low         |
|     3 | Medium      |
|     4 | High        |
|     5 | Very High   |

---

## Sample AWS Risk Assessment

> **Important:** Students must use their **actual configuration** while preparing the final table.

| Asset     | Vulnerability            | Threat                                           | Likelihood | Impact | Risk Score | Risk Level | Recommended Mitigation     |
| --------- | ------------------------ | ------------------------------------------------ | ---------: | -----: | ---------: | ---------- | -------------------------- |
| S3 Bucket | Versioning disabled      | Accidental/malicious data deletion               |          3 |      4 |         12 | High       | Enable versioning          |
| S3 Bucket | Access logging disabled  | Difficult investigation of unauthorized activity |          3 |      3 |          9 | Medium     | Enable appropriate logging |
| S3 Bucket | Public access enabled*   | Unauthorized data access                         |          4 |      5 |         20 | Critical   | Enable Block Public Access |
| S3 Bucket | Weak access permissions* | Unauthorized modification/access                 |          3 |      4 |         12 | High       | Apply least privilege      |

---

<img width="1032" height="542" alt="image" src="https://github.com/user-attachments/assets/0407c799-ae81-4be6-a9c7-efb5a7e88bed" />


# PART C — FINAL RISK SUMMARY

Students should summarize the identified risks.

| Cloud | Asset        | Major Risk          | Risk Level | Mitigation                   |
| ----- | ------------ | ------------------- | ---------- | ---------------------------- |
| AWS   | S3 Bucket    | Versioning disabled | High       | Enable versioning            |
| AWS   | S3 Bucket    | Logging disabled    | Medium     | Enable appropriate logging   |

---
# RESULT

The storage assets in **AWS S3** are identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the **Likelihood × Impact** method, and appropriate security mitigation measures were recommended.

