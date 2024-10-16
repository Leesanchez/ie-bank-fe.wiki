IE Bank Account Management System - Project Wiki

1. Introduction

Welcome to the documentation of the IE Bank Account Management System, a project developed in collaboration with the IT department at IE Bank Corp. This initiative aims to enhance the management of bank accounts and improve user interactions within the system.

This documentation provides a comprehensive overview of the development process, solutions implemented, and future goals. Thank you for exploring this journey into banking technology.

General System Description

The IE Bank Account Management System aims to improve bank account management by introducing new features and enhancing user interaction. The system is designed for bank employees and students to manage customer accounts and includes:

	•	A Home Page at the root URL to welcome users.
	•	A “Country” field for bank accounts, allowing users to specify the account holder’s country during account creation or updates.

Key Functionalities:

	•	Creating, Reading, Updating, and Deleting (CRUD) bank accounts.
	•	Unit tests to ensure the software is error-free.
	•	CI/CD pipeline managed with GitHub Actions.
	•	Azure deployment with monitoring through Azure Insights.

2. Assumptions, Constraints, Schedule, and Design

A. Assumptions

	•	Required Azure resources will be available throughout the project lifecycle.
	•	The frameworks and tools used will remain stable during development.
	•	At least one developer will be available for the development, testing, and deployment stages.
	•	The UAT environment will accurately reflect the production environment.
	•	Access to GitHub Actions CI/CD tools will be granted for testing and deployment.
	•	Dummy or anonymized data will be used to comply with data privacy regulations.

B. Constraints

	•	Platform: Must use Azure as a cloud service provider, no private servers.
	•	Timeline: UAT deployment by 13/10/2024.
	•	Budget: Limited to $150/month for cloud resources.
	•	Programming Languages:
	•	Frontend in JavaScript (ES5) with Vue.js (v2).
	•	Backend in Python (3.11) using Flask (3.0.0).
	•	Infrastructure managed with Bicep.

C. Schedule

	•	Fixed Deadline: October 15th, 2024, 23:59.

3. Software Requirements

A. Functional Features

Core Functionalities

	1.	Home Page: Displays a welcoming home page at the root URL with navigation links.
	2.	Add Bank Account: Users can create accounts with fields for name, currency, and country.
	3.	Edit Bank Account: Users can update existing account details, including the country field.
	4.	Delete Bank Account: Users can delete accounts by specifying the Account ID.
	5.	Country Validation: Ensures the country field uses ISO 3166-1 country codes.
	6.	View All Accounts: Lists all accounts with basic information.
	7.	Responsive UI: Adapts to various screen sizes for a consistent experience.

B. Non-Functional Requirements

	1.	Security and Compliance: Data must be encrypted at rest and in transit.
	2.	Performance: Must support up to 100 concurrent users in production with response times under 2 seconds.
	3.	Availability: System must have 99.95% uptime with automatic failover.
	4.	Recoverability: Must recover within 1 hour of a failure with no more than 5 minutes of data loss.

4. General System Description

A. System Context

The IE Bank Account Management System integrates various technologies and services provided by Microsoft Azure. It operates within a larger ecosystem, with the following components:

	•	Frontend: Built with Vue.js, serving as the user interface.
	•	Backend: Powered by Flask, providing RESTful APIs.
	•	Database: A PostgreSQL instance hosted on Azure for user account data storage.

B. User Roles

	•	End-users: Create and manage their accounts.
	•	Bank administrators: Responsible for viewing and overseeing accounts.
	•	IT Director: Oversees system operations and technical management.

C. Security Measures

To safeguard sensitive data, GitHub secrets and variables are implemented, ensuring confidentiality and security.

D. Scalability

Monitoring is established for the development and UAT environments to assess web application performance.

5. Software Modelling

A. Use Case Descriptions

	1.	Create Bank Account: Users create a bank account with necessary details.
	•	Steps: User selects “Create Account” → System prompts for account details → User submits the form → System validates and confirms creation.
	2.	Edit Bank Account: Allows users to update existing account details.
	•	Steps: User selects “Edit Account” → System displays account details → User modifies and submits → System confirms update.
	3.	Delete Bank Account: Users delete an existing account.
	•	Steps: User selects “Delete Account” → System prompts for confirmation → User confirms → System deletes the account.

B. Entity Relationship Diagram (ERD)

![image](https://github.com/user-attachments/assets/0b7eb98e-a48d-4834-aeb8-c0eae8d070f9)

C. Data Flow Diagram (DFD)

<img width="801" alt="Screenshot 2024-10-16 at 2 36 48 PM" src="https://github.com/user-attachments/assets/8e253c8e-766a-4a37-af32-c3db1982ea52">

6. Design

A. Infrastructure Architecture

The system is hosted on Azure, with separate resource groups for Development, UAT, and Production environments. Each environment includes:

	•	App Service Plans: Hosts both the frontend and backend applications.
	•	PostgreSQL Flexible Server: Manages account data securely.

B. GUI Mockups

	•	Home Page: Includes navigation links and a welcoming message.
	•	Accounts Page: Provides a table view of accounts with options for CRUD operations.

7. Release Strategy and Environments Design

A. Release Strategy

The application follows a Continuous Integration/Continuous Deployment (CI/CD) model, managed through GitHub Actions. This includes:

	•	Development Phase: New features are developed and submitted via pull requests.
	•	User Acceptance Testing (UAT) Phase: Final validation before production release.

B. Environment Design

	•	Local Development: Individual environments for developers to test and build features.
	•	Cloud Development: Cloud-based setup for comprehensive testing.
	•	UAT: Validation environment for stakeholder testing before production.

8. Software Quality Assurance (SQA)

A. Testing Strategy

The testing approach includes multiple layers to ensure comprehensive coverage:

	•	Unit Testing: Validate core business logic, such as account creation and field validations.
	•	Functional Testing: End-to-end testing for key user interactions.

B. Key Tests

	•	Create Account Test: Verifies that new accounts are created correctly.
	•	Error Handling Test: Confirms that invalid inputs are handled appropriately.
