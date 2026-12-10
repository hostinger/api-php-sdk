# Hostinger\ManagedAppsSnapshotsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteVirtualMachineSnapshotV1()**](ManagedAppsSnapshotsApi.md#deleteVirtualMachineSnapshotV1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Delete virtual machine snapshot |
| [**getVirtualMachineSnapshotV1()**](ManagedAppsSnapshotsApi.md#getVirtualMachineSnapshotV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Get virtual machine snapshot |
| [**restoreVirtualMachineSnapshotV1()**](ManagedAppsSnapshotsApi.md#restoreVirtualMachineSnapshotV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot/restore | Restore virtual machine snapshot |
| [**takeVirtualMachineSnapshotV1()**](ManagedAppsSnapshotsApi.md#takeVirtualMachineSnapshotV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Take virtual machine snapshot |


## `deleteVirtualMachineSnapshotV1()`

```php
deleteVirtualMachineSnapshotV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Delete virtual machine snapshot

Delete the snapshot of a Managed apps virtual machine. A deleted snapshot cannot be restored.  Returns the delete action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSnapshotsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->deleteVirtualMachineSnapshotV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSnapshotsApi->deleteVirtualMachineSnapshotV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getVirtualMachineSnapshotV1()`

```php
getVirtualMachineSnapshotV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1SnapshotSnapshotResource
```

Get virtual machine snapshot

Retrieve the snapshot of a Managed apps virtual machine. A virtual machine keeps one snapshot at most, for one day after it is taken.  Returns 404 when the virtual machine has no snapshot.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSnapshotsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->getVirtualMachineSnapshotV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSnapshotsApi->getVirtualMachineSnapshotV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1SnapshotSnapshotResource**](../Model/ManagedAppsV1SnapshotSnapshotResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreVirtualMachineSnapshotV1()`

```php
restoreVirtualMachineSnapshotV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Restore virtual machine snapshot

Restore the disk of a Managed apps virtual machine to its snapshot. **Every change made on the virtual machine since the snapshot was taken is lost** and cannot be recovered. The virtual machine restarts; the snapshot is kept.  Returns the restore action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSnapshotsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->restoreVirtualMachineSnapshotV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSnapshotsApi->restoreVirtualMachineSnapshotV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `takeVirtualMachineSnapshotV1()`

```php
takeVirtualMachineSnapshotV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Take virtual machine snapshot

Take a snapshot of the disk of a Managed apps virtual machine, to restore it to this point later. The snapshot is kept for one day.  **Taking a snapshot replaces the existing one**, which cannot be restored afterwards.  Returns the snapshot action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSnapshotsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->takeVirtualMachineSnapshotV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSnapshotsApi->takeVirtualMachineSnapshotV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
