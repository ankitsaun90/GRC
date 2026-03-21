# **grc4ciso (GRC)**

## **Introduction**

This project provides you a GRC (Governance, Risk and Compliance) platform focused to manage Cybersecurity risks, control design and compliance.

With this platform, you can deploy ISO 27001:2022 as an Information Security Management System, perform cybersecurity risk analysis and evaluation, design and implement controls, and generate reports to demonstrate trust to your customers, stakeholders, and regulators—while ensuring compliance with cybersecurity requirements and regulations.

The platform has the following functionalities:

- Asset management.
- Risk Management.
- Control.
- ISMS: Information Security Management System (based on ISO27001:2022).
- Compliance.

## **Asset Management**

Assets that enable the organization to achieve business purposes are identified and managed consistent with their relative importance to organizational objectives and the organization’s risk strategy.

Understanding the organization’s assets (e.g., data, hardware, software, systems, facilities, services, people), suppliers, and related cybersecurity risks enables an organization to prioritize its efforts consistent with its risk management strategy and the mission needs.


```mermaid
graph TD;
    A[Data Asset]--stored, processed, transmitted through-->B[IT System];
    A[Data Asset]--managed in-->C[Business Process];
    A[Data Asset]--accessed by-->D[Suppliers];
```

### **Data Asset**

The primary catalog is the Data Asset Catalog, because ultimately, data is what we aim to protect. If data is exposed or compromised, it can have a significant negative impact on the organization. This module is designed to register the company’s critical data assets.

Some attributes captured here include: asset name, data classification, asset owner, RPO (Recovery Point Objective) and RTO (Recovery Time Objective) values, retention period, IT systems and processes where data is managed, and suppliers with access to that data.

Record your data assets in as much detail as possible. This information will allow us to accurately assess potential impacts on the organization and define the most appropriate risk management strategies for these assets.

<img width="1770" height="615" alt="image" src="https://github.com/user-attachments/assets/8c24159c-646b-4d4b-a421-59faafb3372d" />

#### **Field Descriptions and Guidelines**

The Data Asset module is designed to help organizations register, classify, and manage critical data assets for governance, risk, and compliance purposes. Below are the fields available in this module and their recommended usage:

**Asset Name**

Definition: A unique identifier for the data asset.

Guideline: Use a clear, descriptive name that reflects the type of data and its business relevance.

Example: Cardholder Data, Customer Records, Employee Payroll Information.

**Description**

Definition: A detailed explanation of the data asset.

Guideline: Include the nature of the data, its components, and any regulatory or compliance relevance.

Example: This includes personally identifiable information (PII) associated with the cardholder, such as name, expiration date, primary account number (PAN), service code, PIN, EMV chip data, and card security codes.

**Data Classification**

Definition: Indicates the sensitivity level of the data.

Guideline: Align with organizational data classification policy. Common levels include: Public: Data that can be shared freely. Internal: Data for internal use only. Confidential: Sensitive data requiring protection. Restricted: Highly sensitive data with strict access controls.

Example: Confidential.

**Asset Owner**

Definition: The individual responsible for managing and protecting the data asset.

Guideline: Assign ownership to someone accountable for compliance and security.

Example: Designated employee or department head.

**Retention Period**

Definition: The duration for which the data must be retained.

Guideline: Specify in years, months, or days, based on legal and business requirements.

Example: 2 years.

**Recovery Point Objective (RPO)**

Definition: The maximum acceptable amount of data loss measured in time.

Fields: RPO Value: Numeric value (e.g., 4). RPO Unit: Time unit (e.g., Hours). RPO Total Hours: Calculated total based on value and unit.

Guideline: Define based on business continuity and disaster recovery plans.

Example: RPO Value: 1, RPO Unit: Hours, RPO Total Hours: 1.00.

**Business Impact Analysis (BIA) Section**

This section evaluates the impact of disruption on the data asset: Impact Category: Type of impact (e.g., Financial, Operational, Regulatory). Impact Level: Severity (Low, Medium, High). Disruption Time Value: Numeric value for allowable downtime. Disruption Time Unit: Unit of time (Hours, Days). Disruption Duration Total Hours: Calculated downtime in hours.

Description: Additional details about the impact scenario.

Guideline: Use this section to support risk prioritization and recovery planning.

> [!NOTE]
> **NIST Risk Management Framework (RMF)**
>
> One of the steps of the NIST RMF has to do with Categorize the system and the information processed, stored, and transmitted by the system based on an analysis of the impact of loss. This analisys can be done in the Data Asset module, since here you evaluate the impact of loss of a data asset considering the type of data, processess, IT systems that store, process or transmit the data.
>
> Impact of loss is one of four risk factors considered during risk assessment activities—the other three factors being threats, vulnerabilities, and likelihood of occurrence [SP 800-30]. Organizations leverage risk assessment results when categorizing information and systems.
>

> [!NOTE]
> Ensure all fields are completed accurately to maintain compliance and support risk management.
>
> Regularly review and update data asset records to reflect changes in business processes or regulations.
>
> Align retention and classification policies with applicable standards (e.g., PCI DSS, GDPR, HIPAA).


### **IT System**

This is a high-level catalog of the organization’s critical platforms. It is not intended to be a CMDB (Configuration Management Database), but rather a registry of system platforms that support critical processes or store, transmit, or process critical data.
Some attributes captured here include: system name, description, IT components, IP addresses, URLs, ports, and responsible parties.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/a0b85ffc-6bb2-48d7-b265-c9c711c59bb3">

### **Business Process**

This is a high-level catalog of the processes where critical data is managed. Cybersecurity should be addressed not only from a technical systems perspective, but also by considering the processes in which data is handled, as well as the people and suppliers who have access to it.

<img width="1362" height="252" alt="image" src="https://github.com/user-attachments/assets/8cc00c8d-9031-456a-b4cb-b720975ff90d" />

### **Vendors**

Vendors play a vital role in your organization’s operations, but they also introduce significant security and compliance risks. Many suppliers have access to your systems, sensitive data, or processing environments, which makes proper oversight essential.

To safeguard your organization, it is crucial to identify suppliers with access to critical data or systems. This enables you to perform a comprehensive vendor or supplier risk assessment as part of your overall risk management process. Effective supplier risk management helps mitigate potential threats, ensures regulatory compliance, and strengthens your organization’s data protection posture.

<img width="1347" height="327" alt="image" src="https://github.com/user-attachments/assets/d72d533c-0984-4b5c-98df-858de84f5abd" />


### **Reports**

Also you can generate reports and charts about TCP ports, IT components, data classification, business processes.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/b32fcd5d-175c-4bd2-936e-884e26099221">

### **Notes and Tips**

> [!NOTE]
> **RTO (Recovery Time Objective)**
> 
> Definition: The maximum acceptable amount of time that a system, application, or process can be down after a disruption before significantly impacting the organization.
> 
> Focus: Time to restore services.
> 
> Application:
> 
> For IT systems: How long you can tolerate a system being offline (e.g., email server must be restored within 2 hours).
> 
> For business processes: Maximum downtime allowable before operations are severely impacted (e.g., order processing must resume within 4 hours).
> 
> For data assets: How long you can go without accessing critical data.

> [!NOTE]
> **RPO (Recovery Point Objective)**
>
> Definition: The maximum acceptable amount of data loss measured in time, i.e., how far back in time from the point of failure you can go and still recover data without serious consequences.
>
> Focus: Data loss tolerance.
>
> Application:
>
> For IT systems: How frequently data must be backed up (e.g., backups every 15 minutes for transactional databases)
>
> For business processes: How much data associated with a process can be lost (e.g., 30 minutes of unprocessed transactions).
>
> For data assets: Indicates the age of files or data that must be recoverable (e.g., no more than 1 hour of lost data).


## **Risk Management**

You can evaluate risks using CVSS (Common Vulnerability Score System) calculator integrated in the risk module.

<img width="1369" height="829" alt="image" src="https://github.com/user-attachments/assets/8c18eabb-b123-47c8-acb7-3effd49ba363" />

The inherent risk is automatically calculated based on the impact and probablity levels assigned to each risk factor.

<img width="1837" height="481" alt="image" src="https://github.com/user-attachments/assets/dcb31bed-03f8-4085-a7be-ed46d5160b80" />

Residual risk is also automatically calculated based on the design and effectivenes evaluation of the controls assigned to mitigate risk factors.

<img width="1851" height="760" alt="image" src="https://github.com/user-attachments/assets/16ea73b3-77fe-4e25-8d1c-1eed32232f7e" />
<img width="1647" height="781" alt="image" src="https://github.com/user-attachments/assets/64785e06-d8a9-4bf6-8b6c-2873c9efc579" />

### **Threat Scenario**

Identify and characterize threat sources of concern, including capability, intent, and targeting characteristics for adversarial threats and range of effects for non-adversarial threats. Organizations identify threat sources of concern and determine the characteristics associated with those threat sources. For adversarial threat sources, assess the capabilities, intentions, and targeting associated with the threat sources. For non-adversarial threat sources, assess the potential range of effects from the threat sources.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/72296e72-6a7e-4773-9368-8e7ad9af09d2">

### **CVE Search**
This feature integrates with www.cve-search.org to retrieve CVE data for risk assessment. This feature helps organizations identify, evaluate, and manage vulnerabilities affecting their assets.

<img width="760" height="226" alt="image" src="https://github.com/user-attachments/assets/b2f8b821-ef29-444a-8a43-ec221d628186" />

<img width="1036" height="307" alt="image" src="https://github.com/user-attachments/assets/fc9451f5-771c-4aef-ac1f-306d52754caa" />


## **Control**

Once you identify and evaluate risks, you should design the controls to mitigate such risks, so in the control module you can design, evaluate, and approve controls.
Each control has a flow (draft, designed, implemented, approved), so the controls can be audited and evaluated to ensure they are effective to mitigate risks.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/2699c8f6-306c-4a0e-aed5-586a4be64ccd">

## **Information Security Management System (ISMS)**

The platform provides you with the 93 ISO 27001:2022 controls already loaded, security attributues, security concepts, categories, so you basically need to complete the statement aplicability to show an Information Security Management System implemented in your organization.

<img width="1588" height="856" alt="image" src="https://github.com/user-attachments/assets/f8c27d33-77f6-4ad1-b5d6-c1a232e88cc3" />

<img width="1288" height="840" alt="image" src="https://github.com/user-attachments/assets/c38a6261-1bbc-4287-bb07-40c05cbfa24b" />

<img width="1783" height="786" alt="image" src="https://github.com/user-attachments/assets/a6d6875e-3e8d-48bb-a4e3-1c37c80ba0a9" />




Statement of applicability are related to controls, so you can show evidence of compliance with each requirement of the ISO27001 standard. This also ensures that the selected controls are aligned with the identified risks.
The status is calculated based on the controls that are related to each requirement, so you can link it with policies, procedures or evidences that demonstrate its implementation.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/8aa2bacd-019f-4a7e-9d2c-da70e9040251">


Also, you can get reports and charts about the Information Security Management System status.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/deed9426-47e6-4dd2-aeda-5d2f576f4063">

<img width="959" alt="image" src="https://github.com/user-attachments/assets/cff0da5b-1be5-4fc1-a098-9d17c60bc888">

## **Compliance**

Stay compliant with cybersecurity frameworks. The platform also can be used to show compliance with legal, external or other compliance requirements like PCI, NIST, CIS Controls and OWASP.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/83e2d39b-59d1-423a-9a98-7d4e144dd2a4">

In this module you can register the controls associated to each compliance requirement, so you can link it with policies, procedures or evidence that demonstrate its implementation. You can also get reports and charts about compliance status. 

<img width="959" alt="image" src="https://github.com/user-attachments/assets/64a113e4-976a-4b0f-8dd9-a1816d97d8de">

<img width="1528" height="685" alt="image" src="https://github.com/user-attachments/assets/3b31846d-0100-47ab-8882-52728acd0569" />

## **Settings**

In this module basically you manage users, roles and privileges. 
If necessary, you can activate two factor authentication to users.

### **grc4ciso Roles**

R - Read, W - Write, C - Create, u - Unlink

|         | Asset Management | ISMS | Risk Management| Control | Compliance | Settings|
| --------|-------------|-------|------------|------------|------------|------------|
| GRC Admin | RWCU | RWCU | RWCU | RWCU | RWCU | RWCU |
| GRC Consultant |RWCU|RWCU|RWCU|RWCU|RWCU|RWCU|
| Asset Management|RWCU|R|R|R|R|R|
| ISMS |R|RWCU|R|R|R|R|
| Risk Management|R|R|RWCU|R|R|R|
| Control|R|R|R|RWCU|R|R|
| Compliance |R|R|R|R|RWCU|R|
| Guest|R|R|R|R|R|R|

## **Other Functionalities**

Since this project is built on the Odoo platform, you can leverage its native functionalities to streamline your processes.

Tracking Changes: Every modification to a record is automatically logged, providing full visibility and a reliable audit trail of all changes.

<img width="1032" height="497" alt="image" src="https://github.com/user-attachments/assets/889cf5f7-390d-4d28-ba4c-16a6e113897c" />

Notifications and Collaboration: You can send notifications to other users to share updates, requirements, or any information that fosters collaboration.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/603bf3d7-798c-43e9-a8b4-98f7481f9450">

Activity Scheduling: Schedule activities such as risk assessments, set due dates, and assign owners to ensure accountability and timely execution.

<img width="1672" height="590" alt="image" src="https://github.com/user-attachments/assets/13a5fdb9-3777-4aea-ba86-c59c9160aa9d" />



## **Docker Installation**

1. Install docker.
2. Create docker instances, grc4ciso works with Odoo 16.
   
`docker run -d --net [YOUR_NETWORK] --restart=always -p 5432:5432 --shm-size=256m -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=[POSTGRES_PASSWORD] -e POSTGRES_DB=postgres --name [INSTANCE_NAME] postgres:latest`

`docker run -d --net [YOUR_NETWORK] --restart=always -p 8069:8069 -p 8072:8072 --name [INSTANCE_NAME] --link [DB_INSTANCE_NAME]:db -e PASSWORD=[PSTGRES_PASSWORD] -t odoo:16.0-20250207`

3. Update and Install packages into the odoo docker instance

`docker exec -it -u 0 odoo_grc_test apt update`

`docker exec -it -u 0 odoo_grc_test apt install git`

`docker exec -it odoo_grc_test pip3 install cvss==2.6 xw_utils==1.1.12 json5==0.9.14 openai markdown markdown2 json2table`

4. Configure Odoo https://[YOU_HOST]:8069

5. Into your Odoo instance, clone the project in /mnt/extra-addons
   
`git clone https://github.com/OWASP/www-project-it-grc`
   
6. In /etc/odoo/odoo.conf add the addons-path www-project-it-grc

<img width="869" height="77" alt="image" src="https://github.com/user-attachments/assets/bff70ee6-7a27-48af-a9e2-eb50e4648203" />

7. Restart your docker odoo instance `docker restart [INSTANCE_NAME]`

8. With "developer mode" execute "Apps" --> "Update Apps List".

<img width="423" height="56" alt="image" src="https://github.com/user-attachments/assets/20431f72-0deb-4832-9d91-ac949afd1a2e" />

9. Install the grcbit_ modules in the following order: grcbit_base, grcbit_iso27001, grcbit_compliance, grcbit_threat_scenario, grcbit_pci4, grcbit_cvss, grcbit_vulnerability_management  

<img width="1042" height="405" alt="image" src="https://github.com/user-attachments/assets/44253742-8597-4941-b55b-6f5db610ab2f" />

10. It is recommended to configure a reverse proxy with SSL certificates and implement a firewall for secure installation.

## **Import data**

To import data to your database, you can use "Favorites" --> "Import records" option.  
<img width="959" alt="image" src="https://github.com/user-attachments/assets/6d6f9497-0186-441b-93dc-5f493a4ba6b7">

Data repository: https://github.com/grcbit/grc4ciso-data-1 

## **Demo**

- https://democommunity.grc4ciso.com/
- guest / guest123

## **Contact**

- email: rodolfo.lopez@outlook.com
