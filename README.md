# IAM / SailPoint IdentityIQ Lab Runbook & Ticket Playbook

**Simulated Enterprise Environment (Mockoon REST APIs + PowerShell Automation)**  
**Author:** Mohammed Azharuddin | [LinkedIn](https://www.linkedin.com/in/mohammed-azharuddin-65b77b253)

---

## Mock Environment Architecture

This runbook simulates enterprise Identity Governance and Administration (IGA) operations using **PowerShell** against locally hosted **Mockoon REST APIs**, mirroring how a **SailPoint IdentityIQ Web Services Connector** interacts with downstream SaaS applications:

* **Corporate Email API:** `http://localhost:3001/email/users` *(Data Bucket: `email_users` JSON array)*
* **Zoom Comms API:** `http://localhost:3002/zoom/users` & `http://localhost:3002/zoom/audit` *(Data Bucket: `zoom_users` JSON array)*
* **SailPoint IIQ Web Services Connector Mapping:**
  * `GET` = Account Aggregation & Reconciliation
  * `POST` = Create Account (Joiner / Birthright Provisioning)
  * `PUT` = Update / Modify Account (Mover / Soft-Disable)
  * `DELETE` = Revoke / Hard-Delete Account (Leaver / License Reclamation)

---

## Playbook Tickets & PowerShell Automation

### Ticket #IAM-1042: New Hire Onboarding (Joiner Lifecycle Event)
**Objective:** Provision a Corporate Email account and a Zoom Licensed account for new hire Kyle Reese (`ID: 103`), then run an Account Aggregation check (`GET`).

```powershell
# 1. Provision Zoom Licensed Account (POST)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Post -ContentType "application/json" `
  -Body '{"id": "103", "email": "kyle.reese@cyberdyne.local", "first_name": "Kyle", "last_name": "Reese", "department": "IT Infrastructure", "license_type": "Licensed", "status": "active"}'

# 2. Provision Corporate Email Account (POST)
Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Post -ContentType "application/json" `
  -Body '{"id": "103", "name": "Kyle Reese", "email": "kyle.reese@cyberdyne.local", "status": "active"}'

# 3. Verify Provisioning via Account Aggregation (GET)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Get
Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Get
```

---

### Ticket #IAM-1043: Department Transfer & Entitlement Upgrade (Mover Lifecycle Event)
**Objective:** Update Marcus Wright (`ID: 102`) from Engineering (`Basic`) to Sales (`Licensed`) without creating duplicate records.

```powershell
# 1. Update Department & Upgrade Entitlement (PUT)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/102" -Method Put -ContentType "application/json" `
  -Body '{"id": "102", "email": "marcus.wright@cyberdyne.local", "first_name": "Marcus", "last_name": "Wright", "department": "Sales", "license_type": "Licensed", "status": "active"}'

# 2. Verify Update (GET)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Get
```

---

### Ticket #IAM-1044: Immediate Offboarding / Termination (Leaver Lifecycle Event)
**Objective:** Hard-delete Kyle Reese (`ID: 103`) from Zoom to reclaim a paid license seat, and soft-disable his Email account (`status: "disabled"`) for compliance retention.

```powershell
# 1. Hard-Delete from Zoom to Reclaim License (DELETE)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/103" -Method Delete

# 2. Soft-Disable Corporate Email for Compliance Retention (PUT)
Invoke-RestMethod -Uri "http://localhost:3001/email/users/103" -Method Put -ContentType "application/json" `
  -Body '{"id": "103", "name": "Kyle Reese", "email": "kyle.reese@cyberdyne.local", "status": "disabled"}'

# 3. Audit Verification Across Both Apps (GET)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Get
Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Get
```

---

### Ticket #INC-2089: Broken SailPoint Connector Troubleshooting (`HTTP 401 Unauthorized`)
**Objective:** Reproduce a `401 Unauthorized` failure on `/zoom/audit` when missing a Bearer Token, then restore connectivity by passing the `Authorization` header.

```powershell
# 1. Reproduce Connector Failure (Throws 401 Unauthorized)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/audit" -Method Get

# 2. Fix Connector Call with Bearer Token Header
$headers = @{ "Authorization" = "Bearer cyberdyne-secret-999" }
Invoke-RestMethod -Uri "http://localhost:3002/zoom/audit" -Method Get -Headers $headers
```

---

### Ticket #IAM-1050: Bulk HR CSV New-Hire Onboarding (PowerShell Foreach Loop)
**Objective:** Simulate a Workday HR flat-file export (`newhires.csv`) and loop through each row to provision Zoom and Corporate Email automatically.

```powershell
# 1. Generate Simulated HR CSV Feed
New-Item -ItemType Directory -Force -Path "C:\Temp" | Out-Null
@"
id,first_name,last_name,email,department,license_type
104,John,Connor,john.connor@cyberdyne.local,Executive Leadership,Licensed
105,Kate,Brewster,kate.brewster@cyberdyne.local,Medical Operations,Basic
106,Miles,Dyson,miles.dyson@cyberdyne.local,AI Research,Licensed
"@ | Set-Content -Path "C:\Temp\newhires.csv"

# 2. Run Automated Provisioning Loop
$newHires = Import-Csv "C:\Temp\newhires.csv"
foreach ($user in $newHires) {
    $zoomBody = @{
        id = $user.id; email = $user.email; first_name = $user.first_name
        last_name = $user.last_name; department = $user.department
        license_type = $user.license_type; status = "active"
    } | ConvertTo-Json
    Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Post -ContentType "application/json" -Body $zoomBody | Out-Null

    $emailBody = @{
        id = $user.id; name = "$($user.first_name) $($user.last_name)"
        email = $user.email; status = "active"
    } | ConvertTo-Json
    Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Post -ContentType "application/json" -Body $emailBody | Out-Null
}
```

---

### Ticket #GOV-3012: Cross-App Access Certification & Auto-Remediation Audit
**Objective:** Detect users missing birthright Email accounts and flag unauthorized Licensed Zoom seats outside approved departments, then auto-remediate.

```powershell
$zoomUsers = Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Get
$emailUsers = Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Get
$approvedLicensedDepts = @("Executive Leadership", "Sales", "Security Operations")

foreach ($zUser in $zoomUsers) {
    # Auto-provision missing birthright Email accounts
    $hasEmail = $emailUsers | Where-Object { $_.email -eq $zUser.email }
    if (-not $hasEmail) {
        $emailBody = @{ id = $zUser.id; name = "$($zUser.first_name) $($zUser.last_name)"; email = $zUser.email; status = "active" } | ConvertTo-Json
        Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Post -ContentType "application/json" -Body $emailBody | Out-Null
    }

    # Revoke unauthorized Paid License (Downgrade to Basic)
    if ($zUser.license_type -eq "Licensed" -and ($approvedLicensedDepts -notcontains $zUser.department)) {
        $downgradeBody = @{
            id = $zUser.id; email = $zUser.email; first_name = $zUser.first_name; last_name = $zUser.last_name
            department = $zUser.department; license_type = "Basic"; status = $zUser.status
        } | ConvertTo-Json
        Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/$($zUser.id)" -Method Put -ContentType "application/json" -Body $downgradeBody | Out-Null
    }
}
```

---

### Ticket #SEC-4015: Orphan Account Correlation & Auto-Purge
**Objective:** Compare Zoom accounts against the authoritative HR feed (`hr_master.csv`) and purge uncorrelated rogue accounts (e.g., Model T800 / ID 999).

```powershell
$hrUsers = Import-Csv "C:\Temp\hr_master.csv"
$zoomUsers = Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Get

foreach ($zUser in $zoomUsers) {
    $inHR = $hrUsers | Where-Object { $_.email -eq $zUser.email }
    if (-not $inHR) {
        Write-Host "[ORPHAN DETECTED] Purging $($zUser.email)..." -ForegroundColor Red
        Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/$($zUser.id)" -Method Delete | Out-Null
    }
}
```

---

### Ticket #IAM-1060: RBAC Business Role Birthright Provisioning Function
**Objective:** Translate a single HR Job Title (`Account Executive`, `Security Analyst`, or `Lab Technician`) into least-privilege target entitlements automatically.

```powershell
function Invoke-SailPointRBAC {
    param ([string]$Id, [string]$FirstName, [string]$LastName, [string]$Email, [string]$JobTitle)

    switch ($JobTitle) {
        "Account Executive" { $dept = "Sales"; $zoomLicense = "Licensed"; $emailStatus = "active" }
        "Security Analyst"  { $dept = "Security Operations"; $zoomLicense = "Licensed"; $emailStatus = "active" }
        "Lab Technician"    { $dept = "AI Research"; $zoomLicense = "Basic"; $emailStatus = "active" }
        Default { Write-Host "[ERROR] Unknown Job Title" -ForegroundColor Red; return }
    }

    $zoomBody = @{ id = $Id; email = $Email; first_name = $FirstName; last_name = $LastName; department = $dept; license_type = $zoomLicense; status = "active" } | ConvertTo-Json
    Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Post -ContentType "application/json" -Body $zoomBody | Out-Null

    $emailBody = @{ id = $Id; name = "$FirstName $LastName"; email = $Email; status = $emailStatus } | ConvertTo-Json
    Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Post -ContentType "application/json" -Body $emailBody | Out-Null
}

Invoke-SailPointRBAC -Id "107" -FirstName "Tarissa" -LastName "Dyson" -Email "tarissa.dyson@cyberdyne.local" -JobTitle "Account Executive"
```

---

### Ticket #GOV-5021: Separation of Duties (SoD) Policy Enforcement Engine
**Objective:** Intercept role-change requests and block toxic combinations (`Sales` + `Security Operations`) prior to target-system provisioning.

```powershell
function Request-SailPointRoleChange {
    param ([string]$UserId, [string]$RequestedDepartment)

    $currentUser = Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/$UserId" -Method Get

    if (($currentUser.department -eq "Sales" -and $RequestedDepartment -eq "Security Operations") -or
        ($currentUser.department -eq "Security Operations" -and $RequestedDepartment -eq "Sales")) {
        Write-Host "[SOD POLICY VIOLATION - BLOCKED] Toxic Combination Detected!" -ForegroundColor Red
        return
    }

    $updateBody = @{
        id = $currentUser.id; email = $currentUser.email; first_name = $currentUser.first_name
        last_name = $currentUser.last_name; department = $RequestedDepartment
        license_type = $currentUser.license_type; status = $currentUser.status
    } | ConvertTo-Json

    Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/$UserId" -Method Put -ContentType "application/json" -Body $updateBody | Out-Null
}

Request-SailPointRoleChange -UserId "102" -RequestedDepartment "Security Operations"
```

---

### Tickets #INC-6011, #REQ-6012 & #REQ-6013: Mixed ServiceNow Queue Triage
**Objective:** Clear a back-to-back mixed queue: Offboard Miles Dyson (`106`), upgrade Kate Brewster (`105`) to Licensed, and onboard Danny Dyson (`108`) with least privilege.

```powershell
# #INC-6011: Offboard Miles Dyson (106)
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/106" -Method Delete
Invoke-RestMethod -Uri "http://localhost:3001/email/users/106" -Method Put -ContentType "application/json" `
  -Body '{"id": "106", "name": "Miles Dyson", "email": "miles.dyson@cyberdyne.local", "status": "disabled"}'

# #REQ-6012: Upgrade Kate Brewster (105) to Licensed
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users/105" -Method Put -ContentType "application/json" `
  -Body '{"id": "105", "email": "kate.brewster@cyberdyne.local", "first_name": "Kate", "last_name": "Brewster", "department": "Security Operations", "license_type": "Licensed", "status": "active"}'

# #REQ-6013: Onboard Danny Dyson (108) with Least Privilege
Invoke-RestMethod -Uri "http://localhost:3002/zoom/users" -Method Post -ContentType "application/json" `
  -Body '{"id": "108", "email": "danny.dyson@cyberdyne.local", "first_name": "Danny", "last_name": "Dyson", "department": "AI Research", "license_type": "Basic", "status": "active"}'
Invoke-RestMethod -Uri "http://localhost:3001/email/users" -Method Post -ContentType "application/json" `
  -Body '{"id": "108", "name": "Danny Dyson", "email": "danny.dyson@cyberdyne.local", "status": "active"}'
```
