---
title: Azure Instance Metadata Service certificate chain issues
description: Troubleshoot and resolve Azure Instance Metadata Service certificate chain issues on Windows VMs, from missing intermediates to OCSP rotation. Run the tool now.
ms.service: azure-virtual-machines
ms.topic: troubleshooting
manager: dcscontentpm
ms.date: 12/18/2026
author: kaushika-msft
ms.author: kaushika
ms.custom: sap:Cannot create a VM, H1Hack27Feb2017
ms.reviewer: macla, scotro, glimoli, jugross, azurevmcptcic 
ai-usage: ai-assisted
---
# Azure Instance Metadata Service certificate chain issues

**Applies to:** :heavy_check_mark: Windows VMs

## Summary

Use this article to resolve Azure Instance Metadata Service (IMDS) certificate chain issues when a Windows Azure VM can reach the IMDS endpoint but can't verify the signing chain for attested data. If the VM can't reach IMDS at all, start with [IMDS connectivity troubleshooting](windows-vm-imds-connection.md).

These problems can cause:

- An [activation watermark](./activation-watermark-appears.md) on Windows Server 2022 or 2025 Azure Edition.
- Extended Security Updates (ESU) installation failures.
- Application errors when reading IMDS attested data.

> [!TIP]
> Run the current verification script in diagnostic mode first. A passing chain check doesn't rule out an application-specific trust or certificate pinning issue. AutoFix doesn't update application pins.

## IMDS certificate chain architecture

IMDS attestation uses a four-level certificate chain. This example shows the Rivest-Shamir-Adleman (RSA) chain:

```
DigiCert Global Root G2 (Root CA)
  +-- Microsoft TLS RSA Root G2 (cross-signed intermediate)
        +-- Microsoft TLS G2 RSA CA OCSP xx (OCSP responder intermediate)
              +-- CN=metadata.azure.com (leaf certificate)
```

> [!IMPORTANT]
> Despite its name, `Microsoft TLS RSA Root G2` isn't a root certificate. It's a cross-signed intermediate issued by DigiCert Global Root G2.

> [!NOTE]
> IMDS rotates intermediates. An elliptic curve cryptography (ECC) chain uses DigiCert Global Root G3 and the cross-signed `Microsoft TLS ECC Root G2` intermediate. It also uses an ECC Online Certificate Status Protocol (OCSP) intermediate. Use the signing certificate's issuer to identify the family and variant.

## Symptom

You might see one or more of the following signs:

- An activation watermark appears on the Windows Server 2022/2025 Azure Edition desktop.
- ESU updates fail to install.
- Applications report IMDS authentication errors.
- The [verification tool](windows-vm-imds-tool.md) reports a chain validation failure.

For example, the verification script reports a failed chain check as follows:

```output
[FAIL] Certificate chain validation failed.
```

This result doesn't identify the root cause by itself. Use the per-certificate status and store inventory to distinguish a missing intermediate from an untrusted root or an explicit block.

## Cause

Certificate chain validation fails when one or more intermediate certificates are missing, blocked, or outdated. The four most common causes are:

- **Missing intermediates** – The OCSP responder or cross-signed intermediate isn't installed on the VM.
- **Firewall blocks certificate downloads** – Windows can retrieve missing intermediates through Authority Information Access (AIA). Blocking the issuer endpoint can prevent that retrieval.
- **Certificate in the Disallowed store** – Someone or a policy explicitly blocked a certificate. Chain validation fails even though the certificate file exists on the system.
- **OCSP rotation** – Azure periodically rotates OCSP intermediates. A previously cached intermediate might no longer match the one the IMDS endpoint uses.

## Diagnose IMDS certificate chain issues

### Prerequisites

- For local diagnostics, use an elevated PowerShell 5.1 or later session on the affected Azure VM.
- For remote diagnostics, use a VM with a working Azure VM Agent and an account authorized to invoke [Run Command](/azure/virtual-machines/windows/run-command).
- For AutoFix, verify that the expected root is already in `LocalMachine\Root` and that the VM can reach `www.microsoft.com` over HTTPS.

### Use the verification tool (recommended)

Download the latest [Windows IMDS validation script](https://github.com/Azure/azure-support-scripts/blob/master/RunCommand/Windows/Windows_IMDSValidation/Windows_IMDSValidation.ps1). Replace any previously downloaded copy. Start in diagnostic mode to determine whether repair is needed.

## [Azure portal](#tab/portal)

1. In the Azure portal, go to your VM.
1. Select **Operations** > **Run Command**.
1. Select **RunPowerShellScript**, paste the current script, and select **Run**.

## [Azure CLI](#tab/cli)

```azurecli
az vm run-command invoke \
    --resource-group <resource-group> \
    --name <vm-name> \
    --command-id RunPowerShellScript \
    --scripts @Windows_IMDSValidation.ps1
```

## [Azure PowerShell](#tab/powershell)

```azurepowershell
Invoke-AzVMRunCommand -ResourceGroupName <resource-group> `
    -VMName <vm-name> `
    -CommandId RunPowerShellScript `
    -ScriptPath .\Windows_IMDSValidation.ps1
```

---

To run locally from the folder where you saved the script, use `.\Windows_IMDSValidation.ps1`. Look for `[PASS] Certificate chain validated successfully.` If you see `[FAIL] Certificate chain validation failed.`, check the chain and store inventory before attempting repair.

### Manual PowerShell check

If you can't use the verification tool, run the following PowerShell script as an administrator:

```powershell
# Get the attested document from IMDS
$attestedDoc = Invoke-RestMethod -Headers @{"Metadata"="true"} -Method GET `
    -Uri http://169.254.169.254/metadata/attested/document?api-version=2018-10-01

# Decode the signature and build certificate chain
$signature = [System.Convert]::FromBase64String($attestedDoc.signature)
$cert = [System.Security.Cryptography.X509Certificates.X509Certificate2]($signature)
$chain = New-Object System.Security.Cryptography.X509Certificates.X509Chain

if (-not $chain.Build($cert)) {
    Write-Host "Certificate chain validation FAILED" -ForegroundColor Red
    # Walk each chain element to find the exact failure
    for ($i = 0; $i -lt $chain.ChainElements.Count; $i++) {
        $el = $chain.ChainElements[$i]
        $st = $el.ChainElementStatus
        if ($st.Count -eq 0) {
            Write-Host "[$i] OK   $($el.Certificate.Subject)" -ForegroundColor Green
        } else {
            Write-Host "[$i] FAIL $($el.Certificate.Subject)" -ForegroundColor Red
            foreach ($s in $st) {
                Write-Host "         $($s.Status): $($s.StatusInformation.Trim())" -ForegroundColor Yellow
            }
        }
    }
} else {
    Write-Host "Certificate chain validation PASSED" -ForegroundColor Green
    foreach ($el in $chain.ChainElements) {
        Write-Host "  $($el.Certificate.Subject)"
    }
}
```

## Common certificate chain scenarios and resolutions

### Scenario 1: Missing intermediate certificates

**Symptom:** The verification tool reports `[MISS]` for one or more intermediate certificates.

**Resolution:** Download the latest [Windows IMDS validation script](https://github.com/Azure/azure-support-scripts/blob/master/RunCommand/Windows/Windows_IMDSValidation/Windows_IMDSValidation.ps1). Run it in diagnostic mode first. If it identifies a supported chain that needs repair, run it with `-AutoFix` in an elevated PowerShell session.

AutoFix supports RSA OCSP variants `02`, `04`, `06`, `08`, `10`, `12`, `14`, and `16`, and ECC variants `02`, `04`, `06`, and `08`. It downloads only missing intermediates for the detected chain over HTTPS and checks their Secure Hash Algorithm (SHA) fingerprints (SHA-256). Before importing into `LocalMachine\CA`, it verifies the chain against the expected root already in `LocalMachine\Root`.

AutoFix doesn't install roots or override the Disallowed store. It doesn't import certificates if the variant isn't supported, a fingerprint differs, or the pre-installation chain check fails.

For manual repair, identify the required intermediates using the [Azure Certificate Authority Details](/azure/security/fundamentals/azure-ca-details?tabs=certificate-authority-chains). Download them over HTTPS and verify their SHA-256 fingerprints against an approved source. Before importing, verify the signing chain with the staged intermediates and the expected, already-trusted root. If any check fails, don't change the stores. Install verified intermediates in `LocalMachine\CA`, not the Trusted Root store, and rerun diagnostics.

To verify the repair, rerun diagnostics and look for `[PASS] Certificate chain validated successfully.` If the chain still fails, collect its exact status and follow the relevant scenario below.

### Scenario 2: Certificate in the Disallowed store

**Symptom:** The verification tool reports `[WARN] Certificate is in the DISALLOWED store!` for one or more certificates. Chain validation fails even though the certificate is installed.

**Cause:** Someone or a Group Policy explicitly blocked the certificate by adding it to the Disallowed store. Chain verification fails even if the certificate is also in the intermediate store.

**Resolution:** Contact the administrator responsible for certificate policy to review the block. Don't remove or bypass a Disallowed entry as an IMDS repair step. `-AutoFix` respects the block.

### Scenario 3: Clock skew causing validation failure

**Symptom:** Chain validation fails with `NotTimeValid` status. Certificates appear expired or not yet valid, even though they should be current.

**Cause:** The VM's system clock is significantly off from the actual time. Certificate validation checks `NotBefore` and `NotAfter` against the local clock. A clock drift greater than 5 minutes can cause validation failures.

**How to detect:**

```powershell
# Compare local time to a time server
w32tm /stripchart /computer:time.windows.com /dataonly /samples:1
```

If the offset is greater than 5 minutes, clock skew is likely the cause.

**Resolution:**

```powershell
# Force time sync
w32tm /resync /force
```

After syncing the clock, run the [verification tool](windows-vm-imds-tool.md) again.

### Scenario 4: Expired intermediate certificate

**Symptom:** An intermediate certificate is present in the correct store, but chain validation still fails. The verification tool shows the certificate with a past expiration date.

**How to detect:**

```powershell
# Check expiry of all certs in the CA store
Get-ChildItem Cert:\LocalMachine\CA | Where-Object {
    $_.Subject -match "Microsoft TLS" -and $_.NotAfter -lt (Get-Date)
} | Format-Table Subject, NotAfter, Thumbprint
```

**Resolution:** Check the system clock and identify the current intermediate. `-AutoFix` doesn't automatically replace an expired certificate. If you need a replacement, use the verification steps in [Scenario 1](#scenario-1-missing-intermediate-certificates).

### Scenario 5: TLS 1.2 disabled (older VMs)

**Symptom:** The verification tool reports AIA HTTPS endpoints as blocked, but HTTP endpoints work. Certificate downloads from `https://www.microsoft.com/pkiops/certs/` fail silently.

**Cause:** On older VMs, configuration or policy might disable Transport Layer Security (TLS) 1.2. Certificate downloads over HTTPS require TLS 1.2 or later.

**How to detect:**

```powershell
# Check current TLS protocol
[Net.ServicePointManager]::SecurityProtocol

# Check registry
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Client' -ErrorAction SilentlyContinue
```

An absent registry key can mean that the OS default applies. The PowerShell protocol setting alone doesn't establish whether the machine can negotiate TLS 1.2.

**Resolution:** Verify HTTPS access to `www.microsoft.com` from the account running the script. If policy disables TLS 1.2, work with the VM administrator to correct the approved configuration. Afterward, retry diagnostics and verify that the HTTPS check succeeds. Don't switch certificate downloads to HTTP.

### Scenario 6: Stale CryptoAPI cache after OCSP rotation

**Symptom:** Chain validation passes intermittently. The verification tool shows a different OCSP intermediate than expected, or shows `[MISS]` for the active OCSP intermediate despite the chain passing.

**Cause:** Windows CryptoAPI auto-downloads missing certificates via AIA and caches them in the `CurrentUser\CA` store (not `LocalMachine\CA`). After an OCSP rotation, the old cached intermediate might conflict with the new one.

**How to detect:**

```powershell
# Check CurrentUser CA store for OCSP certs
Get-ChildItem Cert:\CurrentUser\CA | Where-Object {
    $_.Subject -match "OCSP"
} | Format-Table Subject, Thumbprint, NotAfter
```

**Resolution:**

Compare the cached certificate with the issuer shown by the current script. Don't delete certificates solely because the variant changed. If you need permanent installation, follow [Scenario 1](#scenario-1-missing-intermediate-certificates), then rerun the current script.

### Scenario 7: Proxy blocks AIA but not IMDS

**Symptom:** You can reach the IMDS endpoint (Phase 1 passes), but the proxy blocks AIA endpoints (Phase 5 fails). The VM can reach `169.254.169.254` but can't download certificates.

**Cause:** IMDS uses a link-local address (`169.254.169.254`) that bypasses proxy settings. Certificate download URLs go through the proxy. If the proxy blocks `caissuers.microsoft.com` or `www.microsoft.com`, auto-download fails.

**How to detect:**

```cmd
netsh winhttp show proxy
```

**Resolution:**

Review the configured proxy with your network administrator. Verify that the approved path allows the endpoints in [Scenario 10](#scenario-10-firewall-or-proxy-blocking-certificate-downloads), then rerun diagnostics. Don't replace the machine's proxy settings as part of this repair.

### Scenario 8: Group Policy blocking certificates

**Symptom:** Affected certificates appear in the Disallowed store, or Group Policy removes certificates from the intermediate store.

**Cause:** A domain Group Policy manages certificate stores and overrides local changes.

**How to detect:**

```cmd
gpresult /scope computer /v | findstr /i "certificate"
```

**Resolution:** Contact your domain administrator to review the Group Policy that manages certificate stores. Local changes are overwritten at the next Group Policy refresh cycle (typically every 90 minutes).

### Scenario 9: Preinstalled certificates approaching expiry

**Symptom:** IMDS worked for months, then suddenly starts failing. The VM has AIA blocked (all cert download endpoints unreachable) and relies on preinstalled certificates.

**Cause:** If the VM can't fetch intermediates, it relies on the certificates already available to the application. An expired or rotated intermediate can cause chain verification to fail.

**How to detect:**

```powershell
# Check for intermediates expiring within 60 days
Get-ChildItem Cert:\LocalMachine\CA | Where-Object {
    $_.Subject -match "Microsoft TLS" -and
    $_.NotAfter -lt (Get-Date).AddDays(60) -and
    $_.NotAfter -gt (Get-Date)
} | Format-Table Subject, NotAfter, Thumbprint
```

**Resolution:**

Monitor intermediate expiration and rerun diagnostics when the issuer changes. If you need a replacement, follow the verification steps in [Scenario 1](#scenario-1-missing-intermediate-certificates). Don't preload every variant.

### Scenario 10: Firewall or proxy blocking certificate downloads

**Symptom:** The verification tool shows `[MISS]` for certificates and reports blocked AIA, certificate revocation list (CRL), or OCSP endpoints in Phase 5.

**Resolution:** Check outbound HTTPS (port 443) to `www.microsoft.com` for AutoFix downloads. Check access to the following endpoints for operating system chain and revocation checks. Follow your organization's network policy when allowing access:

| Purpose | Endpoints |
|---|---|
| **AIA** (certificate download) | `cacerts.digicert.com`, `caissuers.microsoft.com`, `www.microsoft.com` |
| **CRL** (revocation lists) | `crl3.digicert.com`, `crl4.digicert.com` |
| **OCSP** (online validation) | `ocsp.digicert.com`, `oneocsp.microsoft.com` |

For more information, see [Certificate downloads and revocation lists](/azure/security/fundamentals/azure-ca-details#certificate-downloads-and-revocation-lists).

> [!IMPORTANT]
> Windows can retrieve missing intermediates during chain validation. A passing result doesn't necessarily mean those intermediates are installed in the local machine store. If permanent installation is required, use the verification steps in [Scenario 1](#scenario-1-missing-intermediate-certificates).

### Scenario 11: Certificate in the wrong store

**Symptom:** The verification tool reports `[WARN] Found in WRONG store`. The certificate exists but isn't in the expected store location.

**Resolution:** Verify the expected store and certificate identity with the administrator responsible for certificate policy. If you need an intermediate certificate in `LocalMachine\CA`, see [Scenario 1](#scenario-1-missing-intermediate-certificates). Don't move an intermediate certificate into the Trusted Root store.

### Scenario 12: Certificates auto-downloaded but not permanently installed

**Symptom:** The verification tool shows `[MISS]` for intermediate certificates with the note `(was auto-downloaded via AIA during chain build)`. Chain validation passes.

**Resolution:** The certificates can be fetched at runtime without being permanently installed. If you need to install them permanently, follow the verification steps in [Scenario 1](#scenario-1-missing-intermediate-certificates).

## Windows Server 2022 specific guidance

If you use Windows Server 2022, check if [KB 5036909](https://support.microsoft.com/topic/april-9-2024-kb5036909-os-build-20348-2402-36062ce9-f426-40c6-9fb9-ee5ab428da8c) is installed. This update includes certificate trust list updates that might resolve the issue. You can get it from the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=KB5036909).

## References

- [Azure Instance Metadata Service (IMDS)](/azure/virtual-machines/instance-metadata-service)
- [Azure Instance Metadata Service Verification Tool](windows-vm-imds-tool.md)
- [Azure Instance Metadata Service Connection Issues](windows-vm-imds-connection.md)
- [Azure Certificate Authority Details](/azure/security/fundamentals/azure-ca-details?tabs=certificate-authority-chains)
- [Azure Instance Metadata Service-Attested data TLS: Critical changes are here](https://techcommunity.microsoft.com/t5/azure-governance-and-management/azure-instance-metadata-service-attested-data-tls-critical/ba-p/2888953)
- [Certificate downloads and revocation lists](/azure/security/fundamentals/azure-ca-details#certificate-downloads-and-revocation-lists)

[route-command]: /windows-server/administration/windows-commands/route_ws2008
