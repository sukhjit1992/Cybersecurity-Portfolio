# Data Privacy and Least Privilege Assessment

## Project Overview
This project focuses on analyzing a data leak incident at an educational technology company. The incident involved the accidental sharing of confidential internal business documents with an external business partner.

The purpose of this assessment was to identify weaknesses in the company's access control practices and recommend security improvements to protect sensitive information.

## Scenario
A sales manager granted employees access to a folder containing confidential business plans, customer analytics, and marketing materials. After the meeting, the manager forgot to revoke access.

Later, a sales representative intended to share promotional materials with a business partner but accidentally shared a link to the entire internal folder. The business partner subsequently posted the link on social media, exposing confidential company information.

## Key Security Issues Identified

- **Improper access management:** The manager failed to revoke access after it was no longer required.
- **Excessive permissions:** Employees retained access to sensitive internal documents beyond their immediate business needs.
- **Incorrect information sharing:** The sales representative shared the wrong folder link without verifying its permissions.
- **Lack of access oversight:** Access permissions were not sufficiently monitored or reviewed.

## Security Framework and Controls

This assessment references the following cybersecurity standards:

- **NIST Cybersecurity Framework (CSF):** Protect (PR.DS) – Data Security.
- **PR.DS-5:** Protection against data leaks.
- **NIST SP 800-53 – AC-6:** Least Privilege.

The principle of least privilege ensures that users receive only the minimum access permissions necessary to perform their assigned responsibilities.

## Security Recommendations

The following improvements were recommended:

1. **Role-Based Access Control (RBAC):** Restrict access to sensitive resources based on individual user roles and job responsibilities.
2. **Automatic Access Revocation:** Automatically remove access to sensitive information after a specified period or when access is no longer required.
3. **User Account Monitoring:** Maintain activity logs of provisioned user accounts to monitor access and identify unusual activity.
4. **Regular Permission Audits:** Review user privileges regularly to identify and remove unnecessary permissions.

## Justification

Implementing these security controls would reduce the risk of unauthorized access and accidental data exposure. Automatic access revocation would prevent users from retaining unnecessary permissions, while role-based access control would ensure employees can access only the information required for their responsibilities.

## Skills Demonstrated

- Data privacy and protection
- Security risk assessment
- Access control analysis
- Principle of Least Privilege (PoLP)
- Role-Based Access Control (RBAC)
- NIST Cybersecurity Framework
- NIST SP 800-53 security controls
- Security recommendations and documentation

## Tools and References

- NIST Cybersecurity Framework (CSF)
- NIST SP 800-53 – AC-6 Least Privilege
- Security risk assessment worksheet

## Project Outcome

This assessment demonstrates how improper access management can lead to accidental data leaks. It highlights the importance of least privilege, access reviews, account monitoring, and automatic permission removal in maintaining information privacy and strengthening an organization's security posture.
