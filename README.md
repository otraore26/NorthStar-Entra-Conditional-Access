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

[🎫 Open the NorthStar IAM Ticketing System](https://northstar-iam-lab-ot26.royalrook4096.chatgpt.site/)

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
Step 1 – Verify Microsoft Entra ID Licensing and Synchronization
I accessed the Microsoft Entra Admin Center to verify that the NorthStar Medical Group tenant had the appropriate licensing and synchronization capabilities to support Conditional Access policies.

I confirmed the following configuration.
- Microsoft Entra ID Premium P1
- Microsoft Entra Connect enabled
- Last synchronization completed less than one hour ago
- 19 users
- 13 groups
This verification established that the hybrid identity environment was operational and supported Conditional Access configuration.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/Sarah-Johnson-Entra-ID-Overview.png">

Step 2 – Verify HR Security Group Membership
I navigated to Microsoft Entra ID → Groups → All Groups → HR-Users → Members to verify the membership of the HR security group.

I confirmed that the following five employees were members of the group.
Employee	Department
Angela Brooks	Human Resources
Jane Cooper	Human Resources
Michelle Grant	Human Resources
Sandra Torres	Human Resources
Sarah Johnson	Human Resources
This verification ensured that Sarah Johnson and the other HR employees were included in the intended policy scope.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/5bd163dcd61cb96463d0bff592829d06a85c3c19/Images/Dashboard%20screenshot%20with%20blurred%20account%20details%20(1).png">

Step 3 – Create the Conditional Access Policy and Assign the HR Security Group
I navigated to Microsoft Entra ID → Conditional Access → Policies → New Policy.

I created a new Conditional Access policy using the following naming convention.

CA-001-Require-MFA-HR

Under Assignments → Users, I configured the following settings.
- Selected Include.
- Selected Select users and groups.
- Checked Users and groups.
- Selected the HR-Users security group.
- Confirmed the selection.
Using group-based assignments simplifies access management by allowing future HR employees to inherit the policy when they become members of the security group

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/MFA%20Conditional%20Access%20Policy%20Setup.png">

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/630fca57f1bda301953b3c9223937f94f47860a1/Images/3-2%20Inside%20Countries%20locations.webp">

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/630fca57f1bda301953b3c9223937f94f47860a1/Images/3-3%20Name%20Countries.webp">


Step 4 – Configure Target Resources
I navigated to Target Resources → Resources (formerly cloud apps) → Select Resources.

I selected Office 365 as the target resource for the Conditional Access policy.

This configuration targets Microsoft 365 services that HR employees use to communicate and manage confidential employee information, including:
- Microsoft Exchange Online
- Microsoft Teams
- SharePoint Online
- OneDrive for Business

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/Resources%20screen%20with%20blurred%20account%20header.png">

Step 5 – Configure Multifactor Authentication Grant Controls
Under Access Controls → Grant, I configured the authentication requirements for HR employees.

I selected the following options.
- Grant access
- Require multifactor authentication
Once enforced, this configuration will require HR employees to satisfy an additional authentication requirement when accessing the targeted resources.

This control helps mitigate the risk of unauthorized access resulting from compromised passwords and credential-based phishing attacks.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/Microsoft%20Entra%20account%20privacy%20edit.png">

Step 6 – Review the Conditional Access Policy Configuration
I reviewed the policy configuration to ensure that the assignments, target resources, and authentication requirements aligned with the change request.
Configuration	Selected Value
Policy Name	CA-001-Require-MFA-HR
Included Group	HR-Users
Target Resource	Office 365
Network	Not configured
Conditions	None configured
Grant Controls	Require MFA
Session Controls	None configured
Policy State	Report-only
I selected Report-only mode to evaluate the potential impact of the policy before enforcing it.

During the configuration process, Microsoft Entra ID displayed a warning indicating that Security Defaults needed to be disabled before enabling Conditional Access policies.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/MFA%20Conditional%20Access%20Policy%20Setup.png">

Step 7 – Transition from Security Defaults to Conditional Access
To address the configuration warning, I navigated to Microsoft Entra ID → Overview → Properties → Manage Security Defaults.

I configured the following settings.
- Selected Disabled under Security Defaults.
- Selected My organization is planning to use Conditional Access.
- Checked Replace security defaults by enabling Conditional Access policies.
This transition allows the organization to implement customized authentication requirements based on security groups, applications, and business requirements while maintaining baseline security protections through replacement policies.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/Microsoft%20Entra%20security%20defaults%20privacy%20edit.png">

### Step 8 – Verify Conditional Access Policy Creation

After creating the policy, I navigated to **Microsoft Entra ID → Conditional Access → Policies** to verify that the custom policy was successfully created.

I confirmed that four Microsoft-managed policies were enabled and one custom Conditional Access policy was configured in **Report-only** mode.

#### Conditional Access Policy Overview

| Policy Name | Created By | Status |
|---|---|---|
| Block legacy authentication | Microsoft | 🟢 On |
| Multifactor authentication for Azure Management | Microsoft | 🟢 On |
| Multifactor authentication for all users | Microsoft | 🟢 On |
| Multifactor authentication for admins | Microsoft | 🟢 On |
| CA-001-Require-MFA-HR | User | 🟡 Report-only |

#### Validation Results

- ✅ Successfully created the custom Conditional Access policy.
- ✅ Verified that all four Microsoft-managed policies were enabled.
- ✅ Confirmed that the HR-specific policy was in Report-only mode.
- ✅ Verified the policy was ready for testing before enforcement.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/Privacy-edited%20Conditional%20Access%20policies.png">



---
### Scenario 02 – Payroll from Abroad

Karen Mills, a member of the Finance department at NorthStar
Medical Group, is traveling internationally when her manager
requests an urgent payroll correction.

To protect sensitive payroll and financial information,
management requests geographic access restrictions limiting
Office 365 access to the United States and Cyprus.

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010052 |
| Affected User | Karen Mills |
| Department | Finance |
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Security Group | Finance-Users |
| Target Resources | Office 365 |
| Approved Countries | United States and Cyprus |
| Grant Control | Block access |
| Status | 🟢 Completed |

#### Implementation Evidence
#### Step 1 – Verify Finance Security Group Membership

Before implementing the geographic access restriction, I verified
that Karen Mills was a member of the Finance-Users security group
in Microsoft Entra ID.

I navigated to the following location:

**Microsoft Entra ID → Groups → Finance-Users → Members**

Under the Direct members tab, I confirmed that the security group
contained five members, including Karen Mills.

| Full Name | Object Type | Membership Status |
|---|---|---|
| David Chen | User | 🟢 Verified |
| James Whitfield | User | 🟢 Verified |
| Karen Mills | User | 🟢 Verified |
| Lisa Park | User | 🟢 Verified |
| Robert Hayes | User | 🟢 Verified |

Verifying group membership ensured that Karen Mills was within
the intended scope of the Conditional Access policy.

Using group-based assignments simplifies identity lifecycle
management and ensures that future employees added to the
Finance-Users security group inherit the same geographic
access restrictions.


#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/bdae7baacbe5df6873fbd7f7540329e77347d72f/Images/1-Verify-Finance-Group-Membership.png">

#### Step 2 – Access Microsoft Entra Conditional Access

After verifying Karen Mills' membership in the Finance-Users
security group, I navigated to the Microsoft Entra Conditional
Access dashboard to review the existing security policies.

**Microsoft Entra ID → Conditional Access → Overview**

I reviewed the Policy Summary to establish a baseline before
implementing the new geographic access restriction.

The dashboard displayed the following configuration.

| Policy Status | Count |
|---|---|
| 🟢 Enabled | 4 |
| 🟡 Report-only | 1 |
| 🔴 Disabled | 0 |
| Total Policies | 5 |

I also confirmed that no existing Conditional Access policies
were configured with a Named Location condition.

| Security Configuration | Details |
|---|---|
| Microsoft-Managed Policies | 4 |
| Policies Using Named Locations | 0 |
| Users Without Policy Coverage (Last 7 Days) | 3 |

Reviewing the existing Conditional Access environment helped
establish the current security posture and identify potential
policy conflicts before implementing the geographic access
restriction for the Finance department.

Under the **Manage** section, I selected **Named locations**
to begin configuring the approved countries.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/4b356d895b76779f997f42fca60339f25ac3b100/Images/Dashboard%20screenshot%20with%20blurred%20account%20details%20(1).png">


#### Step 3 – Navigate to Named Locations

After reviewing the existing Conditional Access policies,
I navigated to the Named locations section to configure
the geographic access restrictions requested by management.

**Microsoft Entra ID → Conditional Access → Named locations**

Under the **All Named Locations** tab, I confirmed that
no named locations had previously been configured in
the environment.

| Configuration | Details |
|---|---|
| Existing Named Locations | 0 |
| Location Type | Countries/Regions |
| Approved Country 1 | 🇺🇸 United States |
| Approved Country 2 | 🇨🇾 Cyprus |
| Intended Named Location | Allowed-Countries-USA-Cyprus |

Named locations allow administrators to define geographic
regions or IP address ranges that can be referenced in
Conditional Access policies.

To meet the business requirements, I selected
**+ Countries location** to begin creating a named location
containing the United States and Cyprus.

This configuration will allow me to exclude the approved
countries from the geographic blocking policy applied to
the Finance-Users security group.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/26bc0c542100cd91593e7cdba714984ee8f5b973/Images/3-1%20Name-Location-Overview.webp">

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/MFA%20Conditional%20Access%20Policy%20Setup.png">

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/630fca57f1bda301953b3c9223937f94f47860a1/Images/3-2%20Inside%20Countries%20locations.webp">

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/630fca57f1bda301953b3c9223937f94f47860a1/Images/3-3%20Name%20Countries.webp">


#### Step 4 – Create a New Conditional Access Policy

After creating and verifying the approved named location,
I navigated back to the Conditional Access dashboard to
create a new policy for the Finance department.

**Microsoft Entra ID → Conditional Access → Create new policy**

I entered the following policy name.

**CA-002-Block-Outside-USA-Cyprus**

I followed a standardized naming convention to simplify
policy identification, administration, troubleshooting,
and auditing.

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Policy ID | CA-002 |
| Policy Purpose | Geographic Access Restrictions |
| Assignment Type | Users and groups |
| Include | Select users and groups |
| Intended Security Group | Finance-Users |
| Initial Policy Mode | 🟡 Report-only |

Under **Assignments → Users**, I performed the following actions.

1. Selected **Users and groups**.
2. Selected the **Include** tab.
3. Selected **Select users and groups**.
4. Checked the **Users and groups** option.
5. Clicked **0 users and groups selected** to open the
   group selection window.

I chose a group-based assignment to limit the scope of the
policy to Finance department employees and prevent unintended
access restrictions for other departments.

I also maintained the policy in **Report-only** mode to allow
for testing and validation before enforcement.

#### Implementation Evidence
<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/4-Create%20Conditional-Access-Policy.webp">

#### Step 5 – Assign the Finance Security Group

After opening the **Select users and groups** window,
I located and selected the **Finance-Users** security group
to define the scope of the Conditional Access policy.

I performed the following actions.

1. Located the **Finance-Users** security group.
2. Checked the box next to **Finance-Users**.
3. Verified that the group appeared under **Selected (1)**.
4. Clicked **Select** to confirm the assignment.

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Assignment Type | Users and groups |
| Security Group | Finance-Users |
| Department | Finance |
| Total Group Members | 5 |
| Affected User | Karen Mills |
| Individual User Assignment | None |
| Selection Status | 🟢 Selected |

I selected the Finance-Users security group instead of
assigning the policy individually to Karen Mills.

This group-based approach simplifies identity and access
management, reduces administrative overhead, and ensures
that future employees added to the Finance department's
security group automatically fall within the policy's scope.

It also prevents the geographic restriction from affecting
users outside the Finance-Users security group.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/5-Select-Finance-Users.webp">

#### Step 6 – Verify Finance Security Group Assignment

After selecting the Finance-Users security group, I returned
to the Conditional Access policy configuration page to verify
that the group was successfully included.

Under **Assignments → Users → Include**, I confirmed that
the Finance-Users security group was listed and that the
policy displayed **Specific users included**.

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Assignment Type | Users and groups |
| Include | Select users and groups |
| Security Group | Finance-Users |
| Total Groups Selected | 1 |
| Total Group Members | 5 |
| Assignment Status | 🟢 Verified |
| Policy Mode | 🟡 Report-only |

Verifying the security group assignment ensured that the
intended Finance department employees, including Karen Mills,
were within the scope of the Conditional Access policy.

I also confirmed that no additional security groups or
individual users were selected, reducing the risk of
unintended access restrictions across other departments.

After validating the group assignment, I proceeded to
**Target resources** to configure Office 365 as the
application protected by the policy.

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/6-Verify-Finance-Group-Assignment.webp">


#### Step 7 – Configure Target Resources (Office 365)

After verifying the Finance-Users security group assignment,
I proceeded to configure the cloud resources that would be
protected by the Conditional Access policy.

**Assignments → Target resources → Resources (formerly cloud apps)**

I performed the following actions.

1. Selected **Target resources**.
2. Selected **Resources (formerly cloud apps)**.
3. Selected the **Include** tab.
4. Selected **Select resources**.
5. Clicked **Select specific resources**.
6. Located and selected **Office 365**.
7. Verified that Office 365 appeared under **Selected (1)**.
8. Clicked **Select** to confirm the resource assignment.

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Security Group | Finance-Users |
| Resource Type | Cloud Applications |
| Target Resource | Office 365 |
| Total Resources Selected | 1 |
| Selection Status | 🟢 Selected |
| Policy Mode | 🟡 Report-only |

I selected Office 365 because Finance department employees
use Microsoft cloud services to communicate, collaborate,
and access sensitive payroll and financial information.

The selected resource includes services such as:

- Microsoft Exchange Online
- Microsoft SharePoint Online
- Microsoft Teams
- Microsoft OneDrive for Business

Targeting Office 365 aligns the Conditional Access policy
with the business requirements while limiting its impact
on unrelated enterprise applications.

#### Implementation Evidence
<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/7-Select-Office365-Target-Resources.webp">

#### Step 8 – Verify Office 365 Target Resource Assignment

After selecting Office 365, I returned to the Conditional
Access policy configuration page to verify that the target
resource was successfully included.

**Assignments → Target resources → Include**

I confirmed that Office 365 appeared under **Select specific
resources** and that the Target resources section displayed
**1 resource included**.

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Security Group | Finance-Users |
| Resource Type | Resources (formerly cloud apps) |
| Target Resource | Office 365 |
| Total Resources Included | 1 |
| Resource Assignment | 🟢 Verified |
| Policy Mode | 🟡 Report-only |

Verifying the target resource assignment ensured that the
geographic access restriction was scoped to Office 365
applications used by Finance department employees.

I also confirmed that no additional cloud resources were
selected, reducing the risk of unintended access restrictions
on unrelated business applications.

After validating the target resource assignment, I proceeded
to the **Network** section to configure geographic access
restrictions based on the approved countries.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/8-Verify-Office365-Assignement.webp">


#### Step 9 – Configure Network and Geographic Access Restrictions

After verifying the Office 365 target resource assignment,
I proceeded to configure the network conditions that
determine where Finance department employees can access
corporate resources.

**Assignments → Network → Configure**

I performed the following actions.

1. Selected **Network**.
2. Set **Configure** to **Yes**.
3. Selected the **Include** tab.
4. Selected **Any network or location**.
5. Navigated to the **Exclude** tab.
6. Selected **Selected networks and locations**.
7. Opened the **Select networks** window.
8. Located the previously created named location
   **Allowed-Countries-USA-Cyprus**.

The intended network configuration is shown below.

| Configuration | Details |
|---|---|
| Network Configuration | Enabled |
| Include | Any network or location |
| Exclude | Selected networks and locations |
| Named Location | Allowed-Countries-USA-Cyprus |
| Location Type | Countries (IP) |
| Approved Country 1 | 🇺🇸 United States |
| Approved Country 2 | 🇨🇾 Cyprus |
| Policy Mode | 🟡 Report-only |

By including all network locations and excluding only the
approved named location, the policy is designed to block
Office 365 access from unauthorized countries once the
Block access grant control is configured and enforced.

#### Expected Access Behavior

| Geographic Location | Expected Result |
|---|---|
| 🇺🇸 United States | 🟢 Excluded from geographic block |
| 🇨🇾 Cyprus | 🟢 Excluded from geographic block |
| 🇨🇦 Canada | 🔴 Blocked |
| 🇫🇷 France | 🔴 Blocked |
| 🇬🇧 United Kingdom | 🔴 Blocked |
| 🌍 All Other Countries | 🔴 Blocked |
| Unknown Locations | 🔴 Blocked |

This configuration supports the organization's Zero Trust
security strategy by evaluating the network location of
each sign-in request and restricting access to sensitive
financial resources based on approved geographic locations.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/9-Configure-Geographic-Restriction.webp">

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/9-1-Select-Networks.webp">

#### Step 10 – Configure Grant Controls (Block Access)

After configuring the network conditions, I proceeded to
configure the grant controls that determine how Microsoft
Entra ID handles sign-in attempts matching the policy
conditions.

**Conditional Access → Access controls → Grant**

I performed the following actions.

1. Selected **Grant** under Access controls.
2. Selected **Block access**.
3. Reviewed the selected grant control.
4. Clicked **Select** to confirm the configuration.

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Security Group | Finance-Users |
| Target Resource | Office 365 |
| Network | Any network or location |
| Approved Countries | United States and Cyprus |
| Grant Control | 🔴 Block access |
| Session Controls | Not configured |
| Policy Mode | 🟡 Report-only |

I selected **Block access** to prevent Finance department
employees from accessing Office 365 resources from
unauthorized geographic locations once the policy is enforced.

This security control helps protect sensitive corporate
information, including:

- Employee payroll records
- Confidential financial documents
- Banking and payment information
- Corporate email communications
- Sensitive financial reports

I maintained the policy in **Report-only** mode to evaluate
its potential impact and identify unintended access
restrictions before enabling enforcement.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/10-%20Configure-Block-Access.webp">


#### Step 11 – Review Conditional Access Policy Configuration

After configuring the Block access grant control, I reviewed
the Conditional Access policy settings before creating the
policy in Microsoft Entra ID.

I reviewed the user assignments, target resources, network
conditions, grant controls, and policy deployment mode.

**Microsoft Entra ID → Conditional Access → New Policy**

| Configuration | Details |
|---|---|
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Security Group | Finance-Users |
| Target Resource | Office 365 |
| Network | Any network or location |
| Network Exclusions | 2 selected |
| Approved Countries | United States and Cyprus |
| Conditions | 1 condition selected |
| Grant Control | 🔴 Block access |
| Session Controls | None |
| Enable Policy | 🟡 Report-only |

#### Pre-Deployment Review

Before deploying the policy, I reviewed the following
configuration items.

- ✅ Finance-Users security group selected.
- ✅ Office 365 selected as the target resource.
- ✅ Network conditions configured.
- ⚠️ Additional network exclusion requires review.
- ✅ Block access grant control configured.
- ✅ Report-only mode selected.

#### Why Report-Only Mode?

I selected **Report-only** mode to evaluate the potential
impact of the Conditional Access policy before enforcing
geographic access restrictions.

This approach allows me to:

- Monitor sign-in activity without interrupting business operations.
- Identify potential policy misconfigurations.
- Evaluate legitimate and unauthorized sign-in attempts.
- Reduce the risk of accidental user lockouts.
- Validate policy behavior before enforcement.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/11-Review-Conditional-Access-Policy.webp">

#### Step 12 – Verify Conditional Access Policy Creation

After creating the Conditional Access policy, I returned
to the Policies dashboard to verify that the new policy
was successfully created and saved in Microsoft Entra ID.

**Microsoft Entra ID → Conditional Access → Policies**

I confirmed the presence of six Conditional Access policies,
including four Microsoft-managed policies and two custom
policies created for NorthStar Medical Group.

| Policy Name | Created By | Status |
|---|---|---|
| Block legacy authentication | Microsoft | 🟢 On |
| Multifactor authentication for Azure Management | Microsoft | 🟢 On |
| Multifactor authentication for all users | Microsoft | 🟢 On |
| Multifactor authentication for admins | Microsoft | 🟢 On |
| CA-001-Require-MFA-HR | User | 🟡 Report-only |
| CA-002-Block-Outside-USA-Cyprus | User | 🟡 Report-only |

#### Policy Deployment Summary

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010052 |
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Department | Finance |
| Security Group | Finance-Users |
| Target Resource | Office 365 |
| Approved Countries | United States and Cyprus |
| Grant Control | Block access |
| Creation Date | December 29, 2026 |
| Policy Creation | 🟢 Successful |
| Deployment Mode | 🟡 Report-only |
| Enforcement | Pending Validation |

The newly created Conditional Access policy was successfully
deployed in Report-only mode.

This deployment approach allows me to evaluate sign-in
activity, identify potential policy misconfigurations,
and assess the impact of geographic access restrictions
without disrupting legitimate business operations.

The next phase involves validating the policy using the
Conditional Access What If tool and reviewing Microsoft
Entra ID sign-in logs before enabling enforcement.

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/12-Verify%20Conditional%20Access%20Policy%20Creation.webp">

#### Step 13 – Investigate Authentication and Sign-In Details

After reviewing Karen Mills' sign-in activity, I selected
the authentication event to perform a detailed investigation
and evaluate access from Cyprus, an approved geographic
location under the Conditional Access policy.

**Microsoft Entra ID → Users → Sign-in logs → Activity Details → Basic info**

#### Authentication Event Details

| Configuration | Details |
|---|---|
| User | Karen Mills |
| Department | Finance |
| Security Group | Finance-Users |
| Sign-In Date | December 29, 2026 |
| Sign-In Time | 8:26:56 PM |
| Application | Azure Portal |
| Resource | Azure Resource Manager |
| Authentication Requirement | Multifactor Authentication (MFA) |
| Authentication Status | 🟢 Success |
| MFA Requirement | 🟢 Satisfied |
| Approved Test Location | 🇨🇾 Cyprus |
| Geographic Access Validation | 🟡 Pending |

#### Expected Geographic Access Behavior

Cyprus is included in the approved named location
**Allowed-Countries-USA-Cyprus**.

Karen Mills should be able to access Office 365 from
Cyprus, provided that all other applicable authentication
and security requirements are satisfied.

| Geographic Location | Expected Result |
|---|---|
| 🇺🇸 United States | 🟢 Permitted by geographic policy |
| 🇨🇾 Cyprus | 🟢 Permitted by geographic policy |
| 🌍 All Other Countries | 🔴 Blocked upon enforcement |

#### Implementation Evidence

<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/13-karen-Mills-sign-In-Logos.webp">

#### Step 14 – Review Sign-In Activity and MFA Authentication

After identifying Karen Mills' international sign-in activity,
I opened the authentication event to investigate additional
details and verify that the organization's authentication
requirements were satisfied.

**Microsoft Entra ID → Users → Sign-in logs → Activity Details → Basic info**

I reviewed the authentication status, MFA requirements,
user identity, application, and target resource information.

#### Authentication Details

| Configuration | Details |
|---|---|
| User | Karen Mills |
| Department | Finance |
| Security Group | Finance-Users |
| Sign-In Date | December 29, 2026 |
| Sign-In Time | 8:26:56 PM |
| Application | Azure Portal |
| Resource | Azure Resource Manager |
| Authentication Requirement | Multifactor Authentication (MFA) |
| Authentication Status | 🟢 Successful |
| MFA Requirement | 🟢 Satisfied |
| User Type | Member |
| Continuous Access Evaluation | No |
| Approved Countries | 🇺🇸 United States and 🇨🇾 Cyprus |
| Sign-In Log Review | 🟢 Completed |

#### Authentication Findings

During the investigation, I identified the following
authentication message.

> MFA requirement satisfied by claim in the token.

This message indicates that Microsoft Entra ID recognized
an existing MFA claim within the authentication token,
satisfying the multifactor authentication requirement
without requiring an additional MFA prompt for this event.

#### Validation Summary

- ✅ Verified Karen Mills' user account.
- ✅ Confirmed Finance-Users security group membership.
- ✅ Confirmed successful user authentication.
- ✅ Confirmed that the MFA requirement was satisfied.
- ✅ Identified the application and target resource.
- ✅ Reviewed international sign-in activity.
- ✅ Verified Conditional Access policy creation.
- ✅ Confirmed successful deployment in Report-only mode.
- ✅ Completed the sign-in log investigation.

#### Security Assessment

This investigation demonstrated my ability to analyze
Microsoft Entra ID sign-in logs, verify authentication
requirements, investigate international access activity,
and review Conditional Access configurations.

The authentication review confirmed that Karen Mills
successfully satisfied the organization's MFA requirements.

Geographic enforcement for Office 365 requires separate
validation through the Conditional Access policy results.

#### Implementation Evidence
<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/2613ce740b070297491c38a2c6a40370016df8a5/Images/14-Karen%20Mills-Sign-In-Details.webp">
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
<img width="1000" alt="image" src="https://github.com/otraore26/NorthStar-Entra-Conditional-Access/blob/75387241d8d3c134fcd0d65ce779de4628b1bdc8/Images/Privacy-edited%20Conditional%20Access%20policies.png">
Pending implementation.

#### Step 15 – Final Implementation Summary and Ticket Resolution

Following the implementation and review of the Conditional
Access policy, I documented the configuration, authentication
findings, and geographic sign-in investigation.

#### Implementation Summary

| Configuration | Status |
|---|---|
| Finance Group Membership Verification | ⚫ Completed |
| Named Location Creation | ⚫ Completed |
| Conditional Access Policy Creation | ⚫ Completed |
| Finance Security Group Assignment | ⚫ Completed |
| Office 365 Resource Assignment | ⚫ Completed |
| Network Configuration | ⚫ Configured |
| Block Access Grant Control | ⚫ Configured |
| Report-Only Deployment | ⚫ Successful |
| MFA Authentication Verification | ⚫ Successful |
| Sign-In Log Investigation | ⚫ Completed |
| Conditional Access Evaluation Review | ⚫ Completed |

#### Ticket Resolution

| Configuration | Details |
|---|---|
| Ticket ID | CHG0010052 |
| Assigned To | Ousmane Traore |
| Role | IAM Engineer |
| Affected User | Karen Mills |
| Department | Finance |
| Policy Name | CA-002-Block-Outside-USA-Cyprus |
| Deployment Mode | Report-only |
| Implementation Date | December 29, 2026 |
| Configuration Phase | ⚫ Completed |

#### Work Notes

Successfully created and deployed a geographic Conditional
Access policy in Microsoft Entra ID targeting the
Finance-Users security group and Office 365 resources.

Configured a named location for the United States and
Cyprus and selected the Block access grant control.

Reviewed international sign-in activity, investigated
authentication details, verified MFA satisfaction, and
analyzed Conditional Access policy evaluation results.

The policy was deployed in Report-only mode to support
controlled testing and minimize business disruption.

#### Resolution

The Conditional Access configuration and Report-only
deployment were successfully completed.

Before production enforcement, the additional network
exclusion must be reviewed and geographic restrictions
validated against Office 365 sign-in events.

#### Skills Demonstrated

- Microsoft Entra ID Administration
- Identity and Access Management (IAM)
- Conditional Access Policy Configuration
- Geographic Access Restrictions
- Named Locations Management
- Multifactor Authentication (MFA)
- Group-Based Access Management
- Sign-In Log Analysis
- Zero Trust Security Principles
- Change Management and Documentation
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


