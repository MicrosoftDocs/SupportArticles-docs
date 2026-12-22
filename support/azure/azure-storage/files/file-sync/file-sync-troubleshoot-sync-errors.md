---
title: Troubleshoot sync health and errors in Azure File Sync
description: Troubleshoot Azure File Sync health and sync errors. Find causes and fixes by HRESULT, event ID, or error string to restore sync in your deployment.
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.service: azure-file-storage
ms.topic: troubleshooting
ms.date: 12/18/2026
ms.custom: sap:File Sync, devx-track-azurepowershell
ms.reviewer: v-weizhu, vritikanaik, khdownie, guptasonia
ai-usage: ai-assisted
---
# Troubleshoot Azure File Sync sync health and errors

## Summary

This article helps you troubleshoot common issues with monitoring sync health and resolving sync errors in an Azure File Sync deployment. Find causes and remediation by server endpoint health status, event ID, hexadecimal or decimal HRESULT, or error string. The article covers per-file and per-directory errors, sync-session failures, Azure storage access, networking, authentication, and agent compatibility.

## Diagnose Azure File Sync health

<a id="afs-change-detection"></a>**If I create a file directly in my Azure file share over SMB or through the portal, how long does it take for the file to sync to servers in the sync group?**

Changes you make to the Azure file share by using the Azure portal or SMB aren't immediately detected and replicated like changes to the server endpoint. Azure Files doesn't yet have change notifications or journaling, so there's no way to automatically initiate a sync session when files change. On Windows Server, Azure File Sync uses [Windows USN journaling](/windows/win32/fileio/change-journals) to automatically initiate a sync session when files change.

To detect changes to the Azure file share, Azure File Sync has a scheduled job called *a change detection job*. A change detection job enumerates every file in the file share, and then compares it to the sync version for that file. When the change detection job determines that files changed, Azure File Sync initiates a sync session. The change detection job runs every 24 hours. Because the change detection job works by enumerating every file in the Azure file share, change detection takes longer in larger namespaces than in smaller namespaces. For large namespaces, it might take longer than 24 hours to determine which files changed.

To immediately sync files that you change in the Azure file share, use the [`Invoke-AzStorageSyncChangeDetection`](/powershell/module/az.storagesync/invoke-azstoragesyncchangedetection) PowerShell cmdlet to manually initiate the detection of changes in the Azure file share. This cmdlet is intended for scenarios where some type of automated process is making changes in the Azure file share or an administrator makes the changes (like moving files and directories into the share). For end user changes, install the Azure File Sync agent in an IaaS VM and have end users access the file share through the IaaS VM. This way all changes quickly sync to other agents without the need to use the `Invoke-AzStorageSyncChangeDetection` cmdlet.

> [!IMPORTANT]
> If you use AzCopy to copy data into an Azure file share that's a cloud endpoint in a sync group, use the latest version of AzCopy.

Microsoft is exploring adding change detection for an Azure file share similar to USN for volumes on Windows Server. Help prioritize this feature for future development by voting for it at [Azure Community Feedback](https://feedback.azure.com/d365community/idea/26f8aa9d-3725-ec11-b6e6-000d3a4f0f84).

<a id="serverendpoint-pending"></a>**Server endpoint health is in a pending state for several hours**
  
This state is expected if you create a cloud endpoint and use an Azure file share that contains data. The cloud change enumeration job that scans for changes in the Azure file share must complete before files can sync between the cloud and server endpoints. The time to complete the job depends on the size of the namespace in the Azure file share. The server endpoint health updates once the change enumeration job completes.

To check the status of the cloud change enumeration job, go to the **Cloud Endpoint** properties in the portal. The **Change Enumeration** section provides the status.

### <a id="broken-sync"></a>How do I monitor sync health?

### [Portal](#tab/portal1)

To view the health of a **server endpoint** in the portal, go to the **Sync groups** section of the **Storage Sync Service** and select a **sync group**.

:::image type="content" source="media/file-sync-troubleshoot-sync-errors/serverendpoint-health.png" alt-text="Screenshot of the server endpoint health status in the Azure portal." lightbox="media/file-sync-troubleshoot-sync-errors/serverendpoint-health.png" border="false":::

A **Healthy** status and a **Persistent sync errors** count of 0 indicate that sync is working as expected. If **Persistent sync errors** has a count greater than 0, see [How do I see if there are specific files or folders that aren't syncing](#how-do-i-see-if-there-are-specific-files-or-folders-that-are-not-syncing) to troubleshoot why files are failing to sync. If the server endpoint has a **Health status** other than **Healthy**, follow the guidance in the following table.

| Health status | Description | Remediation |
|---------|-------------------|--------------|
| Healthy | Sync session completed successfully or the in-progress sync session is making progress (files are applied). | N/A |
| Pending | The Pending status is expected after creating a server endpoint. Once sync telemetry for the server endpoint is sent to the service, the Health status updates. | If the Health status doesn't change for several hours, see [Server endpoint health is in a pending state for several hours](#serverendpoint-pending). |
| Error | Sync session failed with an error. | To resolve this issue, select the **Error** status in the portal to get the error code and remediation steps. If the remediation steps aren't listed in the portal or don't resolve the issue, search for the error code in this document for more guidance. |
| No Activity | The Storage Sync Service didn't receive sync telemetry from this server endpoint in the past two hours. | To resolve this issue, follow the steps in [Troubleshoot Azure File Sync sync group management](file-sync-troubleshoot-sync-group-management.md#server-endpoint-noactivity). |
| Low disk mode | The volume where the server endpoint is located is low on disk space. | To resolve this issue, free disk space on the volume. To learn more about low disk space mode, see [Cloud tiering overview](/azure/storage/file-sync/file-sync-cloud-tiering-overview#low-disk-space-mode). |
| Provisioning canceled | The server endpoint creation failed. Sync isn't operational on this server endpoint.| To resolve this issue, see [Server endpoint creation and deletion errors](file-sync-troubleshoot-sync-group-management.md#server-endpoint-creation-and-deletion-errors). |

> [!NOTE]  
> The server endpoint status (health and activity) refreshes every 15 minutes and is based on the telemetry events that the server sends to the service.

### [Server](#tab/server)

Look at the most recent 9102 event in the telemetry log on the server (in the Event Viewer, go to *Applications and Services Logs\Microsoft\FileSync\Agent\Telemetry*). This event is logged once a sync session completes. `SyncDirection` tells you if this session was an upload or download. If the `HResult` is 0, the sync session was successful. A non-zero `HResult` means that there was an error during sync. See the following section for a list of common errors. If the `PerItemErrorCount` is greater than 0, some files or folders didn't sync properly. It's possible to have an `HResult` of 0 but a `PerItemErrorCount` that's greater than 0.

Here's an example of a successful upload. For the sake of brevity, only some of the values contained in each 9102 event are listed.

```output
Replica Sync session completed.
SyncDirection: Upload,
HResult: 0, 
SyncFileCount: 2, SyncDirectoryCount: 0,
AppliedFileCount: 2, AppliedDirCount: 0, AppliedTombstoneCount 0, AppliedSizeBytes: 0.
PerItemErrorCount: 0,
TransferredFiles: 2, TransferredBytes: 0, FailedToTransferFiles: 0, FailedToTransferBytes: 0.
```

Conversely, an unsuccessful upload might look like this:

```output
Replica Sync session completed.
SyncDirection: Upload,
HResult: -2134364065,
SyncFileCount: 0, SyncDirectoryCount: 0, 
AppliedFileCount: 0, AppliedDirCount: 0, AppliedTombstoneCount 0, AppliedSizeBytes: 0.
PerItemErrorCount: 0, 
TransferredFiles: 0, TransferredBytes: 0, FailedToTransferFiles: 0, FailedToTransferBytes: 0.
```

Sometimes sync sessions fail overall or have a non-zero `PerItemErrorCount` but still make forward progress, with some files syncing successfully. You can determine progress by looking into the Applied fields (`AppliedFileCount`, `AppliedDirCount`, `AppliedTombstoneCount`, and `AppliedSizeBytes`). These fields describe how much of the session is succeeding. If you see multiple sync sessions in a row that are failing but have an increasing *Applied* count, give sync time to try again before opening a support ticket.

---

### How do I monitor the progress of a current sync session?

### [Portal](#tab/portal1)

Within your sync group, go to the server endpoint properties and look at the **Sync status** section to see the count of files uploaded or downloaded in the current sync session. This status is delayed by about 15 minutes. If your sync session is small enough to be completed within this period, it might not be reported in the portal.

:::image type="content" source="media/file-sync-troubleshoot-sync-errors/serverendpoint-syncstatus.png" alt-text="Screenshot of the server endpoint sync progress in the Azure portal." lightbox="media/file-sync-troubleshoot-sync-errors/serverendpoint-syncstatus.png" border="false":::

> [!NOTE]  
> If the **Estimated completion** is blank, sync hasn't finished counting the number of files in the sync session.

### [Server](#tab/server)

Check the most recent 9302 event in the telemetry log on the server (in the Event Viewer, go to *Applications and Services Logs\Microsoft\FileSync\Agent\Telemetry*). This event shows the state of the current sync session. `TotalItemCount` shows how many files are to sync, `AppliedItemCount` shows the number of files that are synced so far, and `PerItemErrorCount` shows the number of files that fail to sync (see the following section for how to deal with this).

```output
Replica Sync Progress. 
ServerEndpointName: <CI>sename</CI>, SyncGroupName: <CI>sgname</CI>, ReplicaName: <CI>rname</CI>, 
SyncDirection: Upload, CorrelationId: {aaaa0000-bb11-2222-33cc-444444dddddd}. 
AppliedItemCount: 172473, TotalItemCount: 624196. AppliedBytes: 51473711577, 
TotalBytes: 293363829906. 
AreTotalCountsFinal: true. 
PerItemErrorCount: 1006.
```

---

### How do I know if my servers are in sync with each other?

### [Portal](#tab/portal1)

For each server in a sync group, ensure that:

- The timestamps for the **Upload to cloud** and **Download to server** are recent.
- The status is green for both upload and download.
- The **Sync status** section within the server endpoint properties shows very few or no files remaining to sync.
- The **Persistent sync errors** and **Transient sync errors** fields within the server endpoint properties have a count of 0.

### [Server](#tab/server)

Check the completed sync sessions, which are marked by 9102 events in the telemetry event log for each server (in the Event Viewer, go to *Applications and Services Logs\Microsoft\FileSync\Agent\Telemetry*).

1. On any given server, ensure the latest upload and download sessions completed successfully.

    To check this, verify that the `HResult` and `PerItemErrorCount` are 0 for both upload and download (the `SyncDirection` field indicates if a given session is an upload or download session). If you don't see a recently completed sync session, a sync session is likely in progress. This condition is expected if you just added or modified a large amount of data.

1. When a server is fully up to date with the cloud and has no changes to sync in either direction, you see empty sync sessions. These sessions are indicated by upload and download events in which all the Sync* fields (`SyncFileCount`, `SyncDirCount`, `SyncTombstoneCount`, and `SyncSizeBytes`) are zero, meaning there was nothing to sync. These empty sync sessions might not occur on high-churn servers as there's always something new to sync. If there's no sync activity, they should occur every 30 minutes.

1. If all servers are up to date with the cloud, meaning their recent upload and download sessions are empty sync sessions, you can say with reasonable certainty that the system as a whole is in sync.

If you made changes directly in your Azure file share, Azure File Sync doesn't detect these changes until change enumeration runs, which happens once every 24 hours. It's possible that a server will say it's up to date with the cloud when it's in fact missing recent changes made directly in the Azure file share.

---

<a id="how-do-i-see-if-there-are-specific-files-or-folders-that-are-not-syncing"></a>

### How do I see if there are specific files or folders that aren't syncing?

If the **Persistent sync errors** and **Transient sync errors** counts in the portal or `PerItemErrorCount` on the server is greater than 0 for any given sync session, some items are failing to sync. Files and folders can have characteristics that prevent them from syncing. These characteristics can be persistent and require explicit action to resume sync, such as removing unsupported characters from the file or folder name. They can also be transient, meaning the file or folder automatically resumes sync. For example, files with open handles automatically resume sync when the file is closed. When the Azure File Sync engine detects such a problem, it produces an error log that can be parsed to list the items currently not syncing properly.

> [!NOTE]  
> When a sync session is completed, the **Persistent sync errors** and **Transient sync errors** counts in the portal are updated. If a sync session is in progress, wait until the sync session is completed and the **Persistent sync errors** and **Transient sync errors** counts are updated before you investigate the remaining errors.

To see the names of files and directories that are failing to sync, run the *FileSyncErrorsReport.ps1* PowerShell script (located in the agent installation directory of the Azure File Sync agent) or use the `Debug-StorageSyncServer` cmdlet. The `ItemPath` field tells you the location of the file in relation to the root sync directory. For remediation steps, see the list of [common per-item errors](#troubleshooting-per-filedirectory-sync-errors).

To identify files that fail to sync on the server by using the `Debug-StorageSyncServer` cmdlet, run the following PowerShell commands:

```powershell
Import-Module "C:\Program Files\Azure\StorageSyncAgent\StorageSync.Management.ServerCmdlets.dll"
Debug-StorageSyncServer -FileSyncErrorsReport
```

## Resolve Azure File Sync errors by HRESULT and error string

Use the following sections to troubleshoot per-file, per-directory, and sync-session errors. Search for the hexadecimal HRESULT, decimal HRESULT, or error string shown in the Azure portal or event log, and then follow the remediation for that error.

<a id="troubleshooting-per-filedirectory-sync-errors"></a>

### Troubleshoot per-file and per-directory errors by HRESULT

If a file or directory fails to sync due to an error, the system logs an event in the *Microsoft-FileSync-Agent/ItemResults* event log. This section covers common error codes and remediation steps for per-item errors.

> [!NOTE]  
> If a file or directory fails to sync, Azure File Sync waits up to 30 minutes before retrying to sync that item. If no changes are detected within the server endpoint location, Azure File Sync initiates a sync session every 30 minutes. To force a sync session, restart the Storage Sync Agent (*FileSyncSvc*) service or make a change to a file or directory within the server endpoint location.

Find the hexadecimal HRESULT, decimal HRESULT, or error string from the *ItemResults* event log in the following list. Each entry describes the issue and its resolution.

<a id="per-item-error-bad-net-name"></a>

#### ERROR_BAD_NET_NAME: The tiered file on the server isn't accessible.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070043 |
| **HRESULT (decimal)** | -2147024829 |
| **Error string** | ERROR_BAD_NET_NAME |
| **Description** | The tiered file on the server isn't accessible. This issue occurs if the tiered file wasn't recalled before deleting a server endpoint. |
| **Remediation required** | Yes |

See [Tiered files are not accessible on the server](file-sync-troubleshoot-cloud-tiering.md#tiered-files-are-not-accessible-on-the-server).

<a id="per-item-ecs-e-sync-constraint-conflict"></a>

#### ECS_E_SYNC_CONSTRAINT_CONFLICT: The file or directory change can't be synced yet because a dependent folder isn't yet synced.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80207 |
| **HRESULT (decimal)** | -2134375929 |
| **Error string** | ECS_E_SYNC_CONSTRAINT_CONFLICT |
| **Description** | The file or directory change can't be synced yet because a dependent folder isn't yet synced. This item syncs after the dependent changes are synced. |
| **Remediation required** | No |

This error is transient. If it persists for several days, create a support request.

<a id="per-item-ecs-e-sync-constraint-conflict-on-failed-dependee"></a>

#### ECS_E_SYNC_CONSTRAINT_CONFLICT_ON_FAILED_DEPENDEE: The file or directory change can't be synced yet because a dependent folder isn't yet synced.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8028a |
| **HRESULT (decimal)** | -2134375798 |
| **Error string** | ECS_E_SYNC_CONSTRAINT_CONFLICT_ON_FAILED_DEPENDEE |
| **Description** | The file or directory change can't be synced yet because a dependent folder isn't yet synced. This item syncs after the dependent changes are synced. |
| **Remediation required** | No |

This error is transient. If it persists, use the *FileSyncErrorsReport.ps1* PowerShell script to determine why the dependent folder isn't yet synced.

<a id="per-item-ecs-e-sync-item-process-fail-recoverable"></a>

#### ECS_E_SYNC_ITEM_PROCESS_FAIL_RECOVERABLE: The file or directory change can't be synced yet because the item encountered a recoverable failure.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80206 |
| **HRESULT (decimal)** | -2134375930 |
| **Error string** | ECS_E_SYNC_ITEM_PROCESS_FAIL_RECOVERABLE |
| **Description** | The file or directory change can't be synced yet because the item encountered a recoverable failure. |
| **Remediation required** | No |

This error is transient. If it persists for several days, create a support request.

<a id="per-item-ecs-e-sync-constraint-conflict-session-failed"></a>

#### ECS_E_SYNC_CONSTRAINT_CONFLICT_SESSION_FAILED: The file or directory change can't be synced yet because a dependent folder isn't yet synced and the sync session failed.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80284 |
| **HRESULT (decimal)** | -2134375804 |
| **Error string** | ECS_E_SYNC_CONSTRAINT_CONFLICT_SESSION_FAILED |
| **Description** | The file or directory change can't be synced yet because a dependent folder isn't yet synced and the sync session failed. This item syncs after the dependent changes are synced. |
| **Remediation required** | No |

No action is required. If the error persists, investigate the sync session failure.

<a id="per-item-error-invalid-name"></a>

#### ERROR_INVALID_NAME: The file or directory name is invalid.

| Error | Code |
|-|-|
| **HRESULT** | 0x8007007b |
| **HRESULT (decimal)** | -2147024773 |
| **Error string** | ERROR_INVALID_NAME |
| **Description** | The file or directory name is invalid. |
| **Remediation required** | Yes |

Rename the file or directory. For more information, see [Handling unsupported characters](?tabs=portal1%252cazure-portal#handling-unsupported-characters).

<a id="per-item-error-no-unicode-translation"></a>

#### ERROR_NO_UNICODE_TRANSLATION: The file or directory name has unsupported surrogate pair characters.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070459 |
| **HRESULT (decimal)** | -2147023783 |
| **Error string** | ERROR_NO_UNICODE_TRANSLATION |
| **Description** | The file or directory name has unsupported surrogate pair characters. |
| **Remediation required** | Yes |

Rename the file or directory. For more information, see [Handling unsupported characters](?tabs=portal1%252cazure-portal#handling-unsupported-characters).

<a id="per-item-ecs-e-xsmb-rest-incompatibility"></a>

#### ECS_E_XSMB_REST_INCOMPATIBILITY: The file or directory name is invalid.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80255 |
| **HRESULT (decimal)** | -2134375851 |
| **Error string** | ECS_E_XSMB_REST_INCOMPATIBILITY |
| **Description** | The file or directory name is invalid. |
| **Remediation required** | Yes |

Rename the file or directory. For more information, see [Handling unsupported characters](?tabs=portal1%252cazure-portal#handling-unsupported-characters).

<a id="per-item-ecs-e-sync-item-restricted-at-root"></a>

#### ECS_E_SYNC_ITEM_RESTRICTED_AT_ROOT: The specified item name is restricted at the root of the sync share and can't be synchronized.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8026d |
| **HRESULT (decimal)** | -2134375827 |
| **Error string** | ECS_E_SYNC_ITEM_RESTRICTED_AT_ROOT |
| **Description** | The specified item name is restricted at the root of the sync share and can't be synchronized. |
| **Remediation required** | No |

No action is required. For more information, see [File system compatibility](/azure/storage/file-sync/file-sync-planning#file-system-compatibility).

<a id="per-item-ecs-e-sync-file-in-use"></a>

#### ECS_E_SYNC_FILE_IN_USE: The file can't be synced because it's in use.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80018 |
| **HRESULT (decimal)** | -2134376424 |
| **Error string** | ECS_E_SYNC_FILE_IN_USE |
| **Description** | The file can't be synced because it's in use. The file syncs when it's no longer in use. |
| **Remediation required** | No |

No action is required. Azure File Sync creates a temporary Volume Shadow Copy Service (VSS) snapshot once a day on the server to sync files that have open handles.

<a id="per-item-ecs-e-sync-cloud-file-in-use"></a>

#### ECS_E_SYNC_CLOUD_FILE_IN_USE: The cloud file can't be synced because an application holds an open handle to it.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c86013 |
| **HRESULT (decimal)** | -2134351853 |
| **Error string** | ECS_E_SYNC_CLOUD_FILE_IN_USE |
| **Description** | The cloud file can't be synced because an application holds an open handle to it. |
| **Remediation required** | Yes |

Check for open file handles and close them if they're no longer needed by using the [Get-AzStorageFileHandle](/powershell/module/az.storage/get-azstoragefilehandle) and [Close-AzStorageFileHandle](/powershell/module/az.storage/close-azstoragefilehandle) PowerShell cmdlets.

<a id="per-item-ecs-e-concurrency-check-failed"></a>

#### ECS_E_CONCURRENCY_CHECK_FAILED: The file changed, but sync hasn't detected the change yet.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8031d |
| **HRESULT (decimal)** | -2134375651 |
| **Error string** | ECS_E_CONCURRENCY_CHECK_FAILED |
| **Description** | The file changed, but sync hasn't detected the change yet. Sync recovers after it detects the change. |
| **Remediation required** | No |

No action is required.

<a id="per-item-ecs-e-azure-file-path-too-long"></a>

#### ECS_E_AZURE_FILE_PATH_TOO_LONG: The file path is longer than the supported Azure Files path length.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8005f |
| **HRESULT (decimal)** | -2134376353 |
| **Error string** | ECS_E_AZURE_FILE_PATH_TOO_LONG |
| **Description** | The file path is longer than the supported Azure Files path length. |
| **Remediation required** | Yes |

Run the *FileSyncErrorsReport.ps1* PowerShell script in the Azure File Sync agent installation directory to identify failing file paths. Then, use the [ScanUnsupportedChars](https://github.com/Azure-Samples/azure-files-samples/tree/master/ScanUnsupportedChars) script.

<a id="per-item-error-file-not-found"></a>

#### ERROR_FILE_NOT_FOUND: The file was deleted, but sync isn't aware of the change.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070002 |
| **HRESULT (decimal)** | -2147024894 |
| **Error string** | ERROR_FILE_NOT_FOUND |
| **Description** | The file was deleted, but sync isn't aware of the change. |
| **Remediation required** | No |

No action is required. Sync stops logging this error after change detection detects that the file was deleted.

<a id="per-item-error-path-not-found"></a>

#### ERROR_PATH_NOT_FOUND: A file or directory deletion can't be synced because the item was already deleted at the destination, but sync isn't aware of the change.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070003 |
| **HRESULT (decimal)** | -2147024893 |
| **Error string** | ERROR_PATH_NOT_FOUND |
| **Description** | A file or directory deletion can't be synced because the item was already deleted at the destination, but sync isn't aware of the change. |
| **Remediation required** | No |

No action is required. Sync stops logging this error after change detection runs on the destination and detects that the item was deleted.

<a id="per-item-ecs-e-sync-item-skip"></a>

#### ECS_E_SYNC_ITEM_SKIP: The file or directory was skipped but will be synced during the next sync session.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80205 |
| **HRESULT (decimal)** | -2134375931 |
| **Error string** | ECS_E_SYNC_ITEM_SKIP |
| **Description** | The file or directory was skipped but will be synced during the next sync session. If this error occurs during download, the file or directory name is likely invalid. |
| **Remediation required** | No |

No action is required if the error occurs during upload. If the error occurs during download, rename the file or directory. For more information, see [Handling unsupported characters](?tabs=portal1%252cazure-portal#handling-unsupported-characters).

<a id="per-item-error-already-exists"></a>

#### ERROR_ALREADY_EXISTS: A file or directory can't be created because the item already exists at the destination, but sync isn't aware of it.

| Error | Code |
|-|-|
| **HRESULT** | 0x800700b7 |
| **HRESULT (decimal)** | -2147024713 |
| **Error string** | ERROR_ALREADY_EXISTS |
| **Description** | A file or directory can't be created because the item already exists at the destination, but sync isn't aware of it. |
| **Remediation required** | No |

No action is required. Sync stops logging this error after change detection runs on the destination and detects the item.

<a id="per-item-ecs-e-azure-storage-share-size-limit-reached"></a>

#### ECS_E_AZURE_STORAGE_SHARE_SIZE_LIMIT_REACHED: The file can't be synced because the Azure file share limit is reached.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8603e |
| **HRESULT (decimal)** | -2134351810 |
| **Error string** | ECS_E_AZURE_STORAGE_SHARE_SIZE_LIMIT_REACHED |
| **Description** | The file can't be synced because the Azure file share limit is reached. |
| **Remediation required** | Yes |

See [You reached the Azure file share storage limit](?tabs=portal1%252cazure-portal#-2134351810).

<a id="per-item-ecs-e-cannot-create-azure-staged-file"></a>

#### ECS_E_CANNOT_CREATE_AZURE_STAGED_FILE: The file can't be synced because the Azure file share limit is reached.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83008 |
| **HRESULT (decimal)** | -2134364152 |
| **Error string** | ECS_E_CANNOT_CREATE_AZURE_STAGED_FILE |
| **Description** | The file can't be synced because the Azure file share limit is reached. |
| **Remediation required** | Yes |

See [You reached the Azure file share storage limit](?tabs=portal1%252cazure-portal#-2134351810).

<a id="per-item-ecs-e-access-denied-efs"></a>

#### ECS_E_ACCESS_DENIED_EFS: The file is encrypted by an unsupported solution, such as NTFS Encrypting File System (EFS).

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8027c |
| **HRESULT (decimal)** | -2134375812 |
| **Error string** | ECS_E_ACCESS_DENIED_EFS |
| **Description** | The file is encrypted by an unsupported solution, such as NTFS Encrypting File System (EFS). |
| **Remediation required** | Yes |

Decrypt the file and use a supported encryption solution. For more information, see [Encryption](/azure/storage/file-sync/file-sync-planning#encryption).

<a id="per-item-ecs-e-access-denied-dfsrro"></a>

#### ECS_E_ACCESS_DENIED_DFSRRO: The file is in a Distributed File System Replication (DFS-R) read-only replication folder.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80283 |
| **HRESULT (decimal)** | -2134375805 |
| **Error string** | ECS_E_ACCESS_DENIED_DFSRRO |
| **Description** | The file is in a Distributed File System Replication (DFS-R) read-only replication folder. |
| **Remediation required** | Yes |

Azure File Sync doesn't support server endpoints on DFS-R read-only replication folders. For more information, see [Distributed File System (DFS)](/azure/storage/file-sync/file-sync-planning#distributed-file-system-dfs).

<a id="per-item-error-access-denied"></a>

#### ERROR_ACCESS_DENIED: The file has a pending deletion.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070005 |
| **HRESULT (decimal)** | -2147024891 |
| **Error string** | ERROR_ACCESS_DENIED |
| **Description** | The file has a pending deletion. |
| **Remediation required** | No |

No action is required. The file is deleted after all open file handles are closed.

<a id="per-item-ecs-e-azure-authorization-failed"></a>

#### ECS_E_AZURE_AUTHORIZATION_FAILED: The file can't be synced because the storage account firewall and virtual network settings are enabled, and the server doesn't have access to the storage account.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c86044 |
| **HRESULT (decimal)** | -2134351804 |
| **Error string** | ECS_E_AZURE_AUTHORIZATION_FAILED |
| **Description** | The file can't be synced because the storage account firewall and virtual network settings are enabled, and the server doesn't have access to the storage account. |
| **Remediation required** | Yes |

Add the server IP address or virtual network. For more information, see [Configure firewall and virtual network settings](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings).

<a id="per-item-e-unexpected"></a>

#### E_UNEXPECTED: The file can't be synced because of an unexpected error.

| Error | Code |
|-|-|
| **HRESULT** | 0x8000ffff |
| **HRESULT (decimal)** | -2147418113 |
| **Error string** | E_UNEXPECTED |
| **Description** | The file can't be synced because of an unexpected error. |
| **Remediation required** | Maybe |

If the error persists for several days, create a support request.

<a id="per-item-ecs-e-etag-verifcation-failed"></a>

#### ECS_E_ETAG_VERIFCATION_FAILED: The file can't be synced because ETag verification with the target failed.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8308f |
| **HRESULT (decimal)** | -2134364017 |
| **Error string** | ECS_E_ETAG_VERIFCATION_FAILED |
| **Description** | The file can't be synced because ETag verification with the target failed. |
| **Remediation required** | Maybe |

If the error persists for several days, create a support request.

<a id="per-item-error-sharing-violation"></a>

#### ERROR_SHARING_VIOLATION: The file can't be synced because it's in use.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070020 |
| **HRESULT (decimal)** | -2147024864 |
| **Error string** | ERROR_SHARING_VIOLATION |
| **Description** | The file can't be synced because it's in use. The file syncs when it's no longer in use. |
| **Remediation required** | No |

No action is required.

<a id="per-item-ecs-e-sync-oplock-broken"></a>

#### ECS_E_SYNC_OPLOCK_BROKEN: The file changed during sync and must be synced again.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80017 |
| **HRESULT (decimal)** | -2134376425 |
| **Error string** | ECS_E_SYNC_OPLOCK_BROKEN |
| **Description** | The file changed during sync and must be synced again. |
| **Remediation required** | No |

No action is required.

<a id="per-item-error-crc"></a>

#### ERROR_CRC: The file can't be synced because of a cyclic redundancy check (CRC) error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070017 |
| **HRESULT (decimal)** | -2147024873 |
| **Error string** | ERROR_CRC |
| **Description** | The file can't be synced because of a cyclic redundancy check (CRC) error. This error can occur if a tiered file wasn't recalled before deleting a server endpoint or if the file is corrupt. |
| **Remediation required** | Yes |

See [Tiered files are not accessible on the server](file-sync-troubleshoot-cloud-tiering.md#tiered-files-are-not-accessible-on-the-server) to remove orphaned tiered files. If the error continues after you remove orphaned tiered files, run [chkdsk](/windows-server/administration/windows-commands/chkdsk) on the volume.

<a id="per-item-error-file-invalid"></a>

#### ERROR_FILE_INVALID: The file can't be synced because it's no longer valid.

| Error | Code |
|-|-|
| **HRESULT** | 0x800703ee |
| **HRESULT (decimal)** | -2147023890 |
| **Error string** | ERROR_FILE_INVALID |
| **Description** | The file can't be synced because it's no longer valid. This error typically occurs if the file is tiered and orphaned. |
| **Remediation required** | Yes |

If the file is tiered, see [Tiered files are not accessible on the server](file-sync-troubleshoot-cloud-tiering.md#tiered-files-are-not-accessible-on-the-server) to remove orphaned tiered files.

<a id="per-item-error-file-corrupt"></a>

#### ERROR_FILE_CORRUPT: The file or directory is corrupted and unreadable.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070570 |
| **HRESULT (decimal)** | -2147023504 |
| **Error string** | ERROR_FILE_CORRUPT |
| **Description** | The file or directory is corrupted and unreadable. |
| **Remediation required** | Yes |

Run [chkdsk](/windows-server/administration/windows-commands/chkdsk) on the volume.

<a id="per-item-ecs-e-sync-conflict-name-exists"></a>

#### ECS_E_SYNC_CONFLICT_NAME_EXISTS: The file can't be synced because the maximum number of conflict files was reached.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80200 |
| **HRESULT (decimal)** | -2134375936 |
| **Error string** | ECS_E_SYNC_CONFLICT_NAME_EXISTS |
| **Description** | The file can't be synced because the maximum number of conflict files was reached. Azure File Sync supports 100 conflict files per file. |
| **Remediation required** | Yes |

Reduce the number of conflict files. The file syncs after the number of conflict files is less than 100. For more information, see [Azure File Sync FAQ](/azure/storage/files/storage-files-faq?toc=/azure/storage/filesync/toc.json#afs-conflict-resolution).

<a id="per-item-ecs-e-directory-rename-failed"></a>

#### ECS_E_DIRECTORY_RENAME_FAILED: A directory can't be renamed because files or folders in the directory have open handles.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8027d |
| **HRESULT (decimal)** | -2134375811 |
| **Error string** | ECS_E_DIRECTORY_RENAME_FAILED |
| **Description** | A directory can't be renamed because files or folders in the directory have open handles. |
| **Remediation required** | No |

No action is required. The directory is renamed after all open file handles in the directory are closed.

<a id="per-item-error-bad-file-type"></a>

#### ERROR_BAD_FILE_TYPE: The tiered file on the server isn't accessible because it references a version of the file that no longer exists in the Azure file share.

| Error | Code |
|-|-|
| **HRESULT** | 0x800700de |
| **HRESULT (decimal)** | -2147024674 |
| **Error string** | ERROR_BAD_FILE_TYPE |
| **Description** | The tiered file on the server isn't accessible because it references a version of the file that no longer exists in the Azure file share. |
| **Remediation required** | Yes |

This issue can occur if the tiered file was restored from a Windows Server backup. Restore the file from an Azure file share snapshot.

<a id="per-item-ecs-e-data-transfer-blocked"></a>

#### ECS_E_DATA_TRANSFER_BLOCKED: The file caused persistent sync errors and is blocked from sync until the retry interval is reached.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80065 |
| **HRESULT (decimal)** | -2134376347 |
| **Error string** | ECS_E_DATA_TRANSFER_BLOCKED |
| **Description** | The file caused persistent sync errors and is blocked from syncing until the retry interval is reached. |
| **Remediation required** | No |

No action is required. The file is retried after 24 hours. If the error persists for several days, create a support request.

<a id="per-item-ecs-e-sync-invalid-staged-file"></a>

#### ECS_E_SYNC_INVALID_STAGED_FILE: A file transfer error occurred.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80203 |
| **HRESULT (decimal)** | -2134375933 |
| **Error string** | ECS_E_SYNC_INVALID_STAGED_FILE |
| **Description** | A file transfer error occurred. The service retries the transfer later. |
| **Remediation required** | No |

No action is required. This error resolves automatically. If it persists for several days, create a support request.

<a id="per-item-ecs-e-sync-constraint-conflict-cyclic-dependency"></a>

#### ECS_E_SYNC_CONSTRAINT_CONFLICT_CYCLIC_DEPENDENCY: The sync session timed out.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8027f |
| **HRESULT (decimal)** | -2134375809 |
| **Error string** | ECS_E_SYNC_CONSTRAINT_CONFLICT_CYCLIC_DEPENDENCY |
| **Description** | The sync session timed out. |
| **Remediation required** | No |

No action is required. This error resolves automatically. If it persists for several days, create a support request.

<a id="per-item-error-bad-netpath"></a>

#### ERROR_BAD_NETPATH: The network path wasn't found.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070035 |
| **HRESULT (decimal)** | -2147024843 |
| **Error string** | ERROR_BAD_NETPATH |
| **Description** | The network path wasn't found. |
| **Remediation required** | No |

No action is required. This error resolves automatically. If it persists for several days, create a support request.

<a id="per-item-error-file-read-only"></a>

#### ERROR_FILE_READ_ONLY: The specified file is read-only.

| Error | Code |
|-|-|
| **HRESULT** | 0x80071779 |
| **HRESULT (decimal)** | -2147018887 |
| **Error string** | ERROR_FILE_READ_ONLY |
| **Description** | The specified file is read-only. |
| **Remediation required** | Maybe |

If the error persists for more than a day, create a support request.

<a id="per-item-error-invalid-handle"></a>

#### ERROR_INVALID_HANDLE: An internal error occurred.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070006 |
| **HRESULT (decimal)** | -2147024890 |
| **Error string** | ERROR_INVALID_HANDLE |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

If the error persists for more than a day, create a support request.

<a id="per-item-error-not-supported"></a>

#### ERROR_NOT_SUPPORTED: The tiered file is likely orphaned and can't be uploaded.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070032 |
| **HRESULT (decimal)** | -2147024846 |
| **Error string** | ERROR_NOT_SUPPORTED |
| **Description** | The tiered file is likely orphaned and can't be uploaded. |
| **Remediation required** | Maybe |

No remediation is currently documented for this error.

<a id="per-item-error-delete-pending"></a>

#### ERROR_DELETE_PENDING: The file can't be opened because it's being deleted.

| Error | Code |
|-|-|
| **HRESULT** | 0x8007012f |
| **HRESULT (decimal)** | -2147024593 |
| **Error string** | ERROR_DELETE_PENDING |
| **Description** | The file can't be opened because it's being deleted. |
| **Remediation required** | No |

This error should resolve automatically. If it doesn't, check for open file handles and close them if they're no longer needed by using the [Get-AzStorageFileHandle](/powershell/module/az.storage/get-azstoragefilehandle) and [Close-AzStorageFileHandle](/powershell/module/az.storage/close-azstoragefilehandle) PowerShell cmdlets.

<a id="per-item-sync-e-item-must-exist"></a>

#### SYNC_E_ITEM_MUST_EXIST: An internal error occurred.

| Error | Code |
|-|-|
| **HRESULT** | 0x80041007 |
| **HRESULT (decimal)** | -2147217401 |
| **Error string** | SYNC_E_ITEM_MUST_EXIST |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

If the error persists for more than a day, create a support request.

<a id="per-item-ecs-e-sync-initial-scan-completed"></a>

#### ECS_E_SYNC_INITIAL_SCAN_COMPLETED: The sync session failed because the initial enumeration completed.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80293 |
| **HRESULT (decimal)** | -2134375789 |
| **Error string** | ECS_E_SYNC_INITIAL_SCAN_COMPLETED |
| **Description** | The sync session failed because the initial enumeration completed. The next session covers the full namespace. |
| **Remediation required** | No |

No action is required. This error resolves automatically. If it persists for several days, create a support request.

<a id="per-item-ecs-e-sync-custom-metadata-version-not-supported"></a>

#### ECS_E_SYNC_CUSTOM_METADATA_VERSION_NOT_SUPPORTED: The sync database has custom metadata with a version that's higher than the supported version.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80342 |
| **HRESULT (decimal)** | -2134375614 |
| **Error string** | ECS_E_SYNC_CUSTOM_METADATA_VERSION_NOT_SUPPORTED |
| **Description** | The sync database has custom metadata with a version that's higher than the supported version. |
| **Remediation required** | Yes |

Upgrade the Azure File Sync agent to the latest version. If the error persists after the upgrade, create a support request.

<a id="per-item-ecs-e-azure-file-share-file-not-found"></a>

#### ECS_E_AZURE_FILE_SHARE_FILE_NOT_FOUND: The specified Azure file wasn't found in the file share.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8604b |
| **HRESULT (decimal)** | -2134351797 |
| **Error string** | ECS_E_AZURE_FILE_SHARE_FILE_NOT_FOUND |
| **Description** | The specified Azure file wasn't found in the file share. The file might have been deleted before sync detected the change. |
| **Remediation required** | No |

No action is required. Sync stops logging this error after change detection detects that the file was deleted.

<a id="per-item-ecs-e-sync-unprocessable-item-reparsepoint"></a>

#### ECS_E_SYNC_UNPROCESSABLE_ITEM_REPARSEPOINT: The item can't be synced because it contains a reparse point.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80201 |
| **HRESULT (decimal)** | -2134375935 |
| **Error string** | ECS_E_SYNC_UNPROCESSABLE_ITEM_REPARSEPOINT |
| **Description** | The item can't be synced because it contains a reparse point. |
| **Remediation required** | Yes |

Remove the reparse point or replace it with regular file content, and then try syncing again.

<a id="per-item-ecs-e-item-path-component-has-trailing-dot"></a>

#### ECS_E_ITEM_PATH_COMPONENT_HAS_TRAILING_DOT: The item can't be synced because one of its path components has trailing periods.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80362 |
| **HRESULT (decimal)** | -2134375582 |
| **Error string** | ECS_E_ITEM_PATH_COMPONENT_HAS_TRAILING_DOT |
| **Description** | The item can't be synced because one of its path components has trailing periods. |
| **Remediation required** | Yes |

Rename the item by removing trailing periods from the path.

<a id="per-item-ecs-e-sync-item-skip-constraint-conflict-not-allowed"></a>

#### ECS_E_SYNC_ITEM_SKIP_CONSTRAINT_CONFLICT_NOT_ALLOWED: A constraint conflict was detected but couldn't be reported, so the item is skipped.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8024e |
| **HRESULT (decimal)** | -2134375858 |
| **Error string** | ECS_E_SYNC_ITEM_SKIP_CONSTRAINT_CONFLICT_NOT_ALLOWED |
| **Description** | A constraint conflict was detected but couldn't be reported, so the item is skipped. |
| **Remediation required** | Maybe |

If the error persists, create a support request.

<a id="per-item-ecs-e-sync-item-reconciliation-skip"></a>

#### ECS_E_SYNC_ITEM_RECONCILIATION_SKIP: A file or directory was skipped while sync rebuilt the sync client metadata.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80208 |
| **HRESULT (decimal)** | -2134375928 |
| **Error string** | ECS_E_SYNC_ITEM_RECONCILIATION_SKIP |
| **Description** | A file or directory was skipped while sync rebuilt the sync client metadata. The item is synchronized during the next full sync attempt. |
| **Remediation required** | Maybe |

If the error persists for several days, create a support request.

<a id="handling-unsupported-characters"></a>

### Resolve Azure File Sync errors caused by unsupported characters

[Azure File Sync agent v17](https://support.microsoft.com/help/5023053) supports all characters that the [NTFS file system](/windows/win32/fileio/naming-a-file) supports, except for invalid surrogate pairs.

If the portal or *FileSyncErrorsReport.ps1* PowerShell script shows per-item sync errors (error code 0x8007007b, 0x80c80255, or 0x80070459) due to unsupported characters, check whether Azure File Sync agent v17 is installed on the server. If agent v17 is installed and files still fail to sync due to invalid characters, use the [ScanUnsupportedChars](https://github.com/Azure-Samples/azure-files-samples/tree/master/ScanUnsupportedChars) script to rename files that contain unsupported characters.

### Troubleshoot sync-session errors by HRESULT

This section covers common error codes and remediation steps when a sync session fails with an error.

<a id="-2147023673"></a>

#### ERROR_CANCELLED: The sync session was canceled.

| Error | Code |
|-|-|
| **HRESULT** | 0x800704c7 |
| **HRESULT (decimal)** | -2147023673 |
| **Error string** | ERROR_CANCELLED |
| **Description** | The sync session was canceled. |
| **Remediation required** | No |

Sync sessions might fail for various reasons including the server being restarted or updated, VSS snapshots, and more. Although this error looks like it requires follow-up, it's safe to ignore this error unless it persists over a period of several hours.

<a id="-2134375780"></a>

#### ECS_E_SYNC_CANCELLED_BY_VSS: The file sync session was canceled by the volume snapshot sync session that runs once a day to sync files with open handles.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8029c |
| **HRESULT (decimal)** | -2134375780 |
| **Error string** | ECS_E_SYNC_CANCELLED_BY_VSS |
| **Description** | The file sync session was canceled by the volume snapshot sync session that runs once a day to sync files with open handles. |
| **Remediation required** | No |

No action required. Azure File Sync has a scheduled task (VssSyncScheduledTask) that runs once a day on the server to sync files that are in use. When this scheduled task starts, it cancels the current upload sync session (resulting in the 0x80c8029c error code), creates a VSS snapshot, and starts a new upload sync session that uses the VSS snapshot.

<a id="-2147012889"></a>

#### WININET_E_NAME_NOT_RESOLVED and related errors: A connection with the service couldn't be established.

| Error | Code |
|-|-|
| **HRESULT** | 0x80072ee7 |
| **HRESULT (decimal)** | -2147012889 |
| **Error string** | WININET_E_NAME_NOT_RESOLVED |
| **Description** | A connection with the service couldn't be established. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83081 |
| **HRESULT (decimal)** | -2134364031 |
| **Error string** | ECS_E_HTTP_CLIENT_CONNECTION_ERROR |
| **Description** | A connection with the service couldn't be established. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8309a |
| **HRESULT (decimal)** | -2134364006 |
| **Error string** | ECS_E_AZURE_STORAGE_REMOTE_NAME_NOT_RESOLVED |
| **Description** | A connection with the service couldn't be established. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0xc00000c4 |
| **HRESULT (decimal)** | -1073741628 |
| **Error string** | UNEXPECTED_NETWORK_ERROR |
| **Description** | A connection with the service couldn't be established. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80072ee2 |
| **HRESULT (decimal)** | -2147012894 |
| **Error string** | WININET_E_TIMEOUT |
| **Description** | A connection with the service couldn't be established. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80072EFE |
| **HRESULT (decimal)** | -2147012866 |
| **Error string** | WININET_E_CONNECTION_ABORTED |
| **Description** | A connection with the service couldn't be established. |
| **Remediation required** | Yes |

This error can occur whenever the Azure File Sync service is inaccessible from the server. You can troubleshoot this error by working through the following steps:

1. Verify the Windows service *FileSyncSvc.exe* isn't blocked by your firewall.

1. Verify that port 443 is open to outgoing connections to the Azure File Sync service. You can do this with the `Test-NetConnection` cmdlet. The URL for the `<azure-file-sync-endpoint>` placeholder can be found in the [Azure File Sync proxy and firewall settings](/azure/storage/file-sync/file-sync-firewall-and-proxy#firewall) article.

    ```powershell
    Test-NetConnection -ComputerName <azure-file-sync-endpoint> -Port 443
    ```

1. Ensure that the proxy configuration is set as anticipated. You can check this configuration with the `Get-StorageSyncProxyConfiguration` cmdlet. For more information about configuring the proxy configuration for Azure File Sync, see [Azure File Sync proxy and firewall settings](/azure/storage/file-sync/file-sync-firewall-and-proxy#firewall).

    ```powershell
    $agentPath = "C:\Program Files\Azure\StorageSyncAgent"
    Import-Module "$agentPath\StorageSync.Management.ServerCmdlets.dll"
    Get-StorageSyncProxyConfiguration
    ```

1. Use the `Test-StorageSyncNetworkConnectivity` cmdlet to check network connectivity to the service endpoints. To learn more, see [Test network connectivity to service endpoints](/azure/storage/file-sync/file-sync-firewall-and-proxy#test-network-connectivity-to-service-endpoints).

1. Contact your network administrator for additional assistance troubleshooting network connectivity.

> [!NOTE]  
> Once network connectivity to the Azure File Sync service is restored, sync might not resume immediately. By default, Azure File Sync initiates a sync session every 30 minutes if no changes are detected within the server endpoint location. To force a sync session, restart the Storage Sync Agent (FileSyncSvc) service or make a change to a file or directory within the server endpoint location.

<a id="-2134376372"></a>

#### ECS_E_USER_REQUEST_THROTTLED: The user request was throttled by the service.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8004c |
| **HRESULT (decimal)** | -2134376372 |
| **Error string** | ECS_E_USER_REQUEST_THROTTLED |
| **Description** | The user request was throttled by the service. |
| **Remediation required** | No |

No action is required; the server will try again. If this error persists for several hours, create a support request.

<a id="-2134364160"></a>

#### ECS_E_OPERATION_ABORTED: Sync failed because the operation was aborted

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83000 |
| **HRESULT (decimal)** | -2134364160 |
| **Error string** | ECS_E_OPERATION_ABORTED |
| **Description** | Sync failed because the operation was aborted |
| **Remediation required** | No |

No action is required. If this error persists for several hours, create a support request.

<a id="-2134364019"></a>

#### ECS_E_REQUEST_CANCELLED_EXTERNALLY and related errors: The operation was cancelled.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8308d |
| **HRESULT (decimal)** | -2134364019 |
| **Error string** | ECS_E_REQUEST_CANCELLED_EXTERNALLY |
| **Description** | The operation was cancelled. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x8013153b |
| **HRESULT (decimal)** | -2146233029 |
| **Error string** | COR_E_OPERATIONCANCELED |
| **Description** | The operation was cancelled. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134364043"></a>

#### ECS_E_SYNC_BLOCKED_ON_CHANGE_DETECTION_POST_RESTORE: Sync is blocked until change detection completes post restore

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83075 |
| **HRESULT (decimal)** | -2134364043 |
| **Error string** | ECS_E_SYNC_BLOCKED_ON_CHANGE_DETECTION_POST_RESTORE |
| **Description** | Sync is blocked until change detection completes post restore |
| **Remediation required** | No |

No action is required. When a file or file share (cloud endpoint) is restored using Azure Backup, sync is blocked until change detection completes on the Azure file share. Change detection immediately runs once the restore is complete and the duration is based on the number of files in the file share.

<a id="-2134364072"></a>

#### ECS_E_SYNC_BLOCKED_ON_RESTORE: Sync is blocked on the folder due to a pause initiated as part of restore on sync folder.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83058 |
| **HRESULT (decimal)** | -2134364072 |
| **Error string** |    ECS_E_SYNC_BLOCKED_ON_RESTORE |
| **Description** | Sync is blocked on the folder due to a pause initiated as part of restore on sync folder. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2147216747"></a>

#### SYNC_E_METADATA_INVALID_OPERATION: Sync failed because the sync database was unloaded.

| Error | Code |
|-|-|
| **HRESULT** | 0x80041295 |
| **HRESULT (decimal)** | -2147216747 |
| **Error string** | SYNC_E_METADATA_INVALID_OPERATION |
| **Description** | Sync failed because the sync database was unloaded. |
| **Remediation required** | No |

This error typically happens when a backup application creates a VSS snapshot and the sync database is unloaded. If this error persists for several hours, create a support request.

<a id="-2134364065"></a>

#### ECS_E_EXTERNAL_STORAGE_ACCOUNT_AUTHORIZATION_FAILED and related errors: Sync can't access the Azure file share specified in the cloud endpoint.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8305f |
| **HRESULT (decimal)** | -2134364065 |
| **Error string** | ECS_E_EXTERNAL_STORAGE_ACCOUNT_AUTHORIZATION_FAILED |
| **Description** | Sync can't access the Azure file share specified in the cloud endpoint. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c86053 |
| **HRESULT (decimal)** | -2134351789 |
| **Error string** | ECS_E_AZURE_FILE_SHARE_NOT_ACCESSIBLE |
| **Description** | Sync can't access the Azure file share specified in the cloud endpoint. |
| **Remediation required** | Yes |

This error occurs because the Azure File Sync agent can't access the Azure file share. The Azure file share or the storage account hosting it might no longer exist. Troubleshoot this error by working through the following steps:

1. [Verify the storage account exists.](#troubleshoot-storage-account)
2. [Ensure the Azure file share exists.](#troubleshoot-azure-file-share)
3. [Ensure Azure File Sync has access to the storage account.](#troubleshoot-rbac)
4. Verify the **SMB security settings** on the storage account are allowing **SMB 3.1.1** protocol version, **NTLM v2** authentication, and **AES-128-GCM** encryption. To check the SMB security settings on the storage account, see [SMB security settings](/azure/storage/files/files-smb-protocol#smb-security-settings).
5. [Verify the firewall and virtual network settings on the storage account are configured properly (if enabled)](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings).

<a id="-2134351804"></a>

#### ECS_E_AZURE_AUTHORIZATION_FAILED: Sync failed because the request isn't authorized to perform this operation.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c86044 |
| **HRESULT (decimal)** | -2134351804 |
| **Error string** | ECS_E_AZURE_AUTHORIZATION_FAILED |
| **Description** | Sync failed because the request isn't authorized to perform this operation. |
| **Remediation required** | Yes |

This error occurs because the Azure File Sync agent isn't authorized to access the Azure file share. Troubleshoot this error by working through the following steps:

1. [Verify the storage account exists.](#troubleshoot-storage-account)
2. [Ensure the Azure file share exists.](#troubleshoot-azure-file-share)
3. [Verify the firewall and virtual network settings on the storage account are configured properly (if enabled)](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings).
4. [Ensure Azure File Sync has access to the storage account.](#troubleshoot-rbac)

<a id="-2134364064"></a><a id="cannot-resolve-storage"></a>

#### ECS_E_STORAGE_ACCOUNT_NAME_UNRESOLVED: The storage account name used couldn't be resolved.

| Error | Code |
|-|-|
| **HRESULT** | 0x80C83060 |
| **HRESULT (decimal)** | -2134364064 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_NAME_UNRESOLVED |
| **Description** | The storage account name used couldn't be resolved. |
| **Remediation required** | Yes |

1. Check that you can resolve the storage DNS name from the server.

    ```powershell
    Test-NetConnection -ComputerName <storage-account-name>.file.core.windows.net -Port 443
    ```

2. [Verify the storage account exists.](#troubleshoot-storage-account)
3. [Verify the firewall and virtual network settings on the storage account are configured properly (if enabled)](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings).

> [!NOTE]  
> Once network connectivity to the Azure File Sync service is restored, sync might not resume immediately. By default, Azure File Sync initiates a sync session every 30 minutes if no changes are detected within the server endpoint location. To force a sync session, restart the Storage Sync Agent (FileSyncSvc) service or make a change to a file or directory within the server endpoint location.

<a id="-2134364022"></a><a id="storage-unknown-error"></a>

#### ECS_E_STORAGE_ACCOUNT_UNKNOWN_ERROR: An unknown error occurred while accessing the storage account.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8308a |
| **HRESULT (decimal)** | -2134364022 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_UNKNOWN_ERROR |
| **Description** | An unknown error occurred while accessing the storage account. |
| **Remediation required** | Yes |

1. [Verify the storage account exists.](#troubleshoot-storage-account)
2. [Verify the firewall and virtual network settings on the storage account are configured properly (if enabled)](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings).

<a id="-2134364014"></a>

#### ECS_E_STORAGE_ACCOUNT_LOCKED: Sync failed due to storage account locked.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83092 |
| **HRESULT (decimal)** | -2134364014 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_LOCKED |
| **Description** | Sync failed due to storage account locked. |
| **Remediation required** | Yes |

This error occurs because the storage account has a read-only [resource lock](/azure/azure-resource-manager/management/lock-resources). To resolve this issue, remove the read-only resource lock on the storage account.

<a id="-1906441138"></a>

#### JET_errWriteConflict: Sync failed due to a problem with the sync database.

| Error | Code |
|-|-|
| **HRESULT** | 0x8e5e044e |
| **HRESULT (decimal)** | -1906441138 |
| **Error string** | JET_errWriteConflict |
| **Description** | Sync failed due to a problem with the sync database. |
| **Remediation required** | Yes |

This error happens when there's a problem with the internal database used by Azure File Sync. When this issue occurs, create a support request and Microsoft will contact you to help resolve this issue.

<a id="-2134364053"></a>

#### ECS_E_AGENT_VERSION_BLOCKED: The Azure File Sync agent version installed on the server isn't supported.

| Error | Code |
|-|-|
| **HRESULT** | 0x80C8306B |
| **HRESULT (decimal)** | -2134364053 |
| **Error string** | ECS_E_AGENT_VERSION_BLOCKED |
| **Description** | The Azure File Sync agent version installed on the server isn't supported. |
| **Remediation required** | Yes |

This error occurs if the Azure File Sync agent version installed on the server isn't supported. To resolve this issue, [upgrade](/azure/storage/file-sync/file-sync-release-notes#azure-file-sync-agent-update-policy) to a [supported agent version](/azure/storage/file-sync/file-sync-release-notes#supported-versions).

<a id="-2134351810"></a>

#### ECS_E_AZURE_STORAGE_SHARE_SIZE_LIMIT_REACHED and related errors: You reached the Azure file share storage limit.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8603e |
| **HRESULT (decimal)** | -2134351810 |
| **Error string** | ECS_E_AZURE_STORAGE_SHARE_SIZE_LIMIT_REACHED |
| **Description** | You reached the Azure file share storage limit. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80249 |
| **HRESULT (decimal)** | -2134375863 |
| **Error string** | ECS_E_NOT_ENOUGH_REMOTE_STORAGE |
| **Description** | You reached the Azure file share storage limit. |
| **Remediation required** | Yes |

Sync sessions fail with either of these errors when the Azure file share storage limit is reached. This limit can happen if a quota is applied for an Azure file share or if the usage exceeds the limits for an Azure file share. For more information, see the [current limits for an Azure file share](/azure/storage/files/storage-files-scale-targets?toc=/azure/storage/filesync/toc.json).

1. Go to the sync group within the Storage Sync Service.
2. Select the cloud endpoint within the sync group.
3. Note the Azure file share name in the opened pane. Select the file share name to open the file share settings page in the storage account.

    :::image type="content" source="media/file-sync-troubleshoot-sync-errors/cloud-endpoint-detail.png" alt-text="Screenshot of the cloud endpoint detail pane with a link to the file share." lightbox="media/file-sync-troubleshoot-sync-errors/cloud-endpoint-detail.png":::

4. Select the file share to get the details on the **Overview** page.
5. Select **Edit quota** to verify the file share quota. Unless you specify an alternate quota, the quota matches the [maximum size of the Azure file share](/azure/storage/files/storage-files-scale-targets?toc=/azure/storage/filesync/toc.json).

    :::image type="content" source="media/file-sync-troubleshoot-sync-errors/edit-quota.png" alt-text="Screenshot of the Azure file share properties with the Edit quota option." lightbox="media/file-sync-troubleshoot-sync-errors/edit-quota.png":::

6. If the file share has a quota, remove it so that sync can progress. In the **Edit quota** pane, select **Set to maximum**, and then select **OK**.

If the file share is still full after you remove the quota (the used capacity equals the [maximum size of the Azure file share](/azure/storage/files/storage-files-scale-targets?toc=/azure/storage/filesync/toc.json)), free up space on the file share. One possible way to fix this issue is to make each subfolder of the current server endpoint into its own server endpoint in their own separate sync groups. This way each subfolder syncs to individual Azure file shares.

<a id="-2134351824"></a>

#### ECS_E_AZURE_FILE_SHARE_NOT_FOUND: The Azure file share can't be found.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c86030 |
| **HRESULT (decimal)** | -2134351824 |
| **Error string** | ECS_E_AZURE_FILE_SHARE_NOT_FOUND |
| **Description** | The Azure file share can't be found. |
| **Remediation required** | Yes |

This error happens when the Azure file share isn't accessible. To troubleshoot:

1. [Verify the storage account exists.](#troubleshoot-storage-account)
2. [Ensure the Azure file share exists.](#troubleshoot-azure-file-share)
3. Verify the **SMB security settings** on the storage account are allowing **SMB 3.1.1** protocol version, **NTLM v2** authentication, and **AES-128-GCM** encryption. To check the SMB security settings on the storage account, see [SMB security settings](/azure/storage/files/files-smb-protocol#smb-security-settings).

If the Azure file share was deleted, you need to create a new file share and then recreate the sync group.

<a id="-2134364042"></a>

#### ECS_E_SYNC_BLOCKED_ON_SUSPENDED_SUBSCRIPTION: Sync is paused while this Azure subscription is suspended.

| Error | Code |
|-|-|
| **HRESULT** | 0x80C83076 |
| **HRESULT (decimal)** | -2134364042 |
| **Error string** | ECS_E_SYNC_BLOCKED_ON_SUSPENDED_SUBSCRIPTION |
| **Description** | Sync is paused while this Azure subscription is suspended. |
| **Remediation required** | Yes |

This error happens when the Azure subscription is suspended. Sync is reenabled when the Azure subscription is restored. See [Why is my Azure subscription disabled and how do I reactivate it?](/azure/cost-management-billing/manage/subscription-disabled) for more information.

<a id="-2134375618"></a>

#### ECS_E_SERVER_BLOCKED_BY_NETWORK_ACL: The storage account has a firewall or virtual networks configured.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8033e |
| **HRESULT (decimal)** | -2134375618 |
| **Error string** | ECS_E_SERVER_BLOCKED_BY_NETWORK_ACL |
| **Description** | The storage account has a firewall or virtual networks configured. |
| **Remediation required** | Yes |

This error happens when the Azure file share is inaccessible because of a storage account firewall or because the storage account belongs to a virtual network. Verify the firewall and virtual network settings on the storage account are configured properly. For more information, see [Configure firewall and virtual network settings](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal%2Cproactive-portal#optional-configure-firewall-and-virtual-network-settings).

<a id="-2134375911"></a>

#### ECS_E_SYNC_METADATA_WRITE_LOCK_TIMEOUT and related errors: Sync failed due to a problem with the sync database.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80219 |
| **HRESULT (decimal)** | -2134375911 |
| **Error string** | ECS_E_SYNC_METADATA_WRITE_LOCK_TIMEOUT |
| **Description** | Sync failed due to a problem with the sync database. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83044 |
| **HRESULT (decimal)** | -2134364092 |
| **Error string** | ECS_E_SYNC_METADATA_WRITE_LOCK_TIMEOUT_SERVICEUNAVAILABLE |
| **Description** | Sync failed due to a problem with the sync database. |
| **Remediation required** | No |

These errors usually resolve themselves. They can occur if there are:

- A high number of file changes across the servers in the sync group.
- A large number of errors on individual files and directories.

If this error persists for longer than a few hours, create a support request.

<a id="-2134375905"></a>

#### ECS_E_SYNC_METADATA_IO_BUSY: The sync database encountered a storage busy IO error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8021f |
| **HRESULT (decimal)** | -2134375905 |
| **Error string** | ECS_E_SYNC_METADATA_IO_BUSY |
| **Description** | The sync database encountered a storage busy IO error. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134375906"></a>

#### ECS_E_SYNC_METADATA_IO_TIMEOUT: The sync database encountered an IO timeout.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8021e |
| **HRESULT (decimal)** | -2134375906 |
| **Error string** | ECS_E_SYNC_METADATA_IO_TIMEOUT |
| **Description** | The sync database encountered an IO timeout. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134375904"></a>

#### ECS_E_SYNC_METADATA_IO_ERROR: The sync database encountered an IO error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80220 |
| **HRESULT (decimal)** | -2134375904 |
| **Error string** | ECS_E_SYNC_METADATA_IO_ERROR |
| **Description** | The sync database encountered an IO error. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2147020504"></a>

#### ERROR_INVALID_REPARSE_DATA: Sync failed because the data is corrupted and unreadable.

| Error | Code |
|-|-|
| **HRESULT** | 0x80071128 |
| **HRESULT (decimal)** | -2147020504 |
| **Error string** | ERROR_INVALID_REPARSE_DATA |
| **Description** | Sync failed because the data is corrupted and unreadable. |
| **Remediation required** | Yes |

This error occurs if there's file system corruption on the NTFS volume where the server endpoint is located. To resolve this error, run [chkdsk](/windows-server/administration/windows-commands/chkdsk?tabs=event-viewer) on the volume.

<a id="-2147020503"></a>

#### ERROR_REPARSE_TAG_INVALID: Sync failed because the tag present in the reparse point buffer is invalid.

| Error | Code |
|-|-|
| **HRESULT** | 0x80071129 |
| **HRESULT (decimal)** | -2147020503 |
| **Error string** | ERROR_REPARSE_TAG_INVALID |
| **Description** | Sync failed because the tag present in the reparse point buffer is invalid. |
| **Remediation required** | Yes |

This error happens when you copy files between servers with different configurations. For example, transferring files from a server with a file system filter driver or deduplication feature enabled to one where these features aren't present can result in unreadable files due to invalid reparse points. To resolve this error, delete the affected files or recopy them as actual files rather than reparse points.

<a id="-2146762487"></a>

#### CERT_E_UNTRUSTEDROOT: The server failed to establish a secure connection. The cloud service received an unexpected certificate.

| Error | Code |
|-|-|
| **HRESULT** | 0x800b0109 |
| **HRESULT (decimal)** | -2146762487 |
| **Error string** | CERT_E_UNTRUSTEDROOT |
| **Description** | The server failed to establish a secure connection. The cloud service received an unexpected certificate. |
| **Remediation required** | Yes |

This error occurs if your organization uses a TLS terminating proxy or if a malicious entity intercepts the traffic between your server and the Azure File Sync service. If you're certain that this error is expected (because your organization uses a TLS terminating proxy), skip certificate verification with a registry override.

1. Create the `SkipVerifyingPinnedRootCertificate` registry value.

    ```powershell
    New-ItemProperty -Path HKLM:\SOFTWARE\Microsoft\Azure\StorageSync -Name SkipVerifyingPinnedRootCertificate -PropertyType DWORD -Value 1
    ```

2. Restart the sync service on the registered server.

    ```powershell
    Restart-Service -Name FileSyncSvc -Force
    ```

When you set this registry value, the Azure File Sync agent accepts any locally trusted TLS/SSL certificate when it transfers data between the server and the cloud service.

<a id="-2147012721"></a>

#### WININET_E_DECODING_FAILED: Sync failed because the server was unable to decode the response from the Azure File Sync service.

| Error | Code |
|-|-|
| **HRESULT** | 0x80072f8f |
| **HRESULT (decimal)** | -2147012721 |
| **Error string** | WININET_E_DECODING_FAILED |
| **Description** | Sync failed because the server was unable to decode the response from the Azure File Sync service. |
| **Remediation required** | Yes |

This error typically occurs if a firewall, proxy, or gateway blocks access to the PKI URL, or if the PKI server is down.

To resolve this issue, ensure that the server can access the following URLs:

- `https://www.microsoft.com/pki/mscorp/cps`
- `http://crl.microsoft.com/pki/mscorp/crl/`
- `http://mscrl.microsoft.com/pki/mscorp/crl/`
- `http://ocsp.msocsp.com`
- `http://ocsp.digicert.com/`
- `http://crl3.digicert.com/`

After you install the Azure File Sync agent, it uses the PKI URL to download the intermediate certificates needed to communicate with the Azure File Sync service and Azure file share. The OCSP URL checks the status of a certificate. If the error continues for several days, [create a support request](https://ms.portal.azure.com/#blade/Microsoft_Azure_Support/HelpAndSupportBlade/overview?DMC=troubleshoot).

<a id="-2134375680"></a>

#### ECS_E_SERVER_CREDENTIAL_NEEDED: Sync failed due to an authentication problem.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80300 |
| **HRESULT (decimal)** | -2134375680 |
| **Error string** | ECS_E_SERVER_CREDENTIAL_NEEDED |
| **Description** | Sync failed due to an authentication problem. |
| **Remediation required** | Yes |

This error typically occurs because the server time is incorrect. If the server runs in a virtual machine, verify the time on the host is correct.

<a id="-2134364040"></a>

#### ECS_E_AUTH_SRV_CERT_EXPIRED: Sync failed due to certificate expiration.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83078 |
| **HRESULT (decimal)** | -2134364040 |
| **Error string** | ECS_E_AUTH_SRV_CERT_EXPIRED |
| **Description** | Sync failed due to certificate expiration. |
| **Remediation required** | Yes |

This error occurs because the certificate used for authentication is expired.

To confirm the certificate is expired, follow these steps:

1. Open the Certificates MMC snap-in, select **Computer Account**, and go to **Certificates (Local Computer)\Personal\Certificates**.
2. Check if the client authentication certificate is expired.

If the client authentication certificate is expired, run the following PowerShell command on the server:

```powershell
Reset-AzStorageSyncServerCertificate -ResourceGroupName <string> -StorageSyncServiceName <string>
```

<a id="-2134375896"></a>

#### ECS_E_AUTH_SRV_CERT_NOT_FOUND: Sync failed due to authentication certificate not found.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80228 |
| **HRESULT (decimal)** | -2134375896 |
| **Error string** | ECS_E_AUTH_SRV_CERT_NOT_FOUND |
| **Description** | Sync failed due to authentication certificate not found. |
| **Remediation required** | Yes |

This error occurs because the certificate used for authentication isn't found.

To resolve this issue, run the following PowerShell command on the server:

```powershell
Reset-AzStorageSyncServerCertificate -ResourceGroupName <string> -StorageSyncServiceName <string>
```

<a id="-2134364039"></a>

#### ECS_E_AUTH_IDENTITY_NOT_FOUND: Sync failed due to authentication identity not found.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83079 |
| **HRESULT (decimal)** | -2134364039 |
| **Error string** | ECS_E_AUTH_IDENTITY_NOT_FOUND |
| **Description** | Sync failed due to authentication identity not found. |
| **Remediation required** | Yes |

This error might occur due to the following reasons:

- The server's managed identity tenant ID doesn't match the tenant ID of the Storage Sync Service or the storage account.
- The server was recently re-registered or its managed identity configuration changed, but the update hasn't propagated yet.
 


<a id="-1906441711"></a><a id="-2134375654"></a><a id="doesnt-have-enough-free-space"></a>

#### JET_errLogDiskFull and related errors: The volume where the server endpoint is located is low on disk space.

| Error | Code |
|-|-|
| **HRESULT** | 0x8e5e0211 |
| **HRESULT (decimal)** | -1906441711 |
| **Error string** | JET_errLogDiskFull |
| **Description** | The volume where the server endpoint is located is low on disk space. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8031a |
| **HRESULT (decimal)** | -2134375654 |
| **Error string** | ECS_E_NOT_ENOUGH_LOCAL_STORAGE |
| **Description** | The volume where the server endpoint is located is low on disk space. |
| **Remediation required** | Yes |

Sync sessions fail with one of these errors because the volume has insufficient disk space or reached its disk quota. This error commonly occurs because files outside the server endpoint use up space on the volume. Check the available disk space on the server. You can free up space on the volume by adding more server endpoints, moving files to a different volume, or increasing the size of the volume the server endpoint is on. If you configured a disk quota on the volume by using [File Server Resource Manager](/windows-server/storage/fsrm/fsrm-overview) or [NTFS quota](/windows-server/administration/windows-commands/fsutil-quota), increase the quota limit.

If cloud tiering is enabled for the server endpoint, verify the files are syncing to the Azure file share to avoid running out of disk space.

<a id="-2134364145"></a><a id="replica-not-ready"></a>

#### ECS_E_REPLICA_NOT_READY: The service isn't yet ready to sync with this server endpoint.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8300f |
| **HRESULT (decimal)** | -2134364145 |
| **Error string** | ECS_E_REPLICA_NOT_READY |
| **Description** | The service isn't yet ready to sync with this server endpoint. |
| **Remediation required** | No |

This error happens when you create a cloud endpoint that uses an Azure file share with existing content. Azure File Sync must scan all content in the file share before the server endpoint can begin its initial synchronization. After change detection completes, sync starts. Change detection can take longer than 24 hours and is proportional to the number of files and directories in your Azure file share. If you configured cloud tiering, Azure File Sync tiers files after sync completes.

<a id="-2134375877"></a><a id="-2134375908"></a><a id="-2134375853"></a>

#### ECS_E_SYNC_METADATA_KNOWLEDGE_SOFT_LIMIT_REACHED and related errors: Sync failed due to problems with many individual files.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8023b |
| **HRESULT (decimal)** | -2134375877 |
| **Error string** | ECS_E_SYNC_METADATA_KNOWLEDGE_SOFT_LIMIT_REACHED |
| **Description** | Sync failed due to problems with many individual files. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8021c |
| **HRESULT (decimal)** | -2134375908 |
| **Error string** | ECS_E_SYNC_METADATA_KNOWLEDGE_LIMIT_REACHED |
| **Description** | Sync failed due to problems with many individual files. |
| **Remediation required** | Yes |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80253 |
| **HRESULT (decimal)** | -2134375853 |
| **Error string** | ECS_E_TOO_MANY_PER_ITEM_ERRORS |
| **Description** | Sync failed due to problems with many individual files. |
| **Remediation required** | Yes |

Sync sessions fail with one of these errors when there are many files that fail to sync with per-item errors. To resolve the per-item errors, perform the steps documented in the [How do I see if there are specific files or folders that aren't syncing?](?tabs=portal1%252cazure-portal#how-do-i-see-if-there-are-specific-files-or-folders-that-are-not-syncing) section. For sync error ECS_E_SYNC_METADATA_KNOWLEDGE_LIMIT_REACHED, open a support case.

> [!NOTE]
> Azure File Sync creates a temporary VSS snapshot once a day on the server to sync files that have open handles.

<a id="-2134376423"></a>

#### ECS_E_SYNC_INVALID_PATH: Sync failed due to a problem with the server endpoint path.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80019 |
| **HRESULT (decimal)** | -2134376423 |
| **Error string** | ECS_E_SYNC_INVALID_PATH |
| **Description** | Sync failed due to a problem with the server endpoint path. |
| **Remediation required** | Yes |

Ensure the path exists, is on a local NTFS volume, and isn't a reparse point or existing server endpoint.

<a id="-2134375817"></a>

#### ECS_E_INCOMPATIBLE_FILTER_VERSION: Sync failed because the filter driver version isn't compatible with the agent version

| Error | Code |
|-|-|
| **HRESULT** | 0x80C80277 |
| **HRESULT (decimal)** | -2134375817 |
| **Error string** | ECS_E_INCOMPATIBLE_FILTER_VERSION |
| **Description** | Sync failed because the filter driver version isn't compatible with the agent version |
| **Remediation required** | Yes |

This error occurs because the Cloud Tiering filter driver (StorageSync.sys) version loaded isn't compatible with the Storage Sync Agent (FileSyncSvc) service. If you upgraded the Azure File Sync agent, restart the server to complete the installation. If the error continues to occur, uninstall the agent, restart the server, and reinstall the Azure File Sync agent.

<a id="-2134376373"></a>

#### ECS_E_SERVICE_UNAVAILABLE: The service is currently unavailable.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8004b |
| **HRESULT (decimal)** | -2134376373 |
| **Error string** | ECS_E_SERVICE_UNAVAILABLE |
| **Description** | The service is currently unavailable. |
| **Remediation required** | No |

This error occurs because the Azure File Sync service is unavailable. This error resolves automatically when the Azure File Sync service is available again.

> [!NOTE]  
> Once network connectivity to the Azure File Sync service is restored, sync might not resume immediately. By default, Azure File Sync initiates a sync session every 30 minutes if no changes are detected within the server endpoint location. To force a sync session, restart the Storage Sync Agent (FileSyncSvc) service or make a change to a file or directory within the server endpoint location.

<a id="-2146233088"></a>

#### COR_E_EXCEPTION: Sync failed due to an exception.

| Error | Code |
|-|-|
| **HRESULT** | 0x80131500 |
| **HRESULT (decimal)** | -2146233088 |
| **Error string** | COR_E_EXCEPTION |
| **Description** | Sync failed due to an exception. |
| **Remediation required** | No |

This error occurs because sync failed due to an exception. If the error persists for several hours, create a support request.

<a id="-2134364045"></a>

#### ECS_E_STORAGE_ACCOUNT_FAILED_OVER: Sync failed because the storage account failed over to another region.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83073 |
| **HRESULT (decimal)** | -2134364045 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_FAILED_OVER |
| **Description** | Sync failed because the storage account failed over to another region. |
| **Remediation required** | Yes |

This error occurs because the storage account failed over to another region. Azure File Sync doesn't support the storage account failover feature. Don't fail over storage accounts containing Azure file shares used as cloud endpoints in Azure File Sync. Doing so causes sync to stop working and might also cause unexpected data loss in the case of newly tiered files. To resolve this issue, move the storage account to the primary region.

<a id="-2134375922"></a>

#### ECS_E_SYNC_METADATA_WRITE_LEASE_LOST: Sync failed due to a transient problem with the sync database.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8020e |
| **HRESULT (decimal)** | -2134375922 |
| **Error string** | ECS_E_SYNC_METADATA_WRITE_LEASE_LOST |
| **Description** | Sync failed due to a transient problem with the sync database. |
| **Remediation required** | No |

This error occurs because of an internal problem with the sync database. This error resolves automatically when sync retries. If this error continues for an extended period of time, create a support request.

<a id="-2134364024"></a>

#### ECS_E_INVALID_AAD_TENANT: Sync failed due to change in Microsoft Entra tenant

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83088 |
| **HRESULT (decimal)** | -2134364024 |
| **Error string** | ECS_E_INVALID_AAD_TENANT |
| **Description** | Sync failed due to change in Microsoft Entra tenant |
| **Remediation required** | Yes |

Verify you have the latest Azure File Sync agent version installed and give the Microsoft.StorageSync application access to the storage account (see [Ensure Azure File Sync has access to the storage account](#troubleshoot-rbac)).

<a id="-2134364010"></a>

#### ECS_E_MGMT_STORAGEACLSBYPASSNOTSET: Sync failed due to firewall and virtual network exception not configured

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83096 |
| **HRESULT (decimal)** | -2134364010 |
| **Error string** | ECS_E_MGMT_STORAGEACLSBYPASSNOTSET |
| **Description** | Sync failed due to firewall and virtual network exception not configured |
| **Remediation required** | Yes |

This error occurs if the firewall and virtual network settings are enabled on the storage account and the "Allow trusted Microsoft services to access this storage account" exception isn't checked. To resolve this issue, follow the steps documented in the [Configure firewall and virtual network settings](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings) section in the deployment guide.

<a id="-2147024891"></a>

#### ERROR_ACCESS_DENIED: Sync failed with access denied due to security settings on the storage account or NTFS permissions on the server.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070005 |
| **HRESULT (decimal)** | -2147024891 |
| **Error string** | ERROR_ACCESS_DENIED |
| **Description** | Sync failed with access denied due to security settings on the storage account or NTFS permissions on the server. |
| **Remediation required** | Yes |

This error can occur if Azure File Sync can't access the storage account due to security settings or if the NT AUTHORITY\SYSTEM account doesn't have permissions to the *System Volume Information* folder on the volume where the server endpoint is located. If individual files are failing to sync with ERROR_ACCESS_DENIED, perform the steps documented in the [Troubleshooting per file/directory sync errors](?tabs=portal1%252cazure-portal#troubleshooting-per-filedirectory-sync-errors) section.

1. Verify the **SMB security settings** on the storage account are allowing **SMB 3.1.1** protocol version, **NTLM v2** authentication, and **AES-128-GCM** encryption. To check the SMB security settings on the storage account, see [SMB security settings](/azure/storage/files/files-smb-protocol#smb-security-settings).
2. [Verify the firewall and virtual network settings on the storage account are configured properly (if enabled)](/azure/storage/file-sync/file-sync-deployment-guide?tabs=azure-portal#optional-configure-firewall-and-virtual-network-settings).
3. Verify the **NT AUTHORITY\SYSTEM** account has permissions to the *System Volume Information* folder on the volume where the server endpoint is located by performing the following steps:

    1. Download [Psexec](/sysinternals/downloads/psexec) tool.  
    2. Run the following command from an elevated command prompt to launch a command prompt using the system account: `PsExec.exe -i -s -d cmd`.
    3. From the command prompt running under the system account, run the following command to confirm the NT AUTHORITY\SYSTEM account doesn't have access to the *System Volume Information* folder: `cacls "drive letter:\system volume information" /T /C`.
    4. If the NT AUTHORITY\SYSTEM account doesn't have access to the *System Volume Information* folder, run the following command: `cacls  "drive letter:\system volume information" /T /E /G "NT AUTHORITY\SYSTEM:F"`.

        If step d fails with access denied, run the following command to take ownership of the *System Volume Information* folder and then repeat step d:

        `takeown /A /R /F "drive letter:\System Volume Information"`

<a id="-2134375810"></a>

#### ECS_E_SYNC_REPLICA_ROOT_CHANGED: Sync failed because the Azure file share was deleted and recreated.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8027e |
| **HRESULT (decimal)** | -2134375810 |
| **Error string** | ECS_E_SYNC_REPLICA_ROOT_CHANGED |
| **Description** | Sync failed because the Azure file share was deleted and recreated. |
| **Remediation required** | Yes |

This error occurs because Azure File Sync doesn't support deleting and recreating an Azure file share in the same sync group.

To resolve this issue, delete and recreate the sync group by performing the following steps:

1. Delete all server endpoints in the sync group.
2. Delete the cloud endpoint.
3. Delete the sync group.
4. If cloud tiering was enabled on a server endpoint, delete the orphaned tiered files on the server by performing the steps documented in the [Tiered files are not accessible on the server](file-sync-troubleshoot-cloud-tiering.md#tiered-files-are-not-accessible-on-the-server) section.
5. Recreate the sync group.

<a id="-2134375852"></a>

#### ECS_E_SYNC_REPLICA_BACK_IN_TIME: Sync detected the replica has been restored to an older state

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80254 |
| **HRESULT (decimal)** | -2134375852 |
| **Error string** | ECS_E_SYNC_REPLICA_BACK_IN_TIME |
| **Description** | Sync detected the replica is restored to an older state |
| **Remediation required** | No |

No action is required. This error occurs because sync detected the replica is restored to an older state. Sync enters reconciliation mode, where it recreates the sync relationship by merging the contents of the Azure file share and the data on the server endpoint. When reconciliation mode is triggered, the process can be very time consuming, depending upon the namespace size. Regular synchronization doesn't happen until the reconciliation finishes, and files that are different (last modified time or size) between the Azure file share and server endpoint result in file conflicts.

<a id="-2134375775"></a>

#### ECS_E_SYNC_ROOT_VOLUME_CHANGED: Sync failed because the path for the server endpoint changed

| Error | Code |
|-|-|
| **HRESULT** | 0x80c802a1 |
| **HRESULT (decimal)** | -2134375775 |
| **Error string** | ECS_E_SYNC_ROOT_VOLUME_CHANGED |
| **Description** | Sync failed because the path for the server endpoint changed |
| **Remediation required** | No |

This error occurs because the path where the server endpoint is provisioned is now on a different volume than the original provisioning. When this issue occurs, create a support request and Microsoft will contact you to help you resolve it.

<a id="-2145844941"></a>

#### HTTP_E_STATUS_REDIRECT_KEEP_VERB: Sync failed because the HTTP request was redirected

| Error | Code |
|-|-|
| **HRESULT** | 0x80190133 |
| **HRESULT (decimal)** | -2145844941 |
| **Error string** | HTTP_E_STATUS_REDIRECT_KEEP_VERB |
| **Description** | Sync failed because the HTTP request was redirected |
| **Remediation required** | Yes |

This error occurs because Azure File Sync doesn't support HTTP redirection (3xx status code). To resolve this issue, disable HTTP redirect on your proxy server or network device.

<a id="-2134364086"></a>

#### ECS_E_WORK_FRAMEWORK_TIMEOUT and related errors: Sync session timeout error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8304a |
| **HRESULT (decimal)** | -2134364086 |
| **Error string** | ECS_E_WORK_FRAMEWORK_TIMEOUT |
| **Description** | Sync session timeout error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83049 |
| **HRESULT (decimal)** | -2134364087 |
| **Error string** | ECS_E_WORK_FRAMEWORK_RESULT_NOT_FOUND |
| **Description** | Sync session timeout error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83093 |
| **HRESULT (decimal)** | -2134364013 |
| **Error string** | ECS_E_WORK_RESULT_EXPIRED |
| **Description** | Sync session timeout error. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2146233083"></a>

#### COR_E_TIMEOUT: Operation timed out.

| Error | Code |
|-|-|
| **HRESULT** | 0x80131505 |
| **HRESULT (decimal)** | -2146233083 |
| **Error string** | COR_E_TIMEOUT |
| **Description** | Operation timed out. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134351859"></a>

#### ECS_E_AZURE_OPERATION_TIME_OUT: Timeout error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8600d |
| **HRESULT (decimal)** | -2134351859 |
| **Error string** | ECS_E_AZURE_OPERATION_TIME_OUT |
| **Description** | Timeout error. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134375814"></a>

#### ECS_E_SYNC_ROOT_DIRECTORY_NOT_FOUND: Sync failed because the server endpoint path can't be found on the server.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8027a |
| **HRESULT (decimal)** | -2134375814 |
| **Error string** | ECS_E_SYNC_ROOT_DIRECTORY_NOT_FOUND |
| **Description** | Sync failed because the server endpoint path can't be found on the server. |
| **Remediation required** | Yes |

This error occurs if the directory used as the server endpoint path was renamed or deleted. If the directory was renamed, rename the directory back to the original name and restart the Storage Sync Agent service (FileSyncSvc).

If the directory was deleted, follow these steps to remove the existing server endpoint and create a new server endpoint using a new path:

1. Remove the server endpoint in the sync group by following the steps documented in [Remove a server endpoint](/azure/storage/file-sync/file-sync-server-endpoint-delete).
1. Create a new server endpoint in the sync group by following the steps documented in [Add a server endpoint](/azure/storage/file-sync/file-sync-server-endpoint-create).

<a id="-2134375783"></a>

#### ECS_E_SYNC_AUTHORITATIVE_UPLOAD_EMPTY_SET: Server endpoint provisioning failed due to an empty server path.

| Error | Code |
|-|-|
| **HRESULT** | 0x80C80299 |
| **HRESULT (decimal)** | -2134375783 |
| **Error string** | ECS_E_SYNC_AUTHORITATIVE_UPLOAD_EMPTY_SET |
| **Description** | Server endpoint provisioning failed due to an empty server path. |
| **Remediation required** | Yes |

Server endpoint provisioning fails with this error code if these conditions are met:

- This server endpoint was provisioned with the initial sync mode: [server authoritative](/azure/storage/file-sync/file-sync-server-endpoint-create#initial-sync-section)
- Local server path is empty or contains no items recognized as able to sync.

This provisioning error protects you from deleting all content that might be available in an Azure file share. Server authoritative upload is a special mode to catch up a cloud location that was already seeded, with the updates from the server location. To understand the scenario for which this mode was built, review this [migration guide](/azure/storage/files/storage-files-migration-server-hybrid-databox).

1. Remove the server endpoint in the sync group by following the steps documented in [Remove a server endpoint](/azure/storage/file-sync/file-sync-server-endpoint-delete).
1. Create a new server endpoint in the sync group by following the steps documented in [Add a server endpoint](/azure/storage/file-sync/file-sync-server-endpoint-create).

<a id="-2134364025"></a>

#### ECS_E_STORAGE_ACCOUNT_SUBSCRIPTION_DISABLED: The subscription owning the storage account is disabled.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83087 |
| **HRESULT (decimal)** | -2134364025 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_SUBSCRIPTION_DISABLED |
| **Description** | The subscription owning the storage account is disabled. |
| **Remediation required** | Yes |

Ensure the subscription that contains your storage account is enabled.

<a id="64"></a>

#### ERROR_NETNAME_DELETED: The specified network name is no longer available.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070040 |
| **HRESULT (decimal)** | -2147024832 |
| **Error string** | ERROR_NETNAME_DELETED |
| **Description** | The specified network name is no longer available. |
| **Remediation required** | Yes |

Use the `Test-StorageSyncNetworkConnectivity` cmdlet to check network connectivity to the service endpoints. For more information, see [Test network connectivity to service endpoints](/azure/storage/file-sync/file-sync-firewall-and-proxy#test-network-connectivity-to-service-endpoints).

<a id="-2134364147"></a>

#### ECS_E_CANNOT_CREATE_ACTIVE_SESSION_PLACEHOLDER_BLOB and related errors: Sync session error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8300d |
| **HRESULT (decimal)** | -2134364147 |
| **Error string** | ECS_E_CANNOT_CREATE_ACTIVE_SESSION_PLACEHOLDER_BLOB |
| **Description** | Sync session error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8300e |
| **HRESULT (decimal)** | -2134364146 |
| **Error string** | ECS_E_CANNOT_UPDATE_REPLICA_WATERMARK |
| **Description** | Sync session error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8024a |
| **HRESULT (decimal)** | -2134375862 |
| **Error string** | ECS_E_SYNC_DEFERRAL_QUEUE_RESTART_SESSION |
| **Description** | Sync session error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83098 |
| **HRESULT (decimal)** | -2134364008 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_MGMT_OPERATION_THROTTLED |
| **Description** | Sync session error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83082 |
| **HRESULT (decimal)** | -2134364030 |
| **Error string** | ECS_E_ASYNC_WORK_ACTION_UNABLE_TO_RETRY |
| **Description** | Sync session error. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83006 |
| **HRESULT (decimal)** | -2134364154 |
| **Error string** | ECS_E_ECS_BATCH_ERROR |
| **Description** | Sync session error. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134363999"></a>

#### ECS_TOO_MANY_ETAGVERIFICATION_FAILURES and related errors: Sync session error.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c830a1 |
| **HRESULT (decimal)** | -2134363999 |
| **Error string** | ECS_TOO_MANY_ETAGVERIFICATION_FAILURES |
| **Description** | Sync session error. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8023c |
| **HRESULT (decimal)** | -2134375876 |
| **Error string** | ECS_E_SYNC_CLOUD_METADATA_CORRUPT |
| **Description** | Sync session error. |
| **Remediation required** | Maybe |

If the error persists for more than a day, create a support request.

<a id="-2147024809"></a>

#### ERROR_INVALID_PARAMETER and related errors: An internal error occurred.

| Error | Code |
|-|-|
| **HRESULT** | 0x80070057 |
| **HRESULT (decimal)** | -2147024809 |
| **Error string** | ERROR_INVALID_PARAMETER |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80302 |
| **HRESULT (decimal)** | -2134375678 |
| **Error string** | ECS_E_UNKNOWN_HTTP_SERVER_ERROR |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x8004100c |
| **HRESULT (decimal)** | -2147217396 |
| **Error string** | SYNC_E_DESERIALIZATION |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8022d |
| **HRESULT (decimal)** | -2134375891 |
| **Error string** | ECS_E_SYNC_METADATA_UNCOMMITTED_TX_LIMIT_REACHED |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83097 |
| **HRESULT (decimal)** | -2134364009 |
| **Error string** | ECS_E_QUEUE_CLIENT_EXCEPTION |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80245 |
| **HRESULT (decimal)** | -2134375867 |
| **Error string** | ECS_E_EPOCH_CHANGE_DETECTED |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80072ef3 |
| **HRESULT (decimal)** | -2147012877 |
| **Error string** | WININET_E_INCORRECT_HANDLE_STATE |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c87093 |
| **HRESULT (decimal)** | -2134347629 |
| **Error string** | ECS_E_MGMT_DATA_PLANE_INTERNAL_ERROR |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

| Error | Code |
|-|-|
| **HRESULT** | 0x80c87005 |
| **HRESULT (decimal)** | -2134347771 |
| **Error string** | ECS_E_MGMT_INTERNAL_ERROR |
| **Description** | An internal error occurred. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2146233079"></a>

#### COR_E_INVALIDOPERATION and related errors: An internal error occurred.

| Error | Code |
|-|-|
| **HRESULT** | 0x80131509 |
| **HRESULT (decimal)** | -2146233079 |
| **Error string** | COR_E_INVALIDOPERATION |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80070718 |
| **HRESULT (decimal)** | -2147023080 |
| **Error string** | ERROR_NOT_ENOUGH_QUOTA |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80131622 |
| **HRESULT (decimal)** | -2146232798 |
| **Error string** | COR_E_OBJECTDISPOSED |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80004002 |
| **HRESULT (decimal)** | -2147467262 |
| **Error string** | E_NOINTERFACE |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x800700a1 |
| **HRESULT (decimal)** | -2147024735 |
| **Error string** | ERROR_BAD_PATHNAME |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x8007054f |
| **HRESULT (decimal)** | -2147023537 |
| **Error string** | ERROR_INTERNAL_ERROR |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80131501 |
| **HRESULT (decimal)** | -2146233087 |
| **Error string** | COR_E_SYSTEM |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80131620 |
| **HRESULT (decimal)** | -2146232800 |
| **Error string** | COR_E_IO |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80070026 |
| **HRESULT (decimal)** | -2147024858 |
| **Error string** | COR_E_ENDOFSTREAM |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80070554 |
| **HRESULT (decimal)** | -2147023532 |
| **Error string** | ERROR_NO_SUCH_PACKAGE |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80131537 |
| **HRESULT (decimal)** | -2146233033 |
| **Error string** | COR_E_FORMAT |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x8007001f |
| **HRESULT (decimal)** | -2147024865 |
| **Error string** | ERROR_GEN_FAILURE |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x80041005 |
| **HRESULT (decimal)** | -2147217403 |
| **Error string** | SYNC_E_KNOWLEDGE_DECREASED |
| **Description** | An internal error occurred. |
| **Remediation required** | Maybe |

If the error persists for more than a day, create a support request.

<a id="-2147467261"></a>

#### E_POINTER: An internal error occurred.

| Error | Code |
|-|-|
| **HRESULT** | 0x80004003 |
| **HRESULT (decimal)** | -2147467261 |
| **Error string** | E_POINTER |
| **Description** | An internal error occurred. |
| **Remediation required** | Yes |

Upgrade to the latest file sync agent version. If the error persists after upgrading the agent, create a support request.

<a id="-2147023570"></a>

#### ERROR_LOGON_FAILURE and related errors: Operation failed due to an authentication failure.

| Error | Code |
|-|-|
| **HRESULT** | 0x8007052e |
| **HRESULT (decimal)** | -2147023570 |
| **Error string** | ERROR_LOGON_FAILURE |
| **Description** | Operation failed due to an authentication failure. |
| **Remediation required** | Maybe |

| Error | Code |
|-|-|
| **HRESULT** | 0x8007051f |
| **HRESULT (decimal)** | -2147023585 |
| **Error string** | ERROR_NO_LOGON_SERVERS |
| **Description** | Operation failed due to an authentication failure. |
| **Remediation required** | Maybe |

If the error persists for more than a day, create a support request.

<a id="-2134351869"></a>

#### ECS_E_AZURE_ACCOUNT_IS_DISABLED: The specified Azure account is disabled.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c86003 |
| **HRESULT (decimal)** | -2134351869 |
| **Error string** | ECS_E_AZURE_ACCOUNT_IS_DISABLED |
| **Description** | The specified Azure account is disabled. |
| **Remediation required** | Yes |

Ensure the subscription that contains your storage account is enabled.

<a id="-2134364036"></a>

#### ECS_E_STORAGE_ACCOUNT_KEY_BASED_AUTHENTICATION_BLOCKED: Storage account key based authentication blocked.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8307c |
| **HRESULT (decimal)** | -2134364036 |
| **Error string** | ECS_E_STORAGE_ACCOUNT_KEY_BASED_AUTHENTICATION_BLOCKED |
| **Description** | Storage account key based authentication blocked. |
| **Remediation required** | Yes |

Enable **Allow storage account key access** on the storage account. [Learn more](/azure/storage/file-sync/file-sync-deployment-guide#prerequisites).

<a id="-2134376385"></a>

#### ECS_E_SYNC_EPOCH_MISMATCH: Sync needs to update the database on the server.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8003f |
| **HRESULT (decimal)** | -2134376385 |
| **Error string** | ECS_E_SYNC_EPOCH_MISMATCH |
| **Description** | Sync needs to update the database on the server. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="-2134347516"></a>

#### ECS_E_VOLUME_OFFLINE: The volume is offline. It might be removed, not ready, or disconnected.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c87104 |
| **HRESULT (decimal)** | -2134347516 |
| **Error string** | ECS_E_VOLUME_OFFLINE |
| **Description** | The volume is offline. It might be removed, not ready, or disconnected. |
| **Remediation required** | Yes |

Verify the volume where the server endpoint is located is attached to the server.

<a id="-2134364007"></a>

#### ECS_E_PRIVATE_ENDPOINT_ACCESS_BLOCKED: Private endpoint configuration access blocked.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c83099 |
| **HRESULT (decimal)** | -2134364007 |
| **Error string** | ECS_E_PRIVATE_ENDPOINT_ACCESS_BLOCKED |
| **Description** | Private endpoint configuration access blocked. |
| **Remediation required** | Yes |

Check the private endpoint configuration and allow access to the file sync service. [Learn more](/azure/storage/file-sync/file-sync-firewall-and-proxy#test-network-connectivity-to-service-endpoints).

<a id="-2134375864"></a>

#### ECS_E_REPLICA_RECONCILIATION_NEEDED: Sync needs to reconcile the server and Azure file share data before files can be uploaded.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80248 |
| **HRESULT (decimal)** | -2134375864 |
| **Error string** | ECS_E_REPLICA_RECONCILIATION_NEEDED |
| **Description** | Sync needs to reconcile the server and Azure file share data before files can be uploaded. |
| **Remediation required** | No |

No action required. This error resolves automatically. If the error persists for several days, create a support request.

<a id="0x4c3"></a>

#### ERROR_SESSION_CREDENTIAL_CONFLICT: Multiple connections to a server or shared resource by the same user, using more than one user name, aren't allowed.

| Error | Code |
|-|-|
| **HRESULT** | 0x800704c3 |
| **HRESULT (decimal)** | -2147023677 |
| **Error string** | ERROR_SESSION_CREDENTIAL_CONFLICT |
| **Description** | Multiple connections to a server or shared resource by the same user, using more than one user name, aren't allowed. |
| **Remediation required** | Yes |

Disconnect all previous connections to the server or shared resource and try again.

<a id="-2134376368"></a>

#### ECS_E_COMPRESSION_UNSUPPORTED: Sync is not supported on a volume using compression.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c8710d |
| **HRESULT (decimal)** | -2134347507 |
| **Error string** | ECS_E_COMPRESSION_UNSUPPORTED |
| **Description** | System Volume Information (SVI) folder on the server endpoint volume is compressed. |
| **Remediation required** | Yes |

To resolve the issue, 
Remove NTFS compression from those locations and restart the Azure File Sync service. 
If FileSyncSvc is continuously crashing and unable to start, check if underlying files or folders on any volume hosting server endpoints have NTFS compression enabled. If yes, uncompress those files or folders by following these steps:
1. Stop FileSyncSvc
2. Check folders for compression using the [Compact tool](/windows-server/administration/windows-commands/compact) 
    - System Volume Information\HFS
    - System Volume Information\KailaniChangeTracking
3. Uncompress
4. Restart FileSyncSvc

#### ECS_E_SERVER_INVALID_OR_EXPIRED_CERTIFICATE: The server's SSL certificate is invalid or expired.

| Error | Code |
|-|-|
| **HRESULT** | 0x80c80050 |
| **HRESULT (decimal)** | -2134376368 |
| **Error string** | ECS_E_SERVER_INVALID_OR_EXPIRED_CERTIFICATE |
| **Description** | The server's SSL certificate is invalid or expired. |
| **Remediation required** | Yes |

Run the following PowerShell command on the server to reset the certificate:

`Reset-AzStorageSyncServerCertificate -ResourceGroupName <string> -StorageSyncServiceName <string>`

## Common troubleshooting steps

<a id="troubleshoot-storage-account"></a>**Verify the storage account exists.**

## [Portal](#tab/azure-portal)

1. Go to the sync group within the Storage Sync Service.
2. Select the cloud endpoint within the sync group.
3. Note the Azure file share name in the opened pane.

   :::image type="content" source="media/file-sync-troubleshoot-sync-errors/cloud-endpoint-detail.png" alt-text="Screenshot showing the cloud endpoint detail pane with a link to the file share." lightbox="media/file-sync-troubleshoot-sync-errors/cloud-endpoint-detail.png":::

4. Select the file share name to open the file share settings page in the storage account. If this link doesn't open, the referenced storage account was removed.

## [PowerShell](#tab/azure-powershell)

```powershell
# Variables for you to populate based on your configuration
$region = "<Az_Region>"
$resourceGroup = "<RG_Name>"
$syncService = "<storage-sync-service>"
$syncGroup = "<sync-group>"

# Log into the Azure account
Connect-AzAccount

# Check to ensure Azure File Sync is available in the selected Azure
# region.
$regions = [System.String[]]@()
Get-AzLocation | ForEach-Object { 
    if ($_.Providers -contains "Microsoft.StorageSync") { 
        $regions += $_.Location 
    } 
}

if ($regions -notcontains $region) {
    throw [System.Exception]::new("Azure File Sync is either not available in the " + `
        " selected Azure Region or the region is mistyped.")
}

# Check to ensure resource group exists
$resourceGroups = [System.String[]]@()
Get-AzResourceGroup | ForEach-Object { 
    $resourceGroups += $_.ResourceGroupName 
}

if ($resourceGroups -notcontains $resourceGroup) {
    throw [System.Exception]::new("The provided resource group $resourceGroup does not exist.")
}

# Check to make sure the provided Storage Sync Service
# exists.
$syncServices = [System.String[]]@()

Get-AzStorageSyncService -ResourceGroupName $resourceGroup | ForEach-Object {
    $syncServices += $_.StorageSyncServiceName
}

if ($syncServices -notcontains $syncService) {
    throw [System.Exception]::new("The provided Storage Sync Service $syncService does not exist.")
}

# Check to make sure the provided Sync Group exists
$syncGroups = [System.String[]]@()

Get-AzStorageSyncGroup -ResourceGroupName $resourceGroup -StorageSyncServiceName $syncService | ForEach-Object {
    $syncGroups += $_.SyncGroupName
}

if ($syncGroups -notcontains $syncGroup) {
    throw [System.Exception]::new("The provided sync group $syncGroup does not exist.")
}

# Get reference to cloud endpoint
$cloudEndpoint = Get-AzStorageSyncCloudEndpoint `
    -ResourceGroupName $resourceGroup `
    -StorageSyncServiceName $syncService `
    -SyncGroupName $syncGroup

# Get reference to storage account
$storageAccount = Get-AzStorageAccount | Where-Object { 
    $_.Id -eq $cloudEndpoint.StorageAccountResourceId
}

if ($storageAccount -eq $null) {
    throw [System.Exception]::new("The storage account referenced in the cloud endpoint does not exist.")
}
```

The check succeeds when the script finishes without an exception and `$storageAccount` contains the storage account referenced by the cloud endpoint.

---

<a id="troubleshoot-azure-file-share"></a>**Ensure the Azure file share exists.**

## [Portal](#tab/azure-portal)

1. Select **Overview** on the left-hand table of contents to return to the main storage account page.
2. Select **Files** to view the list of file shares.
3. Verify the file share referenced by the cloud endpoint appears in the list of file shares (you should have noted this in step 1 above).

## [PowerShell](#tab/azure-powershell)

```powershell
$fileShare = Get-AzStorageShare -Context $storageAccount.Context | Where-Object {
    $_.Name -eq $cloudEndpoint.AzureFileShareName -and
    $_.IsSnapshot -eq $false
}

if ($fileShare -eq $null) {
    throw [System.Exception]::new("The Azure file share referenced by the cloud endpoint does not exist")
}
```

The check succeeds when the script completes without an exception and `$fileShare` contains the Azure file share referenced by the cloud endpoint.

---

<a id="troubleshoot-rbac"></a>**Ensure Azure File Sync has access to the storage account.**

## [Portal](#tab/azure-portal)

1. Select **Access control (IAM)** from the left-hand navigation.
1. Select the **Role assignments** tab to list the users and applications (*service principals*) that have access to your storage account.
1. Verify **Microsoft.StorageSync** or **Hybrid File Sync Service** (old application name) appears in the list with the **Reader and Data Access** role.

    :::image type="content" source="media/file-sync-troubleshoot-sync-errors/reader-data-access.png" alt-text="Screenshot of the Hybrid File Sync Service service principal in the access control tab of the storage account." lightbox="media/file-sync-troubleshoot-sync-errors/reader-data-access.png":::

    If **Microsoft.StorageSync** or **Hybrid File Sync Service** doesn't appear in the list, perform the following steps:

    - Select **Add**.
    - In the **Role** field, select **Reader and Data Access**.
    - In the **Select** field, type *Microsoft.StorageSync*, select the role, and then select **Save**.

## [PowerShell](#tab/azure-powershell)

```powershell
$role = Get-AzRoleAssignment -Scope $storageAccount.Id | Where-Object { $_.DisplayName -eq "Microsoft.StorageSync" }

if ($role -eq $null) {
    throw [System.Exception]::new("The storage account does not have the Azure File Sync " + `
                "service principal authorized to access the data within the " + `
                "referenced Azure file share.")
}
```

The check succeeds when the script completes without an exception and `$role` contains the **Reader and Data Access** role assignment for Microsoft.StorageSync.

---

## See also

- [Troubleshoot Azure File Sync sync group management](file-sync-troubleshoot-sync-group-management.md)
- [Troubleshoot Azure File Sync agent installation and server registration](file-sync-troubleshoot-installation.md)
- [Troubleshoot Azure File Sync cloud tiering](file-sync-troubleshoot-cloud-tiering.md)
- [Monitor Azure File Sync](/azure/storage/file-sync/file-sync-monitoring)
- [Troubleshoot Azure Files problems](../connectivity/files-troubleshoot.md)

 
