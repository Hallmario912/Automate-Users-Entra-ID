# Project 9 — Automated Entra ID Identity Provisioning

PowerShell automation for creating cloud-only Microsoft Entra ID users, creating the `Cloud-Operations` security group, and assigning direct membership. The lab ran from a Windows PowerShell prompt using Azure CLI (`az`) commands and JSON responses. After Microsoft Graph PowerShell sign-in failed, Azure CLI sign-in provided the working session.

| Lab checkpoint | Recorded result |
| --- | --- |
| Single-user and bulk provisioning | Completed in the lab |
| Sarah Johnson (`sjohnson`) | Password policy issue resolved during provisioning |
| `Cloud-Operations` membership rerun | Existing memberships were skipped |
| Final direct membership count | **5**, confirmed in the lab |
| Cleanup of the five lab users and the group | **Pending — not yet executed** |

The scripts below reconstruct the workflow from the available lab record. The tenant details, original script text, group mail nickname, and four other user identities are absent from that record. `Cloud-Operations` is the recorded display name. The script uses `Cloud-Operations` as the mail nickname for a new group and matches an existing group by exact display name and type.

```mermaid
flowchart LR
    A[JSON roster] --> B[PowerShell provisioning]
    B --> C[Azure CLI sign-in]
    C --> D[Microsoft Graph / Entra ID]
    D --> E[Cloud-only users]
    D --> F[Cloud-Operations security group]
    E --> G[Direct membership]
    F --> G
    G --> H[Verify five users]
```

## 1. Prerequisites and sign-in

- Open PowerShell in the folder where you will save the files below. Run `az version` to confirm Azure CLI is available. The scripts target the Azure public cloud.
- Use the lab tenant's directory ID and a verified domain for user principal names (UPNs). Use an account authorized to create users and manage the lab group. A subscription Owner role alone does not grant Entra directory permissions.
- Enter temporary passwords only at the masked prompt. Share them through your approved secure channel. Keep passwords, tokens, and device codes out of files, screenshots, and transcripts.

```powershell
$tenantId = [guid](Read-Host 'Lab directory tenant ID')
$domain = (Read-Host 'Verified lab domain').Trim()

az login --tenant $tenantId --allow-no-subscriptions --output none
if ($LASTEXITCODE -ne 0) { throw 'Azure CLI sign-in failed.' }

az account show --query '{tenant:tenantId,cloud:environmentName,account:user.name}' -o table
if ($LASTEXITCODE -ne 0) { throw 'Azure CLI context could not be verified.' }
```

Compare the displayed tenant with the directory ID you entered. The scripts repeat the tenant and cloud checks before accessing objects. The `--allow-no-subscriptions` option supports a directory-only lab.

## 2. Save the roster as `users.json`

Replace all four example aliases and display names with the original lab values when verifying the existing deployment. For a fresh lab, use your own unique test identities. The script requires five unique entries for bulk provisioning and verification. Use the same roster for both.

```json
[
  { "alias": "sjohnson", "displayName": "Sarah Johnson" },
  { "alias": "replace-2", "displayName": "Replace User 2" },
  { "alias": "replace-3", "displayName": "Replace User 3" },
  { "alias": "replace-4", "displayName": "Replace User 4" },
  { "alias": "replace-5", "displayName": "Replace User 5" }
]
```

## 3. Save as `Provision-Project9.ps1`

`Single` provisions one user and assigns group membership. `Bulk` processes the five-person roster. `Verify` reads the group and compares its direct member IDs against the roster. Azure CLI handles lookup and membership. User creation sends the password in an HTTPS request from PowerShell using the Azure CLI Graph session, so the password stays out of native command-line arguments. A temporary password is required only for a missing user. The new user must change it at first sign-in.

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)][guid]$TenantId,
    [Parameter(Mandatory)][ValidatePattern('^[A-Za-z0-9][A-Za-z0-9.-]*\.[A-Za-z0-9]{2,}$')]
    [string]$Domain,
    [Parameter(Mandatory)][ValidateSet('Single', 'Bulk', 'Verify')][string]$Mode,
    [string]$Alias,
    [string]$DisplayName,
    [string]$RosterPath = (Join-Path $PSScriptRoot 'users.json')
)

$ErrorActionPreference = 'Stop'
$groupName = 'Cloud-Operations'

function Invoke-AzJson {
    param([string[]]$Arguments)
    $output = & az @Arguments --only-show-errors --output json
    if ($LASTEXITCODE -ne 0) {
        throw "Azure CLI failed during $($Arguments[0..1] -join ' '). Review the error above."
    }
    if ($output) {
        $parsed = ($output -join "`n") | ConvertFrom-Json
        if ($null -ne $parsed) { $parsed }
    }
}

function Get-LabUser {
    param([string]$Upn)
    $users = @(Invoke-AzJson @('ad', 'user', 'list', '--filter', "userPrincipalName eq '$Upn'"))
    if ($users.Count -gt 1) { throw "Multiple users matched $Upn." }
    if ($users.Count -eq 1) { $users[0] }
}

function New-LabUser {
    param([string]$Upn, [string]$Name, [string]$Nickname)
    $token = Invoke-AzJson @('account', 'get-access-token', '--resource-type', 'ms-graph', '--tenant', "$TenantId")
    if (-not $token.accessToken) { throw 'Azure CLI returned no Graph access token.' }
    $password = Read-Host "Temporary password for $Upn" -AsSecureString
    if ($password.Length -eq 0) { throw 'Enter a nonempty temporary password.' }
    $buffer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($password)
    try {
        $body = @{
            accountEnabled = $true
            displayName = $Name
            mailNickname = $Nickname
            userPrincipalName = $Upn
            passwordProfile = @{
                forceChangePasswordNextSignIn = $true
                password = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($buffer)
            }
        } | ConvertTo-Json -Depth 4 -Compress
        Invoke-RestMethod -Uri 'https://graph.microsoft.com/v1.0/users' -Method Post `
            -Headers @{ Authorization = "Bearer $($token.accessToken)" } `
            -ContentType 'application/json; charset=utf-8' -Body $body
    }
    catch {
        $code = 'Unknown'
        if ($_.Exception.Response) { $code = [int]$_.Exception.Response.StatusCode }
        throw "Graph user creation failed for $Upn (HTTP $code). For HTTP 400, check the verified domain, account details, and tenant password policy. For HTTP 401 or 403, check sign-in and directory permissions."
    }
    finally {
        [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($buffer)
        $password.Dispose()
        Remove-Variable body, token -ErrorAction SilentlyContinue
    }
}

$null = Get-Command az -ErrorAction Stop
$context = Invoke-AzJson @('account', 'show')
if ($context.tenantId -ne "$TenantId" -or $context.environmentName -ne 'AzureCloud') {
    throw 'The active Azure CLI context must match the lab tenant in AzureCloud.'
}

if ($Mode -eq 'Single') {
    $roster = @([pscustomobject]@{ alias = $Alias; displayName = $DisplayName })
} else {
    $parsedRoster = Get-Content -LiteralPath $RosterPath -Raw | ConvertFrom-Json
    $roster = @($parsedRoster | Where-Object { $null -ne $_ })
    if ($roster.Count -ne 5) { throw 'The roster must contain exactly five users.' }
}

$aliases = @()
foreach ($entry in $roster) {
    if ($entry.alias -notmatch '^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$' -or
        $entry.alias -match '^replace-' -or [string]::IsNullOrWhiteSpace($entry.displayName)) {
        throw 'Provide a valid alias and display name for every user and replace the example rows.'
    }
    if ($aliases -contains $entry.alias) { throw "Duplicate alias: $($entry.alias)" }
    $aliases += $entry.alias
}

$groups = @(Invoke-AzJson @('ad', 'group', 'list', '--filter', "displayName eq '$groupName'"))
if ($groups.Count -gt 1) { throw "Multiple groups named $groupName. Resolve the ambiguity first." }
if ($groups.Count -eq 1) {
    $group = $groups[0]
    Write-Host "Group exists: $groupName"
} elseif ($Mode -eq 'Verify') {
    throw "Group not found: $groupName"
} else {
    $group = Invoke-AzJson @('ad', 'group', 'create', '--display-name', $groupName,
        '--mail-nickname', $groupName)
    Write-Host "Created group: $groupName"
}
if (-not $group.id) { throw 'The group operation returned no object ID.' }
$group = Invoke-AzJson @('rest', '--method', 'get', '--url',
    "https://graph.microsoft.com/v1.0/groups/$($group.id)?`$select=id,securityEnabled,mailEnabled,groupTypes,isAssignableToRole")
if ($group.securityEnabled -ne $true -or $group.mailEnabled -ne $false -or
    @($group.groupTypes | Where-Object { $_ }).Count -gt 0 -or $group.isAssignableToRole -eq $true) {
    throw "Expected a non-mail-enabled, assigned security group: $groupName"
}

$failures = @()
$expectedIds = @()
foreach ($entry in $roster) {
    $upn = "$($entry.alias)@$Domain"
    try {
        $user = Get-LabUser $upn
        if ($Mode -eq 'Verify') {
            if (-not $user.id) { throw 'User is missing.' }
            $expectedIds += $user.id
            continue
        }

        if ($user) {
            $details = Invoke-AzJson @('rest', '--method', 'get', '--url',
                "https://graph.microsoft.com/v1.0/users/$($user.id)?`$select=id,userType,onPremisesSyncEnabled")
            if ($details.userType -ne 'Member' -or $details.onPremisesSyncEnabled -eq $true) {
                throw 'Expected a cloud-only member user.'
            }
            Write-Host "User exists: $upn"
        } else {
            $user = New-LabUser -Upn $upn -Name $entry.displayName -Nickname $entry.alias
            Write-Host "Created user: $upn"
        }
        if (-not $user.id) { throw 'The user operation returned no object ID.' }

        $members = @(Invoke-AzJson @('ad', 'group', 'member', 'list', '--group', $group.id))
        if ($members.id -contains $user.id) {
            Write-Host "Already a member, skipping: $upn"
            continue
        }
        try {
            $null = Invoke-AzJson @('ad', 'group', 'member', 'add', '--group', $group.id,
                '--member-id', $user.id)
            Write-Host "Added to $($groupName): $upn"
        }
        catch {
            $members = @(Invoke-AzJson @('ad', 'group', 'member', 'list', '--group', $group.id))
            if ($members.id -notcontains $user.id) { throw }
            Write-Host "Membership already present, skipping: $upn"
        }
    }
    catch {
        $failures += $upn
        Write-Warning "$($upn): $($_.Exception.Message)"
    }
}

if ($failures.Count) { throw "Review the errors and retry: $($failures -join ', ')" }

if ($Mode -eq 'Verify') {
    $members = @(Invoke-AzJson @('ad', 'group', 'member', 'list', '--group', $group.id))
    Write-Host "Direct members in $($groupName): $($members.Count)"
    $members | Select-Object displayName, userPrincipalName, id | Format-Table -AutoSize
    $missing = @($expectedIds | Where-Object { $members.id -notcontains $_ })
    if ($members.Count -ne 5 -or $missing.Count) {
        throw 'Verification failed. The group must contain exactly the five roster users.'
    }
    Write-Host 'Verified all five roster users.'
}
```

Run the modes you need from the PowerShell session you signed in to. On the original deployment, recover the real roster and run `Verify` first. Use `Single` or `Bulk` when provisioning or repairing an authorized lab deployment.

```powershell
.\Provision-Project9.ps1 -TenantId $tenantId -Domain $domain -Mode Single `
    -Alias 'sjohnson' -DisplayName 'Sarah Johnson'

.\Provision-Project9.ps1 -TenantId $tenantId -Domain $domain -Mode Bulk
.\Provision-Project9.ps1 -TenantId $tenantId -Domain $domain -Mode Verify
```

The rerun preserves existing users and passwords, reuses the security group, and skips existing direct membership. If a user was created before a membership write failed, run the same mode again to finish the assignment. An add failure is accepted only when a fresh direct membership read confirms the account is already present. If newly created objects are temporarily unavailable to a lookup or membership operation, wait briefly and rerun. Run one provisioning session at a time for this lab.

## 4. Troubleshooting

### Microsoft Graph PowerShell authentication

The lab record confirms Graph PowerShell sign-in failed and that signing in with Azure CLI from the same PowerShell window worked. The exact Graph error is unavailable. `Connect-MgGraph` and `az login` establish separate sessions. Both access Microsoft Graph for these directory operations and remain subject to tenant policies and directory permissions.

If reproducing the original Graph PowerShell path, install the authentication module if `Connect-MgGraph` is missing. Then inspect the signed-in account, tenant, authentication type, and delegated scopes.

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
Connect-MgGraph -TenantId "$tenantId" -ContextScope Process `
    -Scopes 'User.ReadWrite.All', 'Group.ReadWrite.All'
Get-MgContext | Select-Object Account, TenantId, AuthType, Scopes
```

- For a stale or incorrect Graph PowerShell session, run `Disconnect-MgGraph` and reconnect to the intended tenant. If browser sign-in cannot open and the tenant permits device code flow, use `Connect-MgGraph -UseDeviceCode` with the same tenant and scopes.
- For an expired Azure CLI session or wrong tenant, repeat `az login --tenant $tenantId --allow-no-subscriptions`. If a browser cannot open and policy permits it, add `--use-device-code`. Complete MFA when prompted.
- If sign-in succeeds but a directory operation returns `403` or `Authorization_RequestDenied`, check admin consent where required, the signed-in identity's Entra role, and any group ownership requirements. Subscription access and directory access are separate.

### Sarah Johnson (`sjohnson`) password recovery

Sarah's initial password was rejected by tenant policy during provisioning. The recovery was to use a compliant temporary password. The original and replacement values are omitted.

```powershell
$sarahUpn = "sjohnson@$domain"
az ad user list --filter "userPrincipalName eq '$sarahUpn'" `
    --query '[].{name:displayName,upn:userPrincipalName,id:id}' --output table
if ($LASTEXITCODE -ne 0) { throw 'Sarah lookup failed. Check sign-in and tenant first.' }
```

- If the lookup succeeds and returns no user, rerun `Single` for `sjohnson`. At the prompt, enter a new unique temporary password that meets the tenant's length, character, and banned-password rules. Avoid Sarah's name and alias in the password.
- If Sarah's account exists and her password needs recovery, open **Microsoft Entra admin center → Entra ID → Users → All users**. Select the exact Sarah UPN and choose **Reset password** using an authorized directory role. Deliver the temporary credential through the approved secure channel and have Sarah change it at her next sign-in.
- Rerun `Single` to reconcile Sarah's direct group membership, then run `Verify` with the full roster. An ordinary provisioning rerun leaves her existing password intact.

### Duplicate membership

The lab rerun reported that the users were already members and skipped them. The script checks direct membership by Entra object ID before adding a member. If a duplicate attempt already happened, use a fresh membership read to confirm the object ID is present. If the ID is absent, resolve the reported error and retry the assignment.

### PowerShell count workaround and recorded result

The Windows Azure CLI wrapper returned `-o was unexpected at this time.` for the `--query "length(@)"` command. Counting the parsed JSON in PowerShell worked from the same prompt. Use the group object ID if display names are ambiguous. Run the script's `Verify` mode to confirm the identities as well as the count.

```powershell
$rawMembers = az ad group member list --group 'Cloud-Operations' --output json
if ($LASTEXITCODE -ne 0) { throw 'Could not list Cloud-Operations members.' }
$members = ($rawMembers -join "`n") | ConvertFrom-Json
@($members | Where-Object { $null -ne $_ }).Count
```

Recorded result confirmed by the lab operator:

```text
5
```

## 5. Evidence to attach

- `[Screenshot]` Successful single and bulk provisioning, with credential prompts excluded.
- `[Screenshot]` `Cloud-Operations` membership list and the PowerShell count of five.
- `[Screenshot]` Rerun output showing existing memberships were skipped.

## 6. Cleanup — pending, not yet executed

The lab record ends before deletion. The script below previews by default and deletes only when explicitly invoked with `-Execute`. Deleting user objects affects their access across the tenant. Use the five original lab user object IDs and the original group object ID from your lab evidence or the Entra portal. Confirm each target is dedicated to this lab. The provisioning script may have reused objects, so presence in the group alone is insufficient to establish that an object should be deleted.

Save as `Remove-Project9.ps1`.

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)][guid]$TenantId,
    [Parameter(Mandatory)][guid]$GroupId,
    [Parameter(Mandatory)][guid[]]$UserIds,
    [switch]$Execute
)

$ErrorActionPreference = 'Stop'

function Invoke-AzJson {
    param([string[]]$Arguments)
    $output = & az @Arguments --only-show-errors --output json
    if ($LASTEXITCODE -ne 0) { throw "Azure CLI failed: $($Arguments[0..2] -join ' ')" }
    if ($output) {
        $parsed = ($output -join "`n") | ConvertFrom-Json
        if ($null -ne $parsed) { $parsed }
    }
}

if ($UserIds.Count -ne 5 -or @($UserIds | Select-Object -Unique).Count -ne 5 -or
    $UserIds -contains [guid]::Empty -or $GroupId -eq [guid]::Empty -or $UserIds -contains $GroupId) {
    throw 'Supply five distinct lab user object IDs and one separate group object ID.'
}

$context = Invoke-AzJson @('account', 'show')
if ($context.tenantId -ne "$TenantId" -or $context.environmentName -ne 'AzureCloud') {
    throw 'The active Azure CLI context must match the lab tenant in AzureCloud.'
}

$groups = @(Invoke-AzJson @('ad', 'group', 'list', '--filter', "id eq '$GroupId'"))
$group = $null
if ($groups.Count -gt 1) { throw 'Unexpected group lookup result.' }
if ($groups.Count -eq 1) {
    $group = Invoke-AzJson @('rest', '--method', 'get', '--url',
        "https://graph.microsoft.com/v1.0/groups/$($GroupId)?`$select=id,displayName,securityEnabled,mailEnabled,groupTypes,isAssignableToRole")
    if ($group.id -ne "$GroupId" -or $group.displayName -ne 'Cloud-Operations' -or
        $group.securityEnabled -ne $true -or $group.mailEnabled -ne $false -or
        @($group.groupTypes | Where-Object { $_ }).Count -gt 0 -or $group.isAssignableToRole -eq $true) {
        throw 'The group ID does not match the expected lab security group.'
    }
    $members = @(Invoke-AzJson @('ad', 'group', 'member', 'list', '--group', "$GroupId"))
    $unexpected = @($members | Where-Object { $UserIds -notcontains [guid]$_.id })
    if ($unexpected.Count) { throw 'The group contains members outside the five approved IDs.' }
    Write-Host "Group target: $($group.displayName) [$GroupId]"
} else {
    Write-Host "Group absent, skipping: $GroupId"
}

$targets = @()
foreach ($id in $UserIds) {
    $users = @(Invoke-AzJson @('ad', 'user', 'list', '--filter', "id eq '$id'"))
    if ($users.Count -gt 1) { throw "Unexpected user lookup result for $id." }
    if ($users.Count -eq 0) {
        Write-Host "User absent, skipping: $id"
        continue
    }
    $user = Invoke-AzJson @('rest', '--method', 'get', '--url',
        "https://graph.microsoft.com/v1.0/users/$($id)?`$select=id,userPrincipalName,userType,onPremisesSyncEnabled")
    if ($user.id -ne "$id" -or $user.userType -ne 'Member' -or $user.onPremisesSyncEnabled -eq $true) {
        throw "Expected a cloud-only member user for $id."
    }
    $targets += $user
    Write-Host "User target: $($user.userPrincipalName) [$id]"
}

if (-not $Execute) {
    Write-Host 'Preview complete. No objects deleted.'
    return
}
if ((Read-Host 'Type DELETE PROJECT 9 to delete the listed objects') -cne 'DELETE PROJECT 9') {
    throw 'Cleanup cancelled.'
}

foreach ($user in $targets) {
    & az ad user delete --id $user.id --only-show-errors --output none
    if ($LASTEXITCODE -ne 0) { throw "Could not delete $($user.userPrincipalName)." }
    Write-Host "Deleted user: $($user.userPrincipalName)"
}

if ($group) {
    & az ad group delete --group "$GroupId" --only-show-errors --output none
    if ($LASTEXITCODE -ne 0) { throw 'Could not delete Cloud-Operations.' }
    Write-Host 'Deleted group: Cloud-Operations'
}
```

```powershell
# Preview the six IDs before considering deletion.
$groupId = [guid](Read-Host 'Original Cloud-Operations group object ID')
$userIds = @(1..5 | ForEach-Object { [guid](Read-Host "Lab user $_ object ID") })
.\Remove-Project9.ps1 -TenantId $tenantId -GroupId $groupId -UserIds $userIds

# Pending. Run only after reviewing and approving the preview.
# .\Remove-Project9.ps1 -TenantId $tenantId -GroupId $groupId -UserIds $userIds -Execute

# After authorized cleanup, rerun preview to confirm each object is absent.
# .\Remove-Project9.ps1 -TenantId $tenantId -GroupId $groupId -UserIds $userIds
```

If a delete fails partway through, review the error, then preview the same IDs again. The script skips objects that are already absent from the active directory.

## Skills demonstrated

- Microsoft Entra ID user and security group administration, Azure CLI, PowerShell, JSON, and Microsoft Graph authentication troubleshooting.
- Idempotent provisioning, password policy recovery, duplicate membership handling, and verification by object ID.

### Resume bullets

- Automated provisioning of five Microsoft Entra ID lab users and their direct assignment to a security group using PowerShell and Azure CLI.
- Added repeatable membership checks and resolved directory authentication and password policy issues. Verified a final direct membership count of five.

## Microsoft Learn references

- [Interactive Azure CLI sign-in](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli-interactively)
- [Microsoft Graph PowerShell authentication](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/connect-mggraph)
- [Microsoft Graph create user](https://learn.microsoft.com/en-us/graph/api/user-post-users)
- [Azure CLI user commands](https://learn.microsoft.com/en-us/cli/azure/ad/user)
- [Azure CLI group commands](https://learn.microsoft.com/en-us/cli/azure/ad/group)
- [Azure CLI group membership commands](https://learn.microsoft.com/en-us/cli/azure/ad/group/member)
- [Microsoft Entra password policy](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-policy)
- [Reset a user's password in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/users-reset-password-azure-portal)
