# Hostinger\ManagedAppsDataCentersApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listDataCentersV1()**](ManagedAppsDataCentersApi.md#listDataCentersV1) | **GET** /api/managed-apps/v1/data-centers | List data centers |


## `listDataCentersV1()`

```php
listDataCentersV1(): \Hostinger\Model\ManagedAppsV1DataCenterDataCenterResource[]
```

List data centers

Retrieve the complete list of data centers a Managed apps virtual machine can be set up in or moved to, ordered by name.  Use this endpoint to choose a location before setting up or moving a virtual machine.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsDataCentersApi(config: $config);

try {
    $result = $apiInstance->listDataCentersV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsDataCentersApi->listDataCentersV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\ManagedAppsV1DataCenterDataCenterResource[]**](../Model/ManagedAppsV1DataCenterDataCenterResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
