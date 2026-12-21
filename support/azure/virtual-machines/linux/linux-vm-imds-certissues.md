---
title: Troubleshoot IMDS certificate chain issues on Linux VMs
description: Learn how to troubleshoot IMDS certificate chain failures on Linux Azure VMs. Diagnose missing intermediates and fix them with these steps.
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
# Troubleshoot IMDS certificate chain issues on Linux VMs

**Applies to:** :heavy_check_mark: Linux VMs

## Summary

Use this article to troubleshoot IMDS certificate chain issues when an application on a Linux Azure VM can't verify the signing certificate for Azure Instance Metadata Service (IMDS) attested data. If the VM can't reach IMDS at all, troubleshoot connectivity first.

| What you observe | Where to start |
|---|---|
| The VM can't reach IMDS. | [Verify IMDS is reachable](#step-1-verify-imds-is-reachable). AutoFix doesn't repair network connectivity. |
| IMDS responds, but chain verification fails. | [Verify the certificate chain](#step-3-verify-the-certificate-chain), then follow the resolution for missing intermediates. |
| An application uses its own certificate bundle or pins. | Check the application's trust configuration with its owner. AutoFix doesn't update application-specific trust or pins. |

> [!NOTE]
> For Windows VMs, see [IMDS certificate chain issues on Windows](../windows/windows-vm-imds-certissues.md).

## Certificate chain architecture

IMDS attestation uses a four-level certificate chain. This example shows the Rivest-Shamir-Adleman (RSA) chain:

```
DigiCert Global Root G2 (Root CA)
  +-- Microsoft TLS RSA Root G2 (cross-signed intermediate)
        +-- Microsoft TLS G2 RSA CA OCSP xx (OCSP responder intermediate)
              +-- CN=metadata.azure.com (leaf certificate)
```

> [!IMPORTANT]
> Despite its name, `Microsoft TLS RSA Root G2` isn't a root certificate. It's a cross-signed intermediate certificate issued by DigiCert Global Root G2.

> [!NOTE]
> IMDS rotates intermediates. An elliptic curve cryptography (ECC) chain uses DigiCert Global Root G3, the cross-signed `Microsoft TLS ECC Root G2` intermediate, and an ECC responder intermediate. Use the signing certificate's issuer to identify the family and variant.

### Key difference from Windows

Unlike Windows, most Linux distributions **don't automatically download** missing intermediates through Authority Information Access (AIA). If an intermediate is unavailable, chain verification can fail. Verify the required intermediate and chain before installing anything.

## Symptoms

Applications that query the IMDS attested endpoint can report certificate errors. Common symptoms include:

- `curl` to the IMDS attested endpoint returns certificate verification errors
- Python applications raise `ssl.SSLCertVerificationError`
- Java applications report `sun.security.validator.ValidatorException`
- Custom licensing or identity verification fails silently

## Diagnose IMDS certificate chain failures

Run the manual checks from the affected Azure VM. Verify that `curl`, `python3`, and `openssl` are available. For automated checks and repair, see the [Linux verification tool prerequisites](linux-vm-imds-tool.md#prerequisites).

### Step 1: Verify IMDS is reachable

```bash
curl -s -H "Metadata:true" \
  "http://169.254.169.254/metadata/instance?api-version=2021-02-01" | head -c 200
```

If this command returns instance metadata, basic IMDS connectivity works. Continue with the attested endpoint check to narrow down the issue.

### Step 2: Fetch the attested document and inspect the certificate chain

```bash
# Get the attested document
ATTESTED=$(curl -s -H "Metadata:true" \
  "http://169.254.169.254/metadata/attested/document?api-version=2018-10-01")

# Extract the signing certificate from the PKCS#7 signature
echo "$ATTESTED" | python3 -c "
import json, sys, base64
doc = json.load(sys.stdin)
sig = base64.b64decode(doc['signature'])
with open('/tmp/imds_sig.der', 'wb') as f:
    f.write(sig)
print('Signature saved to /tmp/imds_sig.der')
"

# Extract the certificate from the PKCS#7 envelope
openssl pkcs7 -in /tmp/imds_sig.der -inform DER -print_certs -out /tmp/imds_cert.pem 2>/dev/null

# View the certificate details
openssl x509 -in /tmp/imds_cert.pem -noout -subject -issuer -dates
```

### Step 3: Verify the certificate chain

```bash
# Check if the chain validates against the system trust store
openssl verify -verbose /tmp/imds_cert.pem 2>&1
```

If you see `error 20 at 0 depth lookup: unable to get local issuer certificate`, an intermediate or root certificate is missing from the trust store.

### Step 4: Determine which OCSP intermediate your VM uses

IMDS rotates Online Certificate Status Protocol (OCSP) intermediates. To identify the family and variant, inspect the full issuer name:

```bash
openssl x509 -in /tmp/imds_cert.pem -noout -issuer
```

Use the full issuer name, including the RSA or ECC family and the OCSP number, to identify the intermediate. Don't select a certificate by number alone.

### Step 5: Check which certificates are in the trust store

The following inventory example uses the Ubuntu and Debian bundle path. For other distributions, check the bundle used by your distribution or application.

```bash
# Check for DigiCert Global Root G2 (RSA) or G3 (ECC)
awk -v cmd='openssl x509 -noout -subject' '/BEGIN/{close(cmd)};{print | cmd}' \
  /etc/ssl/certs/ca-certificates.crt 2>/dev/null | grep -Ei "DigiCert Global Root G[23]"

# Check for Microsoft TLS intermediates
awk -v cmd='openssl x509 -noout -subject' '/BEGIN/{close(cmd)};{print | cmd}' \
  /etc/ssl/certs/ca-certificates.crt 2>/dev/null | grep -i "Microsoft TLS"
```

### Step 6: Check certificate download connectivity

```bash
# Check HTTPS connectivity for certificate downloads (port 443)
for host in www.microsoft.com; do
    if curl --silent --show-error --connect-timeout 5 --max-time 10 -o /dev/null "https://$host/"; then
        echo "[OK] $host"
    else
        echo "[BLOCKED] $host"
    fi
done
```

## Resolution

### Install missing certificates

Start with the latest [IMDS verification tool](linux-vm-imds-tool.md#how-to-run-the-tool) in diagnostic mode. Run it locally or use Run Command from the Azure portal, Azure PowerShell, or the Azure command-line interface (CLI).

If diagnostics identify a supported chain that needs repair, run the script locally with `--autofix`. It verifies the chain against an already-trusted root before installing intermediates. It doesn't install roots.

If you need to repair the chain manually:

1. Identify the required intermediates from the signing certificate's issuer and the [Azure Certificate Authority Details](/azure/security/fundamentals/azure-ca-details?tabs=certificate-authority-chains).
1. Download only those intermediates over HTTPS to a private temporary directory. Compare each certificate's Secure Hash Algorithm (SHA) fingerprint (SHA-256) with the expected value from an approved source. Stop if you can't verify a match. Converting the certificate to another file format doesn't verify its identity.
1. Verify the signing chain using the staged intermediates and the expected root already in your system trust store. If verification fails, don't change the trust store.
1. If your application supports a separate intermediate bundle, prefer that to a system-wide change. Otherwise, follow your distribution's documented procedure to install the verified intermediates. Don't add a new root as part of this repair.

### Verify the fix

After installing the certificates, verify the chain validates:

```bash
# Re-fetch and verify
curl -s -H "Metadata:true" \
  "http://169.254.169.254/metadata/attested/document?api-version=2018-10-01" \
  | python3 -c "import json,sys,base64; d=json.load(sys.stdin); open('/tmp/imds_sig.der','wb').write(base64.b64decode(d['signature']))"

openssl pkcs7 -in /tmp/imds_sig.der -inform DER -print_certs -out /tmp/imds_cert.pem 2>/dev/null
openssl verify -verbose /tmp/imds_cert.pem
```

A successful output shows:

```output
/tmp/imds_cert.pem: OK
```

If verification still fails, record the issuer and exact error. Use the following scenarios to identify the next step. If only one application fails, check with its owner about application-specific trust or pins. Don't add a root or install unverified intermediates to make the check pass.

## Additional scenarios

### Clock skew causing validation failure

**Symptom:** `openssl verify` reports one of these errors even though the certificates are current:

```output
certificate is not yet valid
certificate has expired
```

**Cause:** The VM's system clock is significantly off. Certificate validation checks `notBefore` and `notAfter` against the local clock.

**How to detect:**

```bash
# Check current time vs NTP
date -u
chronyc tracking 2>/dev/null || ntpq -p 2>/dev/null
```

**Resolution:**

```bash
# Force time sync (chrony)
sudo chronyc makestep

# Or force time sync (ntpd)
sudo ntpdate time.windows.com
```

After syncing the clock, rerun `openssl verify /tmp/imds_cert.pem`.

### Expired intermediate certificate

**Symptom:** The intermediate certificate is present in the trust store, but `openssl verify` still fails. The certificate's `notAfter` date is in the past.

**How to detect:**

```bash
# Check the dates on the affected intermediate, not the signing certificate
openssl x509 -in /path/to/installed-intermediate.pem -noout -subject -issuer -dates
```

**Resolution:** Check the system clock and identify the current intermediate. If you need a replacement, follow [Install missing certificates](#install-missing-certificates). AutoFix doesn't select a replacement based only on the identity of an expired certificate.

### Proxy blocks AIA but not IMDS

**Symptom:** IMDS is reachable (Step 1 passes), but certificate download endpoints are blocked (Step 6 fails).

**Cause:** IMDS uses a link-local address (`169.254.169.254`) that bypasses proxy settings. Certificate download URLs go through the configured proxy. If the proxy blocks the AIA endpoints, certificate downloads fail.

**How to detect:**

```bash
# Check proxy settings
for name in http_proxy https_proxy no_proxy HTTP_PROXY HTTPS_PROXY NO_PROXY; do
    [[ -v "$name" ]] && printf '%s is set\n' "$name"
done
```

**Resolution:** Ask your network administrator to verify that the approved proxy path permits HTTPS downloads and the required validation traffic. Rerun Step 6 after the approved network change. Don't bypass your organization's proxy policy.

### Preinstalled certificates approaching expiry

**Symptom:** IMDS works for months, then suddenly starts failing. All AIA endpoints are blocked (firewall policy). The VM relies on preinstalled certificates.

**Cause:** If the VM can't fetch intermediates, it relies on the certificates already available to the application. An expired or rotated intermediate can cause chain verification to fail.

**How to detect:**

```bash
# Check expiry of installed Microsoft TLS certs
for cert in /usr/local/share/ca-certificates/microsoft-*.crt \
             /etc/pki/ca-trust/source/anchors/microsoft-*.crt \
             /usr/share/pki/trust/anchors/microsoft-*.crt; do
    [ -f "$cert" ] && echo "$(openssl x509 -in "$cert" -noout -enddate 2>/dev/null) $cert"
done
```

**Resolution:**

Monitor intermediate expiration and rerun diagnostics when the issuer changes. If you need to stage a replacement, follow [Install missing certificates](#install-missing-certificates). Don't preload every variant into the system trust store.

## Firewall considerations

AutoFix requires outbound HTTPS (port 443) to `www.microsoft.com` for intermediate downloads. AIA, certificate revocation list (CRL), and OCSP checks can also use endpoints on port 80. Follow your organization's network policy when allowing access:

| Purpose | Endpoints |
|---|---|
| **Authority Information Access (AIA)** (certificate issuer discovery) | `cacerts.digicert.com`, `caissuers.microsoft.com`, `www.microsoft.com` |
| **CRL** (revocation lists) | `crl3.digicert.com`, `crl4.digicert.com` |
| **OCSP** (online validation) | `ocsp.digicert.com`, `oneocsp.microsoft.com` |

For more information, see [Certificate downloads and revocation lists](/azure/security/fundamentals/azure-ca-details#certificate-downloads-and-revocation-lists).

## References

- [Azure Instance Metadata Service (IMDS)](/azure/virtual-machines/instance-metadata-service)
- [IMDS certificate chain issues on Windows](../windows/windows-vm-imds-certissues.md)
- [Azure Certificate Authority Details](/azure/security/fundamentals/azure-ca-details?tabs=certificate-authority-chains)
- [Certificate downloads and revocation lists](/azure/security/fundamentals/azure-ca-details#certificate-downloads-and-revocation-lists)
