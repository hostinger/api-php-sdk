# Hostinger\ManagedAppsVirtualMachinesApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getVirtualMachineMetricsV1()**](ManagedAppsVirtualMachinesApi.md#getVirtualMachineMetricsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/metrics | Get virtual machine metrics |
| [**getVirtualMachineV1()**](ManagedAppsVirtualMachinesApi.md#getVirtualMachineV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId} | Get virtual machine |
| [**listVirtualMachinesV1()**](ManagedAppsVirtualMachinesApi.md#listVirtualMachinesV1) | **GET** /api/managed-apps/v1/virtual-machines | List virtual machines |
| [**powerOnVirtualMachineV1()**](ManagedAppsVirtualMachinesApi.md#powerOnVirtualMachineV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/start | Power on virtual machine |
| [**recreateVirtualMachineInAnotherDataCenterV1()**](ManagedAppsVirtualMachinesApi.md#recreateVirtualMachineInAnotherDataCenterV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/move | Recreate virtual machine in another data center |
| [**recreateVirtualMachineWithApplicationV1()**](ManagedAppsVirtualMachinesApi.md#recreateVirtualMachineWithApplicationV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/recreate | Recreate virtual machine with application |
| [**restartVirtualMachineWithoutShutdownV1()**](ManagedAppsVirtualMachinesApi.md#restartVirtualMachineWithoutShutdownV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/restart | Restart virtual machine without shutdown |
| [**setVirtualMachineRootPasswordV1()**](ManagedAppsVirtualMachinesApi.md#setVirtualMachineRootPasswordV1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/root-password | Set virtual machine root password |
| [**setupVirtualMachineV1()**](ManagedAppsVirtualMachinesApi.md#setupVirtualMachineV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/setup | Setup virtual machine |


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

## `powerOnVirtualMachineV1()`

```php
powerOnVirtualMachineV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Power on virtual machine

Start a stopped Managed apps virtual machine. Its apps start with it.  Returns the start action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->powerOnVirtualMachineV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->powerOnVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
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

## `recreateVirtualMachineInAnotherDataCenterV1()`

```php
recreateVirtualMachineInAnotherDataCenterV1($virtualMachineId, $managedAppsV1VirtualMachineRecreateInDataCenterRequest): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Recreate virtual machine in another data center

Moves the virtual machine to another data center, for when it was set up in the wrong one. It is wiped and created again there: **its disk is erased, so the app's data and every file on it, the SSH keys, the root password and the snapshot are lost and cannot be restored.** The app is deployed again with its settings and compose file, without its data; **when the virtual machine is stopped or not answering, its app settings cannot be read and the app is removed instead.** The IP addresses change; the plan, hostname and temporary domain stay. Backups stay in the old data center: they cannot be restored after the move and are deleted after 9 days.  A virtual machine can be moved once every 30 days (error 2064); a move that ends in `error` does not count. Its `state` must be `running`, `stopped` or `error`. Take the data center ID from List data centers; the data center it already runs in, shown by Get virtual machine, and a data center without free capacity are refused.  Returns the move action. Follow it with its ID until it reaches `success` or `error`; the app deploy runs as a second action after it, listed in the virtual machine's actions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1VirtualMachineRecreateInDataCenterRequest = new \Hostinger\Model\ManagedAppsV1VirtualMachineRecreateInDataCenterRequest(); // \Hostinger\Model\ManagedAppsV1VirtualMachineRecreateInDataCenterRequest

try {
    $result = $apiInstance->recreateVirtualMachineInAnotherDataCenterV1($virtualMachineId, $managedAppsV1VirtualMachineRecreateInDataCenterRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->recreateVirtualMachineInAnotherDataCenterV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1VirtualMachineRecreateInDataCenterRequest** | [**\Hostinger\Model\ManagedAppsV1VirtualMachineRecreateInDataCenterRequest**](../Model/ManagedAppsV1VirtualMachineRecreateInDataCenterRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `recreateVirtualMachineWithApplicationV1()`

```php
recreateVirtualMachineWithApplicationV1($virtualMachineId, $managedAppsV1VirtualMachineRecreateRequest): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Recreate virtual machine with application

Change the app of a Managed apps virtual machine: the virtual machine is wiped, booted again for the catalog app and the app is deployed. The IP addresses and the domain stay; every file, app and the snapshot on the virtual machine are removed and cannot be restored. Also works for the app it already runs.  Returns the recreate action. Follow it with its ID until it reaches `success` or `error`; the app deploy runs as a second action after it, listed in the virtual machine's actions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1VirtualMachineRecreateRequest = new \Hostinger\Model\ManagedAppsV1VirtualMachineRecreateRequest(); // \Hostinger\Model\ManagedAppsV1VirtualMachineRecreateRequest

try {
    $result = $apiInstance->recreateVirtualMachineWithApplicationV1($virtualMachineId, $managedAppsV1VirtualMachineRecreateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->recreateVirtualMachineWithApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1VirtualMachineRecreateRequest** | [**\Hostinger\Model\ManagedAppsV1VirtualMachineRecreateRequest**](../Model/ManagedAppsV1VirtualMachineRecreateRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restartVirtualMachineWithoutShutdownV1()`

```php
restartVirtualMachineWithoutShutdownV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Restart virtual machine without shutdown

Restart a Managed apps virtual machine. This is a hard restart: the apps on it are not shut down first, so work they have not saved is lost. A stopped virtual machine is started.  Returns the restart action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->restartVirtualMachineWithoutShutdownV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->restartVirtualMachineWithoutShutdownV1: ', $e->getMessage(), PHP_EOL;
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

## `setVirtualMachineRootPasswordV1()`

```php
setVirtualMachineRootPasswordV1($virtualMachineId, $managedAppsV1VirtualMachineRootPasswordUpdateRequest): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Set virtual machine root password

Set the password of the `root` user on a Managed apps virtual machine. The virtual machine must be running. A password that does not meet the rules, or that appears in known data leaks, is refused before anything changes.  Returns the action that sets the password. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1VirtualMachineRootPasswordUpdateRequest = new \Hostinger\Model\ManagedAppsV1VirtualMachineRootPasswordUpdateRequest(); // \Hostinger\Model\ManagedAppsV1VirtualMachineRootPasswordUpdateRequest

try {
    $result = $apiInstance->setVirtualMachineRootPasswordV1($virtualMachineId, $managedAppsV1VirtualMachineRootPasswordUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->setVirtualMachineRootPasswordV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1VirtualMachineRootPasswordUpdateRequest** | [**\Hostinger\Model\ManagedAppsV1VirtualMachineRootPasswordUpdateRequest**](../Model/ManagedAppsV1VirtualMachineRootPasswordUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setupVirtualMachineV1()`

```php
setupVirtualMachineV1($virtualMachineId, $managedAppsV1VirtualMachineSetupRequest): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Setup virtual machine

Set up a new Managed apps virtual machine, one that is waiting for setup, in a data center. With a catalog app, the app is deployed once the virtual machine is running, settings the catalog generates are filled in, and the time zone comes from the data center.  Leave `catalog_application_id` out to get a virtual machine running Debian 13 with Docker and no app, to use over SSH; `environment` is refused without it. A catalog app can be deployed onto it later.  Returns the create action. Follow it with its ID until it reaches `success` or `error`; when an app is given, the app deploy runs as a second action after it, listed in the virtual machine's actions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsVirtualMachinesApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1VirtualMachineSetupRequest = new \Hostinger\Model\ManagedAppsV1VirtualMachineSetupRequest(); // \Hostinger\Model\ManagedAppsV1VirtualMachineSetupRequest

try {
    $result = $apiInstance->setupVirtualMachineV1($virtualMachineId, $managedAppsV1VirtualMachineSetupRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsVirtualMachinesApi->setupVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1VirtualMachineSetupRequest** | [**\Hostinger\Model\ManagedAppsV1VirtualMachineSetupRequest**](../Model/ManagedAppsV1VirtualMachineSetupRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
