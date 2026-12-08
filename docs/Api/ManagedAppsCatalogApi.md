# Hostinger\ManagedAppsCatalogApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getCatalogAppV1()**](ManagedAppsCatalogApi.md#getCatalogAppV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog/{catalogApplicationId} | Get catalog app |
| [**listCatalogAppsV1()**](ManagedAppsCatalogApi.md#listCatalogAppsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog | List catalog apps |


## `getCatalogAppV1()`

```php
getCatalogAppV1($virtualMachineId, $catalogApplicationId): \Hostinger\Model\ManagedAppsV1CatalogCatalogApplicationDetailsResource
```

Get catalog app

Retrieve a catalog app with the variables its .env takes. Each variable's `default` is the value generated for this virtual machine, such as a fresh access key, or the catalog default.  Use this endpoint to see which variables an app needs before deploying it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsCatalogApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$catalogApplicationId = 6; // int | Catalog app ID

try {
    $result = $apiInstance->getCatalogAppV1($virtualMachineId, $catalogApplicationId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsCatalogApi->getCatalogAppV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **catalogApplicationId** | **int**| Catalog app ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1CatalogCatalogApplicationDetailsResource**](../Model/ManagedAppsV1CatalogCatalogApplicationDetailsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCatalogAppsV1()`

```php
listCatalogAppsV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1CatalogCatalogApplicationResource[]
```

List catalog apps

Retrieve the complete list of Managed apps catalog apps, ordered by name; the list is the same for every virtual machine.  Use this endpoint to choose an app and find its catalog app ID.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsCatalogApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->listCatalogAppsV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsCatalogApi->listCatalogAppsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1CatalogCatalogApplicationResource[]**](../Model/ManagedAppsV1CatalogCatalogApplicationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
