# Hostinger\EcommerceStoresApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createStoreV1()**](EcommerceStoresApi.md#createStoreV1) | **POST** /api/ecommerce/v1/stores | Create store |
| [**deleteStoreV1()**](EcommerceStoresApi.md#deleteStoreV1) | **DELETE** /api/ecommerce/v1/stores/{store_id} | Delete store |
| [**getQuickLinkSocialProfilesV1()**](EcommerceStoresApi.md#getQuickLinkSocialProfilesV1) | **GET** /api/ecommerce/v1/stores/{store_id}/quick-link/social-profiles | Get Quick Link social profiles |
| [**getStoreMetadataV1()**](EcommerceStoresApi.md#getStoreMetadataV1) | **GET** /api/ecommerce/v1/stores/{store_id}/metadata | Get store metadata |
| [**getStoresV1()**](EcommerceStoresApi.md#getStoresV1) | **GET** /api/ecommerce/v1/stores | Get stores |
| [**setStoreTaxModelV1()**](EcommerceStoresApi.md#setStoreTaxModelV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/tax-model | Set store tax model |
| [**updateQuickLinkSocialProfilesV1()**](EcommerceStoresApi.md#updateQuickLinkSocialProfilesV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/quick-link/social-profiles | Update Quick Link social profiles |
| [**updateStoreSettingsV1()**](EcommerceStoresApi.md#updateStoreSettingsV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/details | Update store settings |
| [**updateStoreV1()**](EcommerceStoresApi.md#updateStoreV1) | **PATCH** /api/ecommerce/v1/stores/{store_id} | Update store |


## `createStoreV1()`

```php
createStoreV1($ecommerceV1StoreStoreRequest): \Hostinger\Model\EcommerceV1StoreStoreCreationResource
```

Create store

Create a new store for your account.  A primary sales channel is created alongside the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$ecommerceV1StoreStoreRequest = new \Hostinger\Model\EcommerceV1StoreStoreRequest(); // \Hostinger\Model\EcommerceV1StoreStoreRequest

try {
    $result = $apiInstance->createStoreV1($ecommerceV1StoreStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->createStoreV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ecommerceV1StoreStoreRequest** | [**\Hostinger\Model\EcommerceV1StoreStoreRequest**](../Model/EcommerceV1StoreStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreStoreCreationResource**](../Model/EcommerceV1StoreStoreCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteStoreV1()`

```php
deleteStoreV1($storeId): \Hostinger\Model\EcommerceV1StoreStoreDeleteResource
```

Delete store

Soft-delete a store owned by your account.  The underlying store data is preserved; only the store is marked as deleted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to delete.

try {
    $result = $apiInstance->deleteStoreV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->deleteStoreV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to delete. | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreStoreDeleteResource**](../Model/EcommerceV1StoreStoreDeleteResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getQuickLinkSocialProfilesV1()`

```php
getQuickLinkSocialProfilesV1($storeId): \Hostinger\Model\EcommerceV1StoreSocialProfilesResource
```

Get Quick Link social profiles

Get the public Facebook, Instagram and TikTok profile URLs shown on the store's Quick Link page. `social_profiles` is null when the store has no Quick Link.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->getQuickLinkSocialProfilesV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->getQuickLinkSocialProfilesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreSocialProfilesResource**](../Model/EcommerceV1StoreSocialProfilesResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStoreMetadataV1()`

```php
getStoreMetadataV1($storeId): \Hostinger\Model\EcommerceV1StoreStoreMetadataResource
```

Get store metadata

Get a store's readiness metadata: whether payment methods and shipping are configured, plus its default currency. Useful to verify prerequisites before building a storefront.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to read metadata for.

try {
    $result = $apiInstance->getStoreMetadataV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->getStoreMetadataV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to read metadata for. | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreStoreMetadataResource**](../Model/EcommerceV1StoreStoreMetadataResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStoresV1()`

```php
getStoresV1($page): \Hostinger\Model\EcommerceGetStoresV1200Response
```

Get stores

Retrieve the stores associated with your account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$page = 1; // int | Page number

try {
    $result = $apiInstance->getStoresV1($page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->getStoresV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Page number | [optional] |

### Return type

[**\Hostinger\Model\EcommerceGetStoresV1200Response**](../Model/EcommerceGetStoresV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setStoreTaxModelV1()`

```php
setStoreTaxModelV1($storeId, $ecommerceV1StoreTaxModelUpdateRequest): \Hostinger\Model\EcommerceV1StoreStoreDetailsResource
```

Set store tax model

Set how the store collects tax: `included_in_product_price` (the shopper pays the product price and the tax is part of it) or `calculated_on_top` (tax is added as a separate line at checkout). It applies to the rates of the store's tax regions; shoppers outside every region pay no tax either way. Open checkouts pick up the change when their items, address, discounts or shipping change; placed orders keep their totals. Returns the store details after the change. 403: delegated access cannot change the tax model.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1StoreTaxModelUpdateRequest = new \Hostinger\Model\EcommerceV1StoreTaxModelUpdateRequest(); // \Hostinger\Model\EcommerceV1StoreTaxModelUpdateRequest

try {
    $result = $apiInstance->setStoreTaxModelV1($storeId, $ecommerceV1StoreTaxModelUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->setStoreTaxModelV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1StoreTaxModelUpdateRequest** | [**\Hostinger\Model\EcommerceV1StoreTaxModelUpdateRequest**](../Model/EcommerceV1StoreTaxModelUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreStoreDetailsResource**](../Model/EcommerceV1StoreStoreDetailsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateQuickLinkSocialProfilesV1()`

```php
updateQuickLinkSocialProfilesV1($storeId, $ecommerceV1StoreSocialProfileUpdateRequest): \Hostinger\Model\EcommerceV1StoreSocialProfilesResource
```

Update Quick Link social profiles

Add, change or clear the Facebook, Instagram and TikTok links on the store's Quick Link page. Send a full HTTP or HTTPS profile URL, or null to remove a link; omitted networks keep their links. Returns all three saved values. 403: the store has no Quick Link, or delegated access cannot change store details.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1StoreSocialProfileUpdateRequest = new \Hostinger\Model\EcommerceV1StoreSocialProfileUpdateRequest(); // \Hostinger\Model\EcommerceV1StoreSocialProfileUpdateRequest

try {
    $result = $apiInstance->updateQuickLinkSocialProfilesV1($storeId, $ecommerceV1StoreSocialProfileUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->updateQuickLinkSocialProfilesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1StoreSocialProfileUpdateRequest** | [**\Hostinger\Model\EcommerceV1StoreSocialProfileUpdateRequest**](../Model/EcommerceV1StoreSocialProfileUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreSocialProfilesResource**](../Model/EcommerceV1StoreSocialProfilesResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateStoreSettingsV1()`

```php
updateStoreSettingsV1($storeId, $ecommerceV1StoreDetailsUpdateRequest): \Hostinger\Model\EcommerceV1StoreStoreDetailsResource
```

Update store settings

Change the store's legal company name, contact email, language, business address, invoice logo or measurement system. Send at least one field; omitted fields keep their values. In `company_address` only the sent fields change, and null clears one. The store name (rename the store instead) and the store country cannot be changed here. The contact email receives order notifications and is shown to shoppers. Returns the store details after the change. 400: the logo is not an image on the store CDN, the email is refused, or the store has no contact email yet and none was sent. 403: delegated access cannot change store details. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1StoreDetailsUpdateRequest = new \Hostinger\Model\EcommerceV1StoreDetailsUpdateRequest(); // \Hostinger\Model\EcommerceV1StoreDetailsUpdateRequest

try {
    $result = $apiInstance->updateStoreSettingsV1($storeId, $ecommerceV1StoreDetailsUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->updateStoreSettingsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1StoreDetailsUpdateRequest** | [**\Hostinger\Model\EcommerceV1StoreDetailsUpdateRequest**](../Model/EcommerceV1StoreDetailsUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreStoreDetailsResource**](../Model/EcommerceV1StoreStoreDetailsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateStoreV1()`

```php
updateStoreV1($storeId, $ecommerceV1StoreUpdateRequest): \Hostinger\Model\EcommerceV1StoreStoreUpdateResource
```

Update store

Update a store. Only the name can be changed for now: it is trimmed and must be 1-255 characters; no other store field changes. To change the legal company name or contact details, update the store details instead. Plans are managed in hPanel only.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceStoresApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1StoreUpdateRequest = new \Hostinger\Model\EcommerceV1StoreUpdateRequest(); // \Hostinger\Model\EcommerceV1StoreUpdateRequest

try {
    $result = $apiInstance->updateStoreV1($storeId, $ecommerceV1StoreUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceStoresApi->updateStoreV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1StoreUpdateRequest** | [**\Hostinger\Model\EcommerceV1StoreUpdateRequest**](../Model/EcommerceV1StoreUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1StoreStoreUpdateResource**](../Model/EcommerceV1StoreStoreUpdateResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
