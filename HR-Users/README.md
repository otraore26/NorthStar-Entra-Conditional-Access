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

