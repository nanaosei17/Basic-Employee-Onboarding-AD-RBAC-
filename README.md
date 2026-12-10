# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
* Northstar Medical Group, a growing fictional healthcare organization, relied on a third-party MSP to manage employee onboarding and access. As the company grew, users were assigned access inconsistently without a structured RBAC policy or standardized onboarding process. There were also no audit trails, creating potential HIPAA compliance risks.

## Solution Overview
* The solution was to establish a more structured and consistent employee onboarding process in Active Directory and ensure users received access based on their job roles. I created a department-based OU structure, organized users into security groups, and provisioned user accounts. I also simulated a mock ticket where a user was provisioned the incorrect level of access.

## Video Walkthrough
[Walkthrough] (https://www.loom.com/share/fe52595cd2f64efd8b64eb4e00dbbcd7)

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Solved a mock ticket where a user was given incorrect access
* Fully documented my steps from beginning to end
