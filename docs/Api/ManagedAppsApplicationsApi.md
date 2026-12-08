# Hostinger\ManagedAppsApplicationsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getApplicationSettingsV1()**](ManagedAppsApplicationsApi.md#getApplicationSettingsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Get application settings |
| [**listApplicationsV1()**](ManagedAppsApplicationsApi.md#listApplicationsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications | List applications |


## `getApplicationSettingsV1()`

```php
getApplicationSettingsV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ApplicationApplicationSettingsResource
```

Get application settings

Read an installed app's docker-compose.yaml and current .env from its virtual machine. Only non-empty .env values whose key name contains TOKEN, KEY, SECRET or PASSWORD (in any letter case) come back as `__REDACTED__`. All other .env values and the whole docker-compose.yaml are returned as stored. The virtual machine must be running.  Use this endpoint to review an app's configuration before changing it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->getApplicationSettingsV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->getApplicationSettingsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ApplicationApplicationSettingsResource**](../Model/ManagedAppsV1ApplicationApplicationSettingsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listApplicationsV1()`

```php
listApplicationsV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ApplicationApplicationResource[]
```

List applications

Retrieve the complete list of apps installed on a Managed apps virtual machine, with their Docker Compose project name, state and catalog app.  Use this endpoint to find the `project_name` of an installed app.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->listApplicationsV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->listApplicationsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ApplicationApplicationResource[]**](../Model/ManagedAppsV1ApplicationApplicationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
