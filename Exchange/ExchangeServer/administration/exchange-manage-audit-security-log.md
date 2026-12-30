---
title: Exchange Server operations fail after implementing a security hardening change to domain controllers
description: Resolve "SeSecurityPrivilege" errors by restoring the Exchange Servers group's auditing rights on domain controllers in multi-domain forests.
author: cloud-writer
ms.author: meerak
ms.reviewer: 
manager: dcscontentpm
audience: admin
ms.custom: 
  - sap:Administrative Tasks
  - Exchange Server
  - CSSTroubleshoot
applies to:
  - Exchange Server Subscription Edition
  - Exchange Server 2019
  - Exchange Server 2016
ms.date: 12/29/2026
ms.topic: troubleshooting-problem-resolution
---

# Exchange Server operations fail after implementing a security hardening change to domain controllers

## Symptoms

In an on-premises Exchange Server organization, you might experience one or more of the following issues:

- Exchange services don't start.

- Administrators can't connect to the Exchange Control Panel.

- Exchange setup fails with the SetConfigDC error.

The issue typically starts after a security hardening change is made to the domain controllers.

## Cause

Exchange servers need to read and modify the auditing portion of security descriptors on Active Directory objects. To do so, the *Manage auditing and security log* (SeSecurityPrivilege) Windows user right must be granted to the Exchange Servers universal security group on the domain controllers.

The issues in the Symptoms section occur when the user right assignment is lost. This loss is most commonly caused in the following scenarios:

- The Default Domain Controllers Policy is edited or reset (for example, by dcgpofix) and the Exchange Servers entry is removed from the setting.

- Another GPO linked to the Domain Controllers OU with higher precedence (for example, a security baseline GPO) also defines a *Manage auditing and security log* Windows user right and assigns it only to the Administrators security group. User rights assignment settings are not merged between GPOs. Instead, the winning GPO's settings replace the others.

- The Exchange server computer account is not a direct or nested member of the Exchange Servers group.

> [!NOTE]
> *Manage auditing and security log* is a Windows user right on the domain controllers. It is unrelated to Exchange administrator audit logging or mailbox audit logging.

## Resolution

Perform the following checks in order. Run all commands from an elevated PowerShell session, signed in as a Domain Admin or equivalent, on a computer that has the Active Directory and Group Policy Management RSAT modules installed. You can also run the commands on a domain controller.

### Step 1: Confirm that the Exchange server is a member of the Exchange Servers group.

```
Import-Module ActiveDirectory
```

### In a multi-domain forest, the Exchange Servers group lives in the forest root domain.

```
$rootDomain = (Get-ADForest).RootDomain
$exGroup = Get-ADGroup -Identity "Exchange Servers" -Server $rootDomain
$exGroup | Select-Object Name, DistinguishedName, SID
```

### List all Exchange server computer accounts in the group (including nested membership).

```
Get-ADGroupMember -Identity $exGroup -Server $rootDomain -Recursive | Where-Object objectClass -eq 'computer' | Select-Object Name, DistinguishedName
```

Make sure every Exchange server appears in the output, and make a note of the group SID for Step 2.

If a server is missing, add it (or the appropriate Exchange Install Domain Servers group) back to the group. Then restart the Exchange server, or run klist -li 0x3e7 purge on it, so the computer account picks up the new group membership.

### Step 2: Check whether the Exchange Servers group has SeSecurityPrivilege on every domain controller.

The following script exports the effective (merged) user-rights policy on each domain controller and reports whether the Exchange Servers SID is present in SeSecurityPrivilege. PowerShell remoting (WinRM) must be enabled on the domain controllers.

```
Import-Module ActiveDirectory
$rootDomain = (Get-ADForest).RootDomain
$exSid = (Get-ADGroup -Identity "Exchange Servers" -Server $rootDomain).SID.Value
$results = foreach ($dc in (Get-ADDomainController -Filter *).HostName) {

 Invoke-Command -ComputerName $dc -ArgumentList $exSid -ScriptBlock {

 param($sid)

 $inf = Join-Path $env:TEMP "UserRights_$([guid]::NewGuid()).inf"

 secedit /export /mergedpolicy /cfg $inf /areas USER_RIGHTS | Out-Null

 $line = (Select-String -Path $inf -Pattern '^SeSecurityPrivilege\s*=' |

 Select-Object -First 1).Line

 Remove-Item $inf -Force -ErrorAction SilentlyContinue

 [pscustomobject]@{

 DomainController = $env:COMPUTERNAME

 ExchangeServersGranted = [bool]($line -and ($line -match [regex]::Escape("*$sid") -or $line -match 'Exchange Servers'))

 SeSecurityPrivilege = $line

 }

 }

}

$results | Select-Object DomainController, ExchangeServersGranted, SeSecurityPrivilege |

 Format-Table -AutoSize -Wrap
```

Expected (healthy) output, where every domain controller shows True:

|DomainController| ExchangeServersGranted| SeSecurityPrivilege|
|----------------| ----------------------| -------------------|
|DC01| True| SeSecurityPrivilege = *S-1-5-32-544,*S-1-5-21-...-1118 |
|DC02| True| SeSecurityPrivilege = *S-1-5-32-544,*S-1-5-21-...-1118 |

S-1-5-32-544 is the built-in Administrators group. If any domain controller shows False, the right is missing; continue to Step 3.

Manual check on a single domain controller: If remoting isn't available, run the following locally on each domain controller from an elevated Command Prompt, and confirm that the Exchange Servers SID from Step 1 appears on the line:

```
secedit /export /mergedpolicy /cfg %TEMP%\UserRights.inf /areas USER_RIGHTS

findstr /i "SeSecurityPrivilege" %TEMP%\UserRights.inf
```

To translate a SID in the output to a name:

```
(New-Object System.Security.Principal.SecurityIdentifier("S-1-5-21-...-1118")).Translate([System.Security.Principal.NTAccount]).Value
```

### Step 3: Identify the GPO that controls the setting

Check what the Default Domain Controllers Policy grants:

```
Import-Module GroupPolicy
[xml]$report = Get-GPOReport -Name "Default Domain Controllers Policy" -ReportType Xml
$report.GPO.Computer.ExtensionData.Extension.UserRightsAssignment |
 Where-Object { $_.Name -eq 'SeSecurityPrivilege' } |

 ForEach-Object { $_.Member } |

 Select-Object @{n='Name';e={$_.Name.'#text'}}, @{n='SID';e={$_.SID.'#text'}}
```

Then find which GPO wins for this setting on a domain controller:

```
gpresult /scope computer /h %TEMP%\DC_GPResult.html
```

Open DC_GPResult.html, expand **Computer Details** > **Settings** > **Policies** > **Windows Settings** > **Security Settings** > **Local Policies/User Rights Assignment**, and note the Winning GPO for *Manage auditing and security log*.

| Winning GPO | Exchange Servers listed? | Action |
|---|---|---|
| Default Domain Controllers Policy | No | Use Method 1 or Method 2. |
| Another GPO (for example, a security baseline) | No | Use Method 2 on that GPO. Re-running Exchange Setup won't help, because the other GPO overrides the Default Domain Controllers Policy. |
| Any | Yes | The right is in place; check Step 1 membership and token refresh instead. |

### Step 4: Grant the right to the Exchange Servers group

#### Method 1: Re-run Active Directory preparation

Use this method when the Default Domain Controllers Policy is the winning GPO. Re-running domain preparation reapplies the Exchange changes to that policy. Run it from the Exchange installation media of the currently installed Exchange version and CU, as a member of Enterprise Admins and Schema Admins (for /PrepareAD) or Domain Admins (for /PrepareDomain):

:: Exchange Server SE / Exchange 2019 CU11 or later / Exchange 2016 CU22 or later

Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /PrepareAD

:: Or, for a specific (child) domain only

Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /PrepareDomain:child.contoso.com

For earlier CUs, use /IAcceptExchangeServerLicenseTerms instead.

#### Method 2: Add the group manually by using Group Policy Management

1. Open Group Policy Management (gpmc.msc).

2. Right-click the winning GPO identified in Step 3 (for example, Default Domain Controllers Policy), and select **Edit**.

3. Go to **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Local Policies** > **User Rights Assignment**.

4. Double-click **Manage auditing and security log**.

5. Select **Add User or Group**, enter \Exchange Servers (for example, CONTOSO\Exchange Servers), and select **OK**.

6. Keep the existing entries (at minimum Administrators). The resulting list should contain at least Administrators and Exchange Servers.

7. Select **OK** and close the editor.

> [!IMPORTANT]
> - Don't fix this through the local security policy (secpol.msc) on a domain controller. The domain GPO overwrites local user-rights assignments at the next policy refresh.
>
> - Don't use secedit /configure or ntrights scripts that write a new value for SeSecurityPrivilege. A User Rights Assignment entry is a complete list, so a wrong value can silently remove existing principals.
>
> - If your security team enforces a baseline (CIS, STIG or Microsoft Security Baseline), add Exchange Servers to the baseline GPO and document it as an approved exception. The CIS domain controller benchmark expects Administrators and, when Exchange is present, Exchange Servers for this setting.

### Step 5: Apply the policy

Allow Active Directory and SYSVOL replication to complete, then refresh the policy on each domain controller:

On each domain controller

gpupdate /target:computer /force

Or, remotely for all domain controllers

Get-ADDomainController -Filter * | ForEach-Object { Invoke-GPUpdate -Computer $_.HostName -Target Computer -Force }

### Step 6: Verify the fix

1. Rerun the script in Step 2. Every domain controller must report ExchangeServersGranted = True.

2. Restart the Microsoft Exchange Active Directory Topology service (MSExchangeADTopology) on each Exchange server, or restart the Exchange servers during a maintenance window, so Exchange reconnects to the domain controllers with a fresh token.

3. Retry the failed operation, for example rerun Enable-Mailbox, or resume or rerun the CU or Security Update setup.

## More information

SeSecurityPrivilege (Manage auditing and security log) allows a principal to specify object-access auditing options and to view and clear the Security event log. Because it is a sensitive privilege, grant it on domain controllers only to Administrators and Exchange Servers, and don't add other groups.

In a multi-domain forest, verify the setting in every domain that contains domain controllers used by Exchange, because each domain has its own Default Domain Controllers Policy.
