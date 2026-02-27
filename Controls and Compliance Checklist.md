# Botium Toys: Scope, Goals, and Risk Assessment Report

## Scope and Goals of the Audit

### Scope
The scope of this audit is defined as the entire security program at Botium Toys. This includes their assets like employee equipment and devices, their internal network, and their systems. 

### Goals
Assess existing assets and complete the controls and compliance checklist to determine which controls and compliance best practices that need to be implemented to improve Botium Toys’ security posture.

---

## Current Assets

Assets managed by the IT Department include: 

* On-premises equipment for in-office business needs    
* Employee equipment: end-user devices (desktops/laptops, smartphones), remote workstations, headsets, cables, keyboards, mice, docking stations, surveillance cameras, etc.  
* Storefront products available for retail sale on site and online; stored in the company’s adjoining warehouse  
* Management of systems, software, and services: accounting, telecommunication, database, security, ecommerce, and inventory management  
* Internet access  
* Internal network  
* Data retention and storage  
* Legacy system maintenance: end-of-life systems that require human monitoring 

---

## Risk Assessment

### Risk Description
Currently, there is inadequate management of assets. Additionally, Botium Toys does not have all of the proper controls in place and may not be fully compliant with U.S. and international regulations and standards. 

### Control Best Practices
The first of the five functions of the NIST CSF is Identify. Botium Toys will need to dedicate resources to identify assets so they can appropriately manage them. Additionally, they will need to classify existing assets and determine the impact of the loss of existing assets, including systems, on business continuity.

### Risk Score
> **Risk Score: 8 / 10**
> On a scale of 1 to 10, the risk score is 8, which is fairly high. This is due to a lack of controls and adherence to compliance best practices.

### Additional Comments
The potential impact from the loss of an asset is rated as medium, because the IT department does not know which assets would be at risk. The risk to assets or fines from governing bodies is high because Botium Toys does not have all of the necessary controls in place and is not fully adhering to best practices related to compliance regulations that keep critical data private/secure. Review the following bullet points for specific details:

* Currently, all Botium Toys employees have access to internally stored data and may be able to access cardholder data and customers’ PII/SPII.  
* Encryption is not currently used to ensure confidentiality of customers’ credit card information that is accepted, processed, transmitted, and stored locally in the company’s internal database.   
* Access controls pertaining to least privilege and separation of duties have not been implemented.  
* The IT department has ensured availability and integrated controls to ensure data integrity.  
* The IT department has a firewall that blocks traffic based on an appropriately defined set of security rules.  
* Antivirus software is installed and monitored regularly by the IT department.   
* The IT department has not installed an intrusion detection system (IDS).  
* There are no disaster recovery plans currently in place, and the company does not have backups of critical data.   
* The IT department has established a plan to notify E.U. customers within 72 hours if there is a security breach. Additionally, privacy policies, procedures, and processes have been developed and are enforced among IT department members/other employees, to properly document and maintain data.  
* Although a password policy exists, its requirements are nominal and not in line with current minimum password complexity requirements (e.g., at least eight characters, a combination of letters and at least one number; special characters).   
* There is no centralized password management system that enforces the password policy’s minimum requirements, which sometimes affects productivity when employees/vendors submit a ticket to the IT department to recover or reset a password.  
* While legacy systems are monitored and maintained, there is no regular schedule in place for these tasks and intervention methods are unclear.  
* The store’s physical location, which includes Botium Toys’ main offices, store front, and warehouse of products, has sufficient locks, up-to-date closed-circuit television (CCTV) surveillance, as well as functioning fire detection and prevention systems.

---

## Controls and Compliance Checklist

### Controls Assessment Checklist

| Yes | No | Control |
| :---: | :---: | :--- |
| | **X** | Least Privilege |
| | **X** | Disaster recovery plans |
| | **X** | Password policies (Adequate/Enforced) |
| | **X** | Separation of duties |
| **X** | | Firewall |
| | **X** | Intrusion detection system (IDS) |
| | **X** | Backups |
| **X** | | Antivirus software |
| **X** | | Manual monitoring, maintenance, and intervention for legacy systems |
| | **X** | Encryption |
| | **X** | Password management system |
| **X** | | Locks (offices, storefront, warehouse) |
| **X** | | Closed-circuit television (CCTV) surveillance |
| **X** | | Fire detection/prevention (fire alarm, sprinkler system, etc.) |

---

### Compliance Checklist

**Payment Card Industry Data Security Standard (PCI DSS)**

| Yes | No | Best Practice |
| :---: | :---: | :--- |
| | **X** | Only authorized users have access to customers’ credit card information. |
| | **X** | Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. |
| | **X** | Implement data encryption procedures to better secure credit card transaction touchpoints and data. |
| | **X** | Adopt secure password management policies. |

**General Data Protection Regulation (GDPR)**

| Yes | No | Best Practice |
| :---: | :---: | :--- |
| | **X** | E.U. customers’ data is kept private/secured. |
| **X** | | There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. |
| | **X** | Ensure data is properly classified and inventoried. |
| **X** | | Enforce privacy policies, procedures, and processes to properly document and maintain data. |

**System and Organizations Controls (SOC type 1, SOC type 2)**

| Yes | No | Best Practice |
| :---: | :---: | :--- |
| | **X** | User access policies are established. |
| | **X** | Sensitive data (PII/SPII) is confidential/private. |
| **X** | | Data integrity ensures the data is consistent, complete, accurate, and has been validated. |
| **X** | | Data is available to individuals authorized to access it. |

---

## 💡 Strategic Recommendations

The following remediation strategies are recommended to mitigate current risks, ensure regulatory compliance (PCI DSS, GDPR, SOC), and strengthen Botium Toys' overall security posture.

### 1. Identity and Access Management (IAM)
* **Implement Role-Based Access Control (RBAC):** Immediately revoke global access to internal databases. Enforce the principle of **Least Privilege** and **Separation of Duties** so employees only have access to the data (like PII/SPII and cardholder data) necessary for their specific roles.
* **Deploy a Centralized Password Management System:** Transition away from nominal password requirements. Enforce strict complexity rules (minimum 8 characters, alphanumeric, and special characters) and implement Multi-Factor Authentication (MFA) across all systems.

### 2. Data Protection and Cryptography
* **Encrypt Data at Rest and in Transit:** To achieve PCI DSS compliance, immediately implement encryption protocols for all databases storing customer credit card information and PII. Ensure secure transmission channels for all e-commerce transactions.
* **Data Classification & Inventory:** Conduct a comprehensive data discovery phase to classify and inventory all critical assets. This is a foundational requirement for both GDPR compliance and the NIST CSF "Identify" function.

### 3. Business Continuity and Disaster Recovery (BCDR)
* **Develop a BCDR Plan:** Create and document a formal Disaster Recovery Plan. 
* **Implement Automated Backups:** Establish a routine schedule for backing up critical business data and customer databases. Store backups in a secure, off-site, or geographically redundant cloud environment to ensure availability in the event of ransomware or hardware failure.

### 4. Network Security and Infrastructure Monitoring
* **Deploy an Intrusion Detection System (IDS):** Integrate a network-based IDS to monitor internal traffic for malicious activity and policy violations, complementing the existing firewall.
* **Standardize Legacy System Maintenance:** Establish a documented, regular schedule for the monitoring, maintenance, and eventual decommissioning or isolation of legacy systems to prevent them from becoming pivot points for attackers.
