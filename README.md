# NorthStar-Entra-Conditional-Access

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/e686b79ab41281df9fab8d17869a9030249b7892/Images/Northstar%20conditional%20access%20planning.png">

## 🏥 Business Scenario

NorthStar Medical Group (NMG) is a growing healthcare organization
that relies on Microsoft 365 and cloud-based applications to support
daily business operations across Human Resources, Finance, IT,
and Operations.

Following the successful implementation of a hybrid identity
infrastructure using Active Directory Domain Services (AD DS),
Microsoft Entra ID, and Microsoft Entra Connect Sync, the
organization is preparing to strengthen its identity security posture.

During a simulated internal cybersecurity assessment, the security
team identified several potential security risks:

- Unauthorized access using compromised credentials.
- Access to corporate resources from noncompliant devices.
- Authentication attempts from unauthorized geographic locations.
- Inconsistent multifactor authentication requirements.
- Exposure to legacy authentication protocols.

The Chief Information Security Officer (CISO) has assigned the
Identity and Access Management (IAM) team responsibility for
developing a Conditional Access strategy aligned with Zero Trust
principles.

---

## 👨🏾‍💻 My Role as an IAM Engineer

As the IAM Engineer assigned to this simulated project, I am
responsible for designing, implementing, testing, and validating
five Microsoft Entra Conditional Access policies.

### Key Responsibilities

- Review security requirements and change requests.
- Design Conditional Access policies.
- Configure group-based policy assignments.
- Implement multifactor authentication (MFA).
- Configure location-based access restrictions.
- Enforce device compliance requirements.
- Block legacy authentication protocols.
- Test policies using Report-only mode.
- Analyze Microsoft Entra sign-in logs.
- Document implementation evidence and resolution notes.
- Close tickets following successful validation.

---

## 🎯 Project Objective

The objective of this project is to demonstrate the complete IAM
change management lifecycle, from receiving security requirements
through policy design, implementation, testing, validation,
documentation, and ticket closure.

---

## 🛠️ Technologies and Tools

- Microsoft Entra ID
- Microsoft Entra Conditional Access
- Active Directory Domain Services (AD DS)
- Microsoft Entra Connect Sync
- Microsoft Intune
- Microsoft Authenticator
- PowerShell
- Microsoft Entra Sign-in Logs
- Conditional Access What If Tool
- NorthStar IAM Ticketing System

---

## 🎫 Interactive IAM Ticketing System

As part of this project, I developed a simulated ticketing system
to manage and document Conditional Access change requests.

The ticketing system supports:

- Change request management
- Ticket status tracking
- Screenshot evidence collection
- Implementation documentation
- Resolution notes
- Ticket closure and reopening

### Access the Ticketing System

[📥 Download NorthStar IAM Ticketing System](./NorthStar-Ticket-Desk.html?raw=true)

---

## 📋 Change Request Dashboard

| Ticket ID | Scenario | Security Group | Status |
|---|---|---|---|
| CHG0010051 | The Offer Letter | HR-Users | 🟡 Planned |
| CHG0010052 | Payroll from Abroad | Finance-Users | 🟡 Planned |
| CHG0010053 | The Replacement Laptop | IT-Users | 🟡 Planned |
| CHG0010054 | The Shift Handoff | Operations-Users | 🟡 Planned |
| CHG0010055 | The Old Mail Client | Test-Users | 🟡 Planned |

---

## 🔐 Business Scenarios and Security Solutions

### Scenario 01 – The Offer Letter

Sarah Johnson, a Talent Acquisition Specialist, is preparing
to send an employment offer to a newly hired nurse when several
HR employees receive suspicious phishing emails attempting to
steal their corporate credentials.

Management requests additional authentication requirements to
protect confidential employee information.

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010051 |
| Policy Name | CA-001-Require-MFA-HR |
| Security Group | HR-Users |
| Target Resources | Office 365 |
| Grant Control | Require MFA |
| Status | 🟡 Planned |

#### Implementation Evidence

Pending implementation.

---

### Scenario 02 – Payroll from Abroad

James Whitfield, a Finance Coordinator, is traveling internationally
when his manager requests an urgent payroll correction.

Management requests geographic access restrictions to protect
sensitive financial information.

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010052 |
| Policy Name | CA-002-Block-Outside-USA |
| Security Group | Finance-Users |
| Target Resources | Office 365 |
| Network Condition | Outside the United States |
| Grant Control | Block access |
| Status | 🟡 Planned |

#### Implementation Evidence

Pending implementation.

---

### Scenario 03 – The Replacement Laptop

Priya Patel receives a replacement laptop following a hardware
failure. During device preparation, the IT department discovers
that BitLocker encryption and other security configurations
remain incomplete.

Management requests that IT employees use compliant devices
when accessing corporate resources.

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010053 |
| Policy Name | CA-003-Require-Compliant-Device |
| Security Group | IT-Users |
| Target Resources | Office 365 |
| Device Management | Microsoft Intune |
| Grant Control | Require compliant device |
| Status | 🟡 Planned |

#### Implementation Evidence

Pending implementation.

---

### Scenario 04 – The Shift Handoff

Natalie Ross, an Operations Coordinator, frequently accesses
Microsoft Teams, Outlook, and SharePoint from different
workstations during employee shift transitions.

Management requests stronger identity verification to protect
business-critical resources.

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010054 |
| Policy Name | CA-004-Require-MFA-Operations |
| Security Group | Operations-Users |
| Target Resources | Office 365 |
| Grant Control | Require MFA |
| Status | 🟡 Planned |

#### Implementation Evidence

Pending implementation.

---

### Scenario 05 – The Old Mail Client

During a workstation assessment, Carlos Rivera discovers an older
email application that repeatedly requests authentication credentials.

The security team requests a controlled pilot to evaluate and block
legacy authentication protocols.

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010055 |
| Policy Name | CA-005-Block-Legacy-Authentication |
| Security Group | Test-Users |
| Target Resources | All resources |
| Client Apps | Legacy authentication clients |
| Grant Control | Block access |
| Status | 🟡 Planned |

#### Implementation Evidence

Pending implementation.

---

## 📈 Project Progress

- [x] Configure Active Directory Domain Services
- [x] Create departmental security groups
- [x] Configure Microsoft Entra Connect Sync
- [x] Synchronize users and security groups
- [x] Define business requirements
- [x] Create change request tickets
- [ ] Configure Conditional Access policies
- [ ] Perform Report-only testing
- [ ] Validate policy enforcement
- [ ] Collect implementation screenshots
- [ ] Document lessons learned
- [ ] Close change requests

---

## 👤 Project Information

| Information | Details |
|---|---|
| Project Author | Ousmane Traore |
| Project Role | IAM Engineer |
| Organization | NorthStar Medical Group |
| Environment | Hybrid Identity Homelab |
| Security Framework | Zero Trust |
| Project Status | 🟡 In Progress |

---

> **Disclaimer:** NorthStar Medical Group is a fictional healthcare
> organization created for educational purposes. This project
> simulates enterprise IAM engineering responsibilities.


