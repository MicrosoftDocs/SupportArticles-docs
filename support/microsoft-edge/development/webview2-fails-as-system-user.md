---
title: WebView2 Doesn't Initialize in Windows Services or as SYSTEM
description: WebView2 fails to initialize in a Windows service or as the SYSTEM account. Learn how to host the control in a process in the signed-in user's session.
ms.date: 11/30/2026
ms.reviewer: yejxu, luden, wshao
ms.custom: 'sap:Web Platform and Development\WebBrowser and WebView2 controls'
ai-usage: ai-assisted
---

# WebView2 fails in a Windows service or as the SYSTEM account

## Summary

Microsoft Edge WebView2 fails to initialize if you host it in a Windows service or in a process that runs as the SYSTEM account. This restriction is by design. Changing permissions, the runtime type, or browser arguments doesn't remove it. Instead, host WebView2 in a separate process in the signed-in user's session.

## Symptoms

You might see one or more of these symptoms:

- WebView2 initialization fails only when the app runs as a Windows service or as the SYSTEM account.
- The same code works when a signed-in user runs it.
- Scenarios such as a Windows credential provider or a sign-in screen component can't use WebView2.

## Cause

WebView2 doesn't support running as a system user. Windows services often run as the SYSTEM account in session 0, which has no interactive desktop. Even if initialization appears to progress, the user can't see or respond to sign-in, permission, or download prompts in session 0. This scenario remains unsupported even with these changes:

- A Fixed Version runtime instead of the Evergreen runtime
- Access to the user data folder or to `%ProgramData%` for the service account
- Additional browser arguments or a composition controller

## Move WebView2 to a process in the user's session

Split the app into two processes:

1. Keep the privileged or machine-wide work in the Windows service.
1. Create a separate app that runs in the signed-in user's session with standard user rights. The app hosts WebView2 and its windows. Give the app a separate user data folder for each user.
1. Connect the two processes through an authenticated interprocess communication (IPC) channel that only the intended processes can access. For example, use named pipes or remote procedure calls.
1. Keep the messages between the processes small and specific. Validate the messages in both processes. Don't send cookies, tokens, scripts, or unchecked file paths to the service.
1. Handle sign-out, fast user switching, multiple user sessions, and restarts of either process.

## Configure the user-session app

1. Set the user data folder to a local folder for that user, such as `%LOCALAPPDATA%\WebView2`.
1. Run the app with the user's normal rights. Run it with elevated rights only if the app requires them.
1. Let the user's network, proxy, and certificate settings apply to WebView2.
1. Show sign-in, permission, and download prompts in this app, not in the service.

## Collect data before contacting Microsoft Support

If you contact Microsoft Support, collect the following information and include it with your support request:

- **Process context**. Include the account, Windows session ID, and integrity level of the process that hosts WebView2.
- **Error details**. Identify the WebView2 API that failed and include the full HRESULT.
- **Design**. Include a short description or diagram of the service, the user-session app, the IPC channel, and the user data folder location.

## Related content

- [WebView2 cannot be run as a system user](/microsoft-edge/webview2/concepts/security#webview2-cannot-be-run-as-a-system-user)
- [Manage user data folders](/microsoft-edge/webview2/concepts/user-data-folder)
