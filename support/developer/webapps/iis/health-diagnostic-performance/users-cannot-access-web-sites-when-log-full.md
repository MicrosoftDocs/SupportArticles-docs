---
title: Can't Access IIS Web sites When Security Event Log is Full
description: Resolve HTTP 503 errors in IIS caused by a full security event log. Learn how to reset CrashOnAuditFail and restore your websites.
ms.date: 12/06/2026
ms.reviewer: ahmetmb, jaws
ms.custom: sap:Health, Diagnostic, and Performance Features\Event logging
---
# Users cannot access IIS Web sites when the security event log is full

_Original product version:_ &nbsp; Internet Information Services  
_Original KB number:_ &nbsp; 832981

## Summary

When the **CrashOnAuditFail** registry value is enabled and Windows can't write an auditable event to the security event log, affected IIS websites can return HTTP errors. The value makes sure that all auditable events are recorded. If an event can't be logged, typically because the security event log is full, a stop error (STOP 0xC0000244) occurs. After that error, Windows allows only administrators to log on until you reset **CrashOnAuditFail** and clear the security event log. Because Internet Information Services (IIS) serves requests by using non-administrator accounts, websites stop working. This article helps you resolve HTTP 503 errors that occur in IIS when Windows can't record security audit events and the **CrashOnAuditFail** registry value restricts logons to administrators.

## Symptoms

You might experience the following symptoms:

- Multiple websites return **HTTP 503 Service Unavailable** errors. The HTTPERR logs show `503` responses with the `AppOffline` reason.
- Application pools that run as [**ApplicationPoolIdentity**](/iis/manage/configuring-security/application-pool-identities) fail to start. Newly created application pools are also affected.
- Application pools that run as **NetworkService** or **LocalSystem** might continue to work.
- The System log contains [Windows Process Activation Service (WAS)](/iis/manage/provisioning-and-managing-iis/features-of-the-windows-process-activation-service-was) events 5021, 5057, and 5059. Event 5021 contains error code `0x80070531` (`ERROR_INVALID_WORKSTATION`). For example:

    ```output
    Event ID: 5021
    Level:    Warning
    Description:
    The identity of application pool <AppPoolName> is invalid. The user name or password that is specified for the identity may be incorrect, or the user may not have batch logon rights. If the identity is not corrected, the application pool will be disabled when the application pool receives its first request. ...
    ```

    ```output
    Event ID: 5057
    Level:    Warning
    Description:
    Application pool <AppPoolName> has been disabled. Windows Process Activation Service (WAS) did not create a worker process to serve the application pool because the application pool identity is invalid.
    ```

    ```output
    Event ID: 5059
    Level:    Error
    Description:
    Application pool <AppPoolName> has been disabled. Windows Process Activation Service (WAS) encountered a failure when it started a worker process to serve the application pool.
    ```

- If security events are still recorded, the Security log might contain event 4625 for the application pool account. For example:

    ```output
    Event ID: 4625
    An account failed to log on.

    Account For Which Logon Failed:
        Security ID:      NULL SID
        Account Name:     <AppPoolName>
        Account Domain:   IIS APPPOOL

    Failure Information:
        Failure Reason:   User not allowed to logon at this computer.
        Status:           0xC000006E
        Sub Status:       0xC0000070

    Process Information:
        Caller Process Name: C:\Windows\System32\svchost.exe

    Detailed Authentication Information:
        Logon Process:          Advapi
        Authentication Package: Negotiate
    ```

> [!NOTE]
> Event 4625 might be missing because Windows can't record security audit events in this state. The absence of this event doesn't rule out this issue.

## Cause

This problem occurs if Windows can't record a security audit event and the **CrashOnAuditFail** value changes to 2. Typically, this occurs because the security event log has reached the maximum log size and the **Event Log Wrapping** setting is set to **Overwrite events older than X days** or **Do not overwrite events**. Other audit-logging failures can cause the same state.

When **CrashOnAuditFail** is set to 2, Windows doesn't permit accounts that aren't administrator accounts to log on.

Application pools that use **ApplicationPoolIdentity** run under non-administrator virtual accounts (`IIS APPPOOL\<AppPoolName>`). Windows rejects the logon of these accounts. Therefore, WAS can't start the worker process (*w3wp.exe*), and IIS returns HTTP 503 errors. For more information about these accounts, see [Understanding identities in IIS](../was-service-svchost-process-operation/understanding-identities.md).

## Resolution

> [!IMPORTANT]
> This section, method, or task contains steps that tell you how to modify the registry. However, serious problems might occur if you modify the registry incorrectly. Therefore, make sure that you follow these steps carefully. For added protection, back up the registry before you modify it. Then, you can restore the registry if a problem occurs. For more information about how to back up and restore the registry, see [How to back up and restore the registry in Windows](https://support.microsoft.com/help/322756).

To resolve this issue, sign in to the server as an administrator, and follow these steps:

1. To confirm the current value, run the following command at an elevated command prompt:

    ```console
    reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v CrashOnAuditFail
    ```

    A value of `0x2` indicates that Windows allows only administrators to log on.

1. Save and clear the security event log.
1. Start Registry Editor.
1. Locate the following registry value, and then set it to *1*:

    `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa\CrashOnAuditFail`

1. Restart the server. The registry changes don't take effect until you restart the server.
1. Verify that the application pools start and that the websites respond as expected.

> [!IMPORTANT]
> Don't add application pool identities to the local Administrators group, and don't permanently switch application pools to more privileged identities, such as **LocalSystem**, to work around this issue.

## More information about CrashOnAuditFail

The **CrashOnAuditFail** registry value provides an optional security feature that system administrators can use to make sure that all security events are recorded. The valid values for **CrashOnAuditFail** are 0, 1, and 2. The data options are:

- 0 - Anyone may log on. This is the default value.

- 1 - Anyone may log on if the system can audit the events and write the events to the security event log. If the security event log is full, the value of **CrashOnAuditFail** is changed to 2, and the server crashes.

- 2 - Only administrators may log on.

When the security event log becomes full, the server locks itself down so that no auditable events are missed. This behavior is by design.

> [!IMPORTANT]
> Changes to security event log settings, audit policies, or the **CrashOnAuditFail** value can affect your organization's security auditing and compliance posture. Before you make any such change, consult your security team, and evaluate the change against your organization's security policies, auditing requirements, and compliance obligations.

To reduce the risk that this issue recurs, your security team can review the following areas:

- The maximum size and retention settings of the security event log.
- How security events are archived or centrally collected.
- How security event log capacity and audit-logging failures are monitored.
- The effective **Audit: Shut down system immediately if unable to log security audits** policy setting.

### Troubleshooting tips for application pool failures

- Check **CrashOnAuditFail** early if multiple application pools that use **ApplicationPoolIdentity** fail with HTTP 503 errors and WAS reports identity-related errors.
- WAS event 5021 mentions an incorrect password or missing batch logon rights, but this message is generic. Check the error code (`0x80070531`) before you investigate permissions.
- If an application pool works as **NetworkService** but fails as **ApplicationPoolIdentity**, use this result only as a diagnostic comparison. Don't keep the more privileged identity as a permanent fix.
- The following Security events might help identify audit-logging problems or changes to the restricted state. Their absence doesn't rule out this issue.

    | Event ID | Description |
    |---|---|
    | 1104 | The security log is now full. |
    | 1108 | The event logging service encountered an error while processing an incoming event. |
    | 4906 | The CrashOnAuditFail value has changed. |
    | 4621 | Administrator recovered system from CrashOnAuditFail. |

- A **CrashOnAuditFail** value of 2 doesn't by itself prove that the security event log was full. A full log is only one possible reason for an audit-logging failure.

## Related content

- [Application pool identities](/iis/manage/configuring-security/application-pool-identities)
- [Default permissions and user rights in IIS](../www-administration-management/default-permissions-user-rights.md)
