# PASTA Threat Modeling – Sneaker Shopping Application

## 1. Project Overview

This project focuses on identifying potential security risks in a new mobile shopping application designed for sneaker buyers and sellers.

The application allows customers to create accounts, buy and sell shoes, communicate with sellers, rate sellers, and make online payments.

As part of this activity, I used the PASTA (Process of Attack Simulation and Threat Analysis) framework to examine the application's security risks and recommend controls to protect customer information and business operations.

## 2. Business and Security Objectives

The main objectives of the application are:

- Allow customers to create accounts and buy or sell shoes online.
- Provide secure payment processing with multiple payment options.
- Protect customer information and follow privacy and payment security requirements, including PCI DSS.

## 3. Technical Scope

The application uses the following technologies:

- **API (Application Programming Interface):** Allows different software systems to communicate with each other.
- **PKI (Public Key Infrastructure):** Helps protect information exchanged between the application and users.
- **SHA-256:** A hashing method used to protect sensitive information.
- **SQL (Structured Query Language):** Used to store, manage, and retrieve application data.

### Priority Technology: SQL

I prioritized SQL because the application stores important information, including customer accounts, product details, orders, and payment-related data.

If the database is not properly secured, attackers could exploit weaknesses such as SQL injection to access or modify sensitive information.

## 4. Application Data Flow

The application processes information when customers create accounts, search for shoes, communicate with sellers, and complete purchases.

The data flow diagram was reviewed to understand how information moves through the application and how different technologies are involved in protecting that information.

## 5. Threat Analysis

Two main categories of threats were identified:

**1. Internal Threats**

A disgruntled employee could intentionally share confidential customer or company information with unauthorized individuals. Employees could also be tricked through social engineering into exposing sensitive information.

**2. External Threats**

An external attacker could use SQL injection to gain unauthorized access to customer and transaction information. Session hijacking could also allow an attacker to take control of a customer's account.

## 6. Vulnerability Analysis

The following two weaknesses were identified:

**1. Lack of Prepared Statements**

If the application uses SQL queries that directly include untrusted user input, attackers could insert malicious SQL commands to access or modify database information.

**2. Weak API Authentication**

Poorly protected API access tokens could allow unauthorized individuals to access application functions and retrieve or modify sensitive customer information.

## 7. Attack Modeling

The PASTA attack tree diagram was reviewed to understand how attackers might target different parts of the application.

This helped identify possible ways that security weaknesses could be exploited and how an attack could affect customer information and application operations.

## 8. Security Controls and Recommendations

The following four security controls were recommended to reduce potential risks:

**1. Prepared Statements**

Separate user input from SQL commands to help prevent SQL injection attacks.

**2. Password Hashing and Salting**

Protect stored passwords by converting them into secure hashes and adding unique random values before hashing.

**3. Strong Password Policy**

Require users to create strong, unique passwords to reduce the risk of account compromise.

**4. Principle of Least Privilege**

Give employees and users only the access permissions they need to perform their assigned tasks.

## 9. Skills Demonstrated

- Threat modeling
- Security risk identification
- SQL injection awareness
- API security concepts
- Vulnerability analysis
- Attack tree analysis
- Application security
- Password security
- Access control
- Security recommendations

## 10. Framework and References

- PASTA (Process of Attack Simulation and Threat Analysis)
- PCI DSS (Payment Card Industry Data Security Standard)
- OWASP (Open Worldwide Application Security Project)
- SQL security concepts
- Application data flow diagrams

## 11. Project Outcome

This project demonstrates how threat modeling can help identify security weaknesses before a mobile application is launched.

By reviewing potential threats, analyzing vulnerabilities, and recommending appropriate security controls, I developed an understanding of how security teams can help protect customer information, prevent unauthorized access, and reduce the risk of data breaches.
