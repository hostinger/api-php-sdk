# Hostinger\ManagedAppsBackupsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listVirtualMachineBackupsV1()**](ManagedAppsBackupsApi.md#listVirtualMachineBackupsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/backups | List virtual machine backups |
| [**restoreVirtualMachineBackupV1()**](ManagedAppsBackupsApi.md#restoreVirtualMachineBackupV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/backups/{backupId}/restore | Restore virtual machine backup |


## `listVirtualMachineBackupsV1()`

```php
listVirtualMachineBackupsV1($virtualMachineId, $type): \Hostinger\Model\ManagedAppsV1BackupBackupResource[]
```

List virtual machine backups

Retrieve the backups of a Managed apps virtual machine, newest first: queued, running and completed ones, and failed or cancelled ones for two days.  Use the ID of a `completed` backup to restore it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsBackupsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$type = weekly; // string | Only backups of this type

try {
    $result = $apiInstance->listVirtualMachineBackupsV1($virtualMachineId, $type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsBackupsApi->listVirtualMachineBackupsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **type** | **string**| Only backups of this type | [optional] |

### Return type

[**\Hostinger\Model\ManagedAppsV1BackupBackupResource[]**](../Model/ManagedAppsV1BackupBackupResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreVirtualMachineBackupV1()`

```php
restoreVirtualMachineBackupV1($virtualMachineId, $backupId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Restore virtual machine backup

Restore the disk of a Managed apps virtual machine to a backup. The disk goes back to the day the backup was taken: **every change made on the virtual machine since then is lost** and cannot be recovered. The snapshot of the virtual machine is deleted too, and the virtual machine restarts.  Only `completed` backups can be restored; any other answers 404. The virtual machine must be running, stopped or in error, with no unfinished actions.  Returns the restore action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsBackupsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$backupId = 7; // int | Backup ID

try {
    $result = $apiInstance->restoreVirtualMachineBackupV1($virtualMachineId, $backupId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsBackupsApi->restoreVirtualMachineBackupV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **backupId** | **int**| Backup ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
