# Hostinger\EcommerceIntegrationsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**disconnectPrintfulV1()**](EcommerceIntegrationsApi.md#disconnectPrintfulV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/integrations/printful/connection | Disconnect Printful |
| [**getPrintfulConnectionV1()**](EcommerceIntegrationsApi.md#getPrintfulConnectionV1) | **GET** /api/ecommerce/v1/stores/{store_id}/integrations/printful/connection | Get Printful connection |
| [**listPrintfulProductSuggestionsV1()**](EcommerceIntegrationsApi.md#listPrintfulProductSuggestionsV1) | **GET** /api/ecommerce/v1/stores/{store_id}/integrations/printful/product-suggestions | List Printful product suggestions |
| [**syncProductsFromPrintfulV1()**](EcommerceIntegrationsApi.md#syncProductsFromPrintfulV1) | **POST** /api/ecommerce/v1/stores/{store_id}/integrations/printful/sync | Sync products from Printful |


## `disconnectPrintfulV1()`

```php
disconnectPrintfulV1($storeId): \Hostinger\Model\EcommerceV1PrintfulPrintfulDisconnectResource
```

Disconnect Printful

Disconnect Printful from the store and permanently delete the store's Printful products, so shoppers can no longer buy them. Orders already placed are kept. Reconnecting in the store admin and syncing brings back only the products that still exist in Printful. Succeeds with `connected: false` also when the store was not connected. 403: delegated access cannot disconnect Printful.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceIntegrationsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->disconnectPrintfulV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceIntegrationsApi->disconnectPrintfulV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1PrintfulPrintfulDisconnectResource**](../Model/EcommerceV1PrintfulPrintfulDisconnectResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPrintfulConnectionV1()`

```php
getPrintfulConnectionV1($storeId): \Hostinger\Model\EcommerceV1PrintfulPrintfulConnectionResource
```

Get Printful connection

Report whether the store is connected to Printful (print on demand) and the product sync status of each connection. Printful cannot be connected through the API: when `connected` is false, or a connection has `requires_reauth` true, send the owner `admin_url` to connect or reconnect it in the store admin, then call this again to confirm. Call it after starting a Printful product sync to see when the sync finished.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceIntegrationsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->getPrintfulConnectionV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceIntegrationsApi->getPrintfulConnectionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1PrintfulPrintfulConnectionResource**](../Model/EcommerceV1PrintfulPrintfulConnectionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPrintfulProductSuggestionsV1()`

```php
listPrintfulProductSuggestionsV1($storeId): \Hostinger\Model\EcommerceV1PrintfulPrintfulProductSuggestionListResource
```

List Printful product suggestions

List up to three of Printful's bestselling catalog products, one per category, with their image, colors and sizes. The list is empty when the store has not connected Printful or Printful cannot be reached. Products cannot be designed or added through the API: the owner designs them in Printful, then a Printful product sync brings them into the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceIntegrationsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->listPrintfulProductSuggestionsV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceIntegrationsApi->listPrintfulProductSuggestionsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1PrintfulPrintfulProductSuggestionListResource**](../Model/EcommerceV1PrintfulPrintfulProductSuggestionListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `syncProductsFromPrintfulV1()`

```php
syncProductsFromPrintfulV1($storeId): \Hostinger\Model\EcommerceV1PrintfulPrintfulSyncResource
```

Sync products from Printful

Start a background sync of the products Printful still lists for the store. New products are added as active until the store reaches its plan's product limit (the rest are skipped), and are skipped altogether when the plan does not allow print-on-demand products. Changed products are updated, and variants removed from a listed product are deleted (the product too once no variants are left). It returns at once; get the Printful connection to see when it finished. 400 `printful_not_connected`: Printful is not connected. 400 `printful_reauth_required`: Printful rejected the connection; send the owner `admin_url` from the Printful connection to reconnect it. 409 `printful_sync_in_progress`: a sync is already running. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceIntegrationsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->syncProductsFromPrintfulV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceIntegrationsApi->syncProductsFromPrintfulV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1PrintfulPrintfulSyncResource**](../Model/EcommerceV1PrintfulPrintfulSyncResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
