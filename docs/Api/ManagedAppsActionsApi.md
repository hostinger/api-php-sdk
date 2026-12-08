# Hostinger\ManagedAppsActionsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getActionV1()**](ManagedAppsActionsApi.md#getActionV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/actions/{actionId} | Get action |
| [**listActionsV1()**](ManagedAppsActionsApi.md#listActionsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/actions | List actions |


## `getActionV1()`

```php
getActionV1($virtualMachineId, $actionId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Get action

Retrieve one action run on a Managed apps virtual machine, with its state.  Use this endpoint to follow an action you started until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsActionsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$actionId = 1831; // int | Action ID

try {
    $result = $apiInstance->getActionV1($virtualMachineId, $actionId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsActionsApi->getActionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **actionId** | **int**| Action ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listActionsV1()`

```php
listActionsV1($virtualMachineId, $page): \Hostinger\Model\ManagedAppsListActionsV1200Response
```

List actions

Retrieve the actions run on a Managed apps virtual machine, such as setup, start, restart, app deploys and changes, newest first, 50 per page, each with its state.  Use this endpoint to see what happened to a virtual machine and whether its last change finished.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsActionsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$page = 1; // int | Page number

try {
    $result = $apiInstance->listActionsV1($virtualMachineId, $page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsActionsApi->listActionsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **page** | **int**| Page number | [optional] |

### Return type

[**\Hostinger\Model\ManagedAppsListActionsV1200Response**](../Model/ManagedAppsListActionsV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
