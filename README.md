# Project 09 — Automated Microsoft Entra ID User Provisioning

## Project Overview

Automated Microsoft Entra ID user provisioning and security group membership using PowerShell and Azure CLI in a cloud lab environment.

The project demonstrates identity lifecycle management, bulk administration, authentication troubleshooting, and membership verification.

## Technologies Used

- Microsoft Entra ID
- Azure CLI
- PowerShell
- Microsoft Graph
- Microsoft Azure Portal

## Architecture

```mermaid
flowchart LR
    A[PowerShell] --> B[Azure CLI]
    B --> C[Microsoft Entra ID]
    C --> D[Cloud Users]
    C --> E[Cloud-Operations Group]
    D --> E
    E --> F[Membership Verification]
```

## Implementation Results

| Task | Status |
|---|---|
| Individual user provisioning | Completed |
| Bulk user provisioning | Completed |
| Security group creation | Completed |
| Group membership assignment | Completed |
| Authentication troubleshooting | Completed |
| Duplicate membership investigation | Completed |
| Final membership verification | 5 users |

## 1. Automated User Provisioning

Created cloud-only Entra ID users using Azure CLI from PowerShell, with mandatory password changes at first sign-in.

![Automated user provisioning](./01-entra-user-provisioning.webp)

## 2. Azure Portal Verification

Verified successful user provisioning directly through the Microsoft Entra ID administration interface.

![Entra ID user verification](./02-entra-user-verification.webp)

## 3. Security Group Membership

Configured the Cloud-Operations security group and verified five assigned members.

| Display Name | Username |
|---|---|
| John Smith | johnsmith |
| Michael Brown | michaelbrown |
| Emily Davis | emilydavis |
| David Wilson | davidwilson |
| Sarah Johnson | sjohnson |

```powershell
az ad group member list --group "Cloud-Operations" --query "[].{Name:displayName,Username:userPrincipalName}" -o table
```

![Cloud Operations membership](./03-cloud-operations-membership.webp)

## 4. Bulk Membership Automation

Used a PowerShell loop to retrieve Entra ID user object IDs and assign users to the security group.

```powershell
$groupId = az ad group show --group "Cloud-Operations" --query id -o tsv

$users = @(
    "johnsmith",
    "sjohnson",
    "michaelbrown",
    "emilydavis",
    "davidwilson"
)

foreach ($user in $users) {
    $userId = az ad user show --id "$user@$domain" --query id -o tsv

    az ad group member add `
        --group $groupId `
        --member-id $userId
}
```

## 5. Troubleshooting and Resolution

| Issue | Resolution |
|---|---|
| Microsoft Graph PowerShell authentication | Established an Azure CLI session |
| Password policy rejection | Used a compliant temporary password |
| Duplicate group membership | Investigated existing memberships and verified final group state |
| CLI membership count error | Parsed JSON output using PowerShell |

During a membership assignment rerun, Azure returned duplicate object reference errors. A subsequent membership query confirmed that all five intended users were present.

![Duplicate membership troubleshooting](./04-duplicate-membership-troubleshooting.webp)

A future automation improvement would be to check existing membership before attempting each assignment, making the workflow idempotent.

## Automated Bulk User Provisioning

Enhanced the provisioning workflow to automatically:

- Discover the verified Entra ID tenant domain.
- Generate unique, cryptographically random temporary passwords.
- Create five additional test users.
- Enforce password changes at first sign-in.
- Report successful and failed provisioning attempts.

### Verification

![Automated Bulk User Provisioning](./05-automated-bulk-user-provisioning.webp)

### Bulk User Verification

Verified that all five newly provisioned users
were successfully created in Microsoft Entra ID.

![Bulk User Verification](./06-bulk-user-verification.webp)

## 6. Final Verification

```powershell
$rawMembers = az ad group member list --group "Cloud-Operations" --output json

$members = ($rawMembers -join "`n") | ConvertFrom-Json

@($members | Where-Object { $null -ne $_ }).Count
```

Recorded result:

```text
5
```

## 7. Security and Resource Lifecycle

- Configured mandatory password changes at first sign-in.
- Sanitized published screenshots to protect credentials and tenant information.
- Retained selected test identities for subsequent Azure identity and access management labs.
- Full directory cleanup has not been performed. Shared lab identities must be reviewed before deletion.

## Skills Demonstrated

- Identity and access management (IAM)
- Microsoft Entra ID administration
- PowerShell automation
- Azure CLI administration
- Bulk user and group management
- Authentication troubleshooting
- Directory membership verification
- Security-conscious technical documentation

## References

- [Azure CLI User Management](https://learn.microsoft.com/en-us/cli/azure/ad/user)
- [Azure CLI Group Management](https://learn.microsoft.com/en-us/cli/azure/ad/group)
- [Azure CLI Group Membership](https://learn.microsoft.com/en-us/cli/azure/ad/group/member)
- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/)
