# Hostinger\ManagedAppsVirtualMachinesApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getVirtualMachineMetricsV1()**](ManagedAppsVirtualMachinesApi.md#getVirtualMachineMetricsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/metrics | Get virtual machine metrics |
| [**getVirtualMachineV1()**](ManagedAppsVirtualMachinesApi.md#getVirtualMachineV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId} | Get virtual machine |
| [**listVirtualMachinesV1()**](ManagedAppsVirtualMachinesApi.md#listVirtualMachinesV1) | **GET** /api/managed-apps/v1/virtual-machines | List virtual machines |


## `getVirtualMachineMetricsV1()`

```php
getVirtualMachineMetricsV1($virtualMachineId, $period): \Hostinger\Model\ManagedAppsV1MetricsMetricsResource
```

Get virtual machine metrics

Retrieve CPU, memory, disk and network usage of a Managed apps virtual machine over a trailing period. A value is `null` when no data was collected for that interval.  Use this endpoint to check whether an app is short of CPU, memory or disk.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$period = daily; // string | Trailing time range: `daily` (last 24 hours, 10-minute points), `weekly` (last 7 days, 1-hour points), `monthly` (last 30 days, 1-hour points) or `6months` (last 180 days, 1-day points)

try {
    $result = $apiInstance->getVirtualMachineMetricsV1($virtualMachineId, $period);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->getVirtualMachineMetricsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **period** | **string**| Trailing time range: &#x60;daily&#x60; (last 24 hours, 10-minute points), &#x60;weekly&#x60; (last 7 days, 1-hour points), &#x60;monthly&#x60; (last 30 days, 1-hour points) or &#x60;6months&#x60; (last 180 days, 1-day points) | |

### Return type

[**\Hostinger\Model\ManagedAppsV1MetricsMetricsResource**](../Model/ManagedAppsV1MetricsMetricsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getVirtualMachineV1()`

```php
getVirtualMachineV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1VirtualMachineVirtualMachineResource
```

Get virtual machine

Retrieve a Managed apps virtual machine with its domains, IP addresses and installed apps.  Use this endpoint to follow the virtual machine `state` and `action_lock`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->getVirtualMachineV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->getVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1VirtualMachineVirtualMachineResource**](../Model/ManagedAppsV1VirtualMachineVirtualMachineResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listVirtualMachinesV1()`

```php
listVirtualMachinesV1(): \Hostinger\Model\ManagedAppsV1VirtualMachineVirtualMachineResource[]
```

List virtual machines

Retrieve the complete list of your Managed apps virtual machines, newest first, with their domains, IP addresses and installed apps. Virtual machines waiting for setup are included in the `initial` state, and destroyed ones stay listed in the `destroyed` state.  Use this endpoint to find a virtual machine and the app running on it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);

try {
    $result = $apiInstance->listVirtualMachinesV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->listVirtualMachinesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\ManagedAppsV1VirtualMachineVirtualMachineResource[]**](../Model/ManagedAppsV1VirtualMachineVirtualMachineResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
