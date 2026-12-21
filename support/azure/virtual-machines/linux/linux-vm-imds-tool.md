---
title: Azure VM IMDS verification tool for Linux
description: Learn how to use the Azure VM IMDS verification tool to diagnose certificate chain, connectivity, and trust store issues on Linux VMs. Run it now.
ms.service: azure-virtual-machines
ms.date: 12/18/2026
ms.topic: troubleshooting
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.custom: sap:VM Admin - Linux (Guest OS), linux-related-content
ms.reviewer: scotro, jugross, azurevmcptcic, macla
ai-usage: ai-assisted
---
# Azure VM IMDS verification tool for Linux

**Applies to:** :heavy_check_mark: Linux VMs

## Summary

Use the Azure VM Instance Metadata Service (IMDS) verification tool to diagnose whether a Linux Azure VM can retrieve attested data and verify its signing chain. The tool helps you find certificate chain, connectivity, and trust store problems quickly. AutoFix installs supported intermediates. It doesn't fix network access, change application-specific certificate pins, or install a root.

## Prerequisites

- An Azure Linux VM with Bash, `curl`, `python3`, and `openssl`.
- `sudo` or root access to run locally.
- For remote diagnostics, use a VM with a working Azure VM Agent and an account authorized to invoke [Run Command](/azure/virtual-machines/linux/run-command). For the Azure command-line interface (CLI), sign in with `az login`.
- For AutoFix, a supported distribution, access to the expected root in the VM's trust bundle, and outbound HTTPS access to `www.microsoft.com`.

## How the tool works

The tool checks reachability before it verifies the chain. Use the results to decide what to do next:

| Phase | Check | What it does |
|---|---|---|
| 1 | **IMDS reachability** | Tests connectivity to `169.254.169.254`. |
| 2 | **Attestation fetch** | Retrieves the attested document and extracts its signing certificate. |
| 3 | **Chain validation** | Checks the certificate chain against the system trust store by using `openssl verify`. |
| 4 | **Issuer detection** | Identifies the Rivest-Shamir-Adleman (RSA) or elliptic curve cryptography (ECC) family and the Online Certificate Status Protocol (OCSP) intermediate. |
| 5 | **Store inventory** | Checks for the expected root and intermediates in the trust store. |
| 6 | **Connectivity** | Checks endpoints for Authority Information Access (AIA), certificate revocation lists (CRLs), and OCSP. |
| 7–9 | **Clock, expiry, and proxy** | Checks whether time, certificate expiry, or proxy settings might explain the failure. |
| 10 | **Summary** | Summarizes findings and suggests next steps. |

## Supported distributions

| Distribution | Cert Path | Update Command |
|---|---|---|
| Ubuntu / Debian | `/usr/local/share/ca-certificates/` | `update-ca-certificates` |
| Red Hat Enterprise Linux / CentOS / Oracle Linux / Azure Linux | `/etc/pki/ca-trust/source/anchors/` | `update-ca-trust` |
| SUSE Linux Enterprise Server / openSUSE | `/usr/share/pki/trust/anchors/` | `update-ca-certificates` |

## How to run the tool

Download the latest [Linux IMDS validation script](https://github.com/Azure/azure-support-scripts/blob/master/RunCommand/Linux/Linux_IMDSValidation/Linux_IMDSValidation.sh). Replace any previously downloaded copy. Run in diagnostic mode first.

Use one of the following options to run the downloaded revision. These instructions don't depend on a preinstalled script in the portal.

## [Azure portal](#tab/portal)

1. In the Azure portal, open your VM and select **Operations** > **Run Command**.
1. Select **RunShellScript**, paste the contents of the downloaded script, and select **Run**.
1. Review the output using [Interpret the results](#interpret-the-results).

## [Azure CLI](#tab/cli)

```azurecli
az vm run-command invoke \
    --resource-group <resource-group> \
    --name <vm-name> \
    --command-id RunShellScript \
    --scripts @Linux_IMDSValidation.sh
```

## [Azure PowerShell](#tab/powershell)

Sign in to Azure PowerShell and run this command from the directory where you saved the script:

```azurepowershell
Invoke-AzVMRunCommand -ResourceGroupName '<resource-group>' `
    -VMName '<vm-name>' `
    -CommandId 'RunShellScript' `
    -ScriptPath './Linux_IMDSValidation.sh'
```

## [Download and run locally](#tab/local)

From the directory where you saved the script, run:

```bash
sudo bash ./Linux_IMDSValidation.sh
```

If diagnostics show that a supported chain needs repair, run:

```bash
sudo bash ./Linux_IMDSValidation.sh --autofix
```

---

## What AutoFix can repair

AutoFix supports RSA OCSP variants `02`, `04`, `06`, `08`, `10`, `12`, `14`, and `16`, and ECC variants `02`, `04`, `06`, and `08`. It downloads the selected intermediates over HTTPS and verifies their Secure Hash Algorithm (SHA) fingerprints (SHA-256). Before changing the trust store, it checks the chain against the expected root already in the system trust bundle. It never installs roots.

If the variant isn't supported, a fingerprint doesn't match, or chain validation fails before installation, the tool reports the failure and leaves the trust store unchanged. See [IMDS certificate chain troubleshooting](linux-vm-imds-certissues.md#install-missing-certificates) for manual repair guidance.

## Interpret the results

| Output | Next action |
|---|---|
| IMDS reachability check fails | Check [IMDS reachability](linux-vm-imds-certissues.md#step-1-verify-imds-is-reachable) before investigating certificates. |
| `[FAIL] Certificate chain validation failed` | Check the issuer and store inventory. If HTTPS downloads fail, review [firewall requirements](linux-vm-imds-certissues.md#firewall-considerations). |
| `[PASS] Certificate chain validates successfully` | No trust-store repair is needed for the detected chain. If only one application still fails, check its certificate configuration. |

After repair, run the script again without `--autofix`. Verify that it reports `[PASS] Certificate chain validates successfully`. If it still fails, save the chain and issuer diagnostics and use the [troubleshooting guide](linux-vm-imds-certissues.md#diagnose-imds-certificate-chain-failures).

## References

- [Azure Instance Metadata Service (IMDS)](/azure/virtual-machines/instance-metadata-service)
- [IMDS Certificate Chain Issues (Linux)](linux-vm-imds-certissues.md)
- [IMDS Certificate Chain Issues (Windows)](../windows/windows-vm-imds-certissues.md)
- [Azure Certificate Authority Details](/azure/security/fundamentals/azure-ca-details?tabs=certificate-authority-chains)
- [Source code on GitHub](https://github.com/Azure/azure-support-scripts/blob/master/RunCommand/Linux/Linux_IMDSValidation)
